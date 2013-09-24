## Server 

![Server Upload States](https://googledrive.com/host/0B_rxoMcau1tIUDdFOGhYck9rYWc/Server Upload States.png)

* 1. Waiting for uploads
  * FileGroup InProgress
  * 0 - n UploadedFiles, with size = totalSize
  * 0 - m Files
  * 0 - n ProcessFile requests in queue
* 2. Upload in Progress
  * 1 UploadedFile, with size <= totalSize
  * No corresponding ProcessFile request
  * No corresponding File
* 3.1. All Uploads complete
  * n UploadedFiles, with size = totalSize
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

Send Error message to worker, which will set FileGroup to error state ( _but if Queue is broken, state never gets set. Maybe we need to allow both server and worker to write FileGroup state_ ).  
Server should not upload any more files, but worker will need to handle enqueued ProcessFile messages.

There needs to be some way to indicate that the error happened during an upload. Alternatively, the server should a ProcessFile message for a failed upload, to ensure there are as many FileUploads as there are ProcessFile messages.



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

Daughter workers can set Error state on Files.  
Mother worker sets the Error state on the _DocumentSetCreationJob_ if something goes wrong globally.


### Cancellation

* We can't guarantee that deleting FileGroup will succeed, since FileUploads and Files may be created in parallel, referencing the FileGroupId. Locking the tables is undesirable.
* Set FileGroup state to cancelled, and child worker check filegroup status before processing any request.
* Once MotherWorker knows that all ProcessFile messages have been processed, it can delete FileGroup etc.

### Alternate approach

* Only Mother worker listens to queue, and ack's immediately
* Sends ProcessFile messages (akka-style), to daughter workers, keeping track, in memory, of which daughter is handling which request.
* If daughter crashes, restart and resend request
* On startup, Mother worker looks for `InProgress` FileGroup, and generates ProcessFile messages for any FileUpload without a corresponding File.

## Clustering Worker

Once the clustering worker takes over, errors and restarts are handled as before.

![Clustering Worker Upload States](https://googledrive.com/host/0B_rxoMcau1tIUDdFOGhYck9rYWc/Clustering Worker Upload state.png)