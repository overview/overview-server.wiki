[[← PDF Upload|PDF Upload]]
## Server 

![Server Upload States](https://googledrive.com/host/0B_rxoMcau1tIUDdFOGhYck9rYWc/Server Upload States.png)

* 1. Waiting for uploads
  * FileGroup InProgress
  * 0 - n UploadedFiles
  * 0 - m Files
  * 0 - n ProcessFile requests in queue
* 2. Upload in Progress
  * 1 UploadedFile, with size <= totalSize
  * No corresponding ProcessFile request
  * No corresponding File
* 3.1. All Uploads complete
  * n UploadedFiles
  * 0 - m Files
  * n - m ProcessFile requests in queue
* 3.2 Clustering Requested while in progress
  * FileGroup Complete
  * StartClustering message request sent and ack'ed by worker
  * DocumentSetCreation Job in Preparing State
* 4. Clustering Requested when complete
  * 3.2 and 3.1 combined
* 5. Clustering
  * DocumentSetCreation Job in NotStarted or InProgress state
 

### Error States
* 2. Upload in Progress
  * If upload fails, server returns Error to client
  * If sending StartClustering fails because of Message Queue error, return Error to client
* 3.1 Upload completes
  * If sending StartClustering fails because of Message Queue error, return Error to client

Set FileGroup state to Error.  
Send Error/Cancel message to worker.  
Server should not upload any more files, but worker will need to handle enqueued ProcessFile messages.



## FileGroup Worker
![FileGroup worker Upload States](https://googledrive.com/host/0B_rxoMcau1tIUDdFOGhYck9rYWc/FileGroupWorker Upload States.png)

* 1. Idle
  * FileGroup
  * 0 - n FileUploads
  * 0 - m Files
* 2.1 Processing File
  * FileGroup
  * 1 - n FileUploads
  * 1 File InProgress
* 2.2 Complete
  * FileGroup Complete
  * n FileUploads
  * n Files Complete (or Error)
* 2.3 Clustering Request Received while in Progress
  * FileGroup InProgress
  * 0 - n FileUploads
  * 0 - m Files
  * DocumentSetCreationJob in Preparing state
* 3.1 Processing File when Clustering Request is received
  * FileGroup Complete
  * 1 - n FileUploads
  * 1 File InProgress
  * DocumentSetCreationJob Preparing state
* 3. (should be 3.2) Clustering Request Received when Complete
  * FileGroup Complete
  * n FileUploads
  * n Files Complete (or Error)
  * DocumentSetCreationJob Preparing state
* 4. Clustering Job Created
  * FileGroup Complete
  * n FileUploads
  * n Files Complete (or Error)
  * DocumentSetCreationJob NotStarted or InProgress

### Error states

* 2.1 Processing File & 3.1 Processing File When Clustering Request is received
  * If daughter catches error, File state is set to Error
  * If daughter crashes, Mother worker will restart
* 3.1, 3.2, 4 
  * If mother catches error, DocumentSetCreation job state is set to error

### Cancellation

* We can't guarantee that deleting FileGroup will succeed, since FileUploads and Files may be created in parallel, referencing the FileGroupId. Locking the tables is undesirable.
* Set FileGroup state to cancelled, and child worker check filegroup status before processing any request.
* Once MotherWorker knows that all ProcessFile messages have been processed, it can delete FileGroup etc. The problem is we can't know that all ProcessFile messages have been processed.

### Server stoppage
The server can stop the job either because of an error, or because the job is being cancelled. In both cases, we would like to not process any queued ProcessFile messages. If the job is being cancelled, any associated data should be removed.

#### Current approach
Currently, daughter workers listen for ProcessFile messages, and the Mother worker listens on a separate queue for startClustering messages.

* Daughter workers can check FileGroup state.. On Error or Cancelled, they don't process the UploadedFile.
* Since we can't know how many ProcessFile messages have been sent, Mother and Daughter workers need to be able to handle errors when writing to database.
  * Mother worker receives a Cancel message from the queue. 
  * Mother worker attempts to delete all Files, FileUploads, and the associated FileGroup.
  * If the deletion fails (because a daughter is simultaneously writing to the database), the Mother remembers the cancelled FileGroupId
  * Every time the Mother worker receives a JobDone from a daughter worker,it attempts the deletion again. Eventually it will succeed, either because all ProcessFile messages have been handled, or because the Mother worker managed to sneak in the deletes before daughter workers write to the database
  * The daughter workers need to expect that that the FileGroup may have disappeared while they're working. If a database write fails, they simply stop processing the job.
* When the Mother worker starts, it needs to check for Cancelled file groups, and start the deletion process.

### Alternate approach

* Only Mother worker listens to queue, and ack's immediately
* Sends ProcessFile messages (akka-style), to daughter workers, keeping track, in memory, of which daughter is handling which request.
* If daughter crashes, restart and resend request
* If a cancel message is received, the Mother worker removes any requests for the cancelled FileGroup, waits for any in progress daughter workers to complete (or attempts to stop them), then performs cleanup.
* On startup, Mother worker looks for `InProgress` FileGroup, and generates ProcessFile messages for any FileUpload without a corresponding File.
* On startup, Mother worker looks for `Cancelled` FileGroup, and removes all associated data.


## Clustering Worker

Once the clustering worker takes over, errors and restarts are handled as before.

![Clustering Worker Upload States](https://googledrive.com/host/0B_rxoMcau1tIUDdFOGhYck9rYWc/Clustering Worker Upload state.png)

## Component Failures

### Server
* If the server fails, the worker will process any submitted messages, possibly starting and completing clustering.  
* When the server restarts, FileGroups can be states InProgress, Error, Cancelled, or Complete 
* The server simply presents the FileGroup to the client when requested
* The worker needs to be able to handle multiple StartClustering messages, in case the server crashed after sending a StartClustering message to the worker, but before setting the FileGroup state to Complete

### FileGroup Worker
* The mother worker needs to restart any in-progress requests as described above.

### SearchIndex
* If the SearchIndex crashes, the clustering worker needs to set the error state of the DocumentSetCreationJob

### MessageQueue
* Server and worker attempt to reconnect, and resume processing on success.

### Database
* Server will send error values to client. When database restarts, server will present current last saved state.
* Workers need to be restarted