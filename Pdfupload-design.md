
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
 

## FileGroup Worker
![FileGroup worker Upload States](https://googledrive.com/host/0B_rxoMcau1tIUDdFOGhYck9rYWc/FileGroupWorker Upload States.png)


## Clustering Worker

![Clustering Worker Upload States](https://googledrive.com/host/0B_rxoMcau1tIUDdFOGhYck9rYWc/Clustering Worker Upload state.png)
