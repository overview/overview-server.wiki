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

### Cancellation

* We can't guarantee that deleting FileGroup will succeed, since FileUploads and Files may be created in parallel, referencing the FileGroupId. Locking the tables is undesirable.
* Set FileGroup state to cancelled, and child worker check filegroup status before processing any request.
* Once MotherWorker knows that all ProcessFile messages have been processed, it can delete FileGroup etc.

## Clustering Worker

![Clustering Worker Upload States](https://googledrive.com/host/0B_rxoMcau1tIUDdFOGhYck9rYWc/Clustering Worker Upload state.png)