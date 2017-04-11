A sketch of Overview's document processing pipeline:

Documents start their life from an import process, currently either CSV, DocumentCloud, or file upload. Each of these ultimately creates an [ImportJob](https://github.com/overview/overview-server/blob/46a7ecf1cd6fec67bbb596123aa05d5b5fa02b74/common/src/main/scala/com/overviewdocs/models/ImportJob.scala) in the database, which is eventually picked up by the worker. Although the web server and worker communicate through [Akka](http://akka.io/), all processing jobs are backed by the database so that they can be resumed if the server is stopped and restarted.

# File upload path

File uploads have the most complex import path. First, the web client or an API client uploads one or more files to create [Files](https://github.com/overview/overview-server/blob/46a7ecf1cd6fec67bbb596123aa05d5b5fa02b74/common/src/main/scala/com/overviewdocs/models/File.scala) in the database. Each document set has a corresponding [FileGroup](https://github.com/overview/overview-server/blob/46a7ecf1cd6fec67bbb596123aa05d5b5fa02b74/common/src/main/scala/com/overviewdocs/models/FileGroup.scala) that tracks uploaded but not yet processed files. Posting a [finish](http://docs.overviewproject.apiary.io/#reference/files/finish-uploading-files) command generates an [GroupedFileUpload](https://github.com/overview/overview-server/blob/46a7ecf1cd6fec67bbb596123aa05d5b5fa02b74/common/src/main/scala/com/overviewdocs/models/tables/GroupedFileUploads.scala). Subsequently uploaded files will go into new FileGroup.

?? When do [UploadedFiles](https://github.com/overview/overview-server/blob/46a7ecf1cd6fec67bbb596123aa05d5b5fa02b74/common/src/main/scala/com/overviewdocs/models/UploadedFile.scala) become files? Or how do they fit in?

?? What is the difference between [OverviewUploadedFile](https://github.com/overview/overview-server/blob/46a7ecf1cd6fec67bbb596123aa05d5b5fa02b74/app/models/upload/OverviewUploadedFile.scala) and [UploadedFile](https://github.com/overview/overview-server/blob/46a7ecf1cd6fec67bbb596123aa05d5b5fa02b74/common/src/main/scala/com/overviewdocs/models/UploadedFile.scala)? 

The actual file contents are stored through the [blob-storage API](https://github.com/overview/overview-server/blob/46a7ecf1cd6fec67bbb596123aa05d5b5fa02b74/common/src/main/scala/com/overviewdocs/blobstorage/BlobStorage.scala), and the File and Upload tables indexes blobs through the `contentsLocation` field. But blob-storage lets the caller decide where the bits actually reside. Currently, Files are stored when uploaded as Postgres large objects. These large objects are removed when the file contents are processed, and the results are [saved elsewhere](https://github.com/overview/overview-server/blob/46a7ecf1cd6fec67bbb596123aa05d5b5fa02b74/worker/src/main/scala/com/overviewdocs/jobhandler/filegroup/task/CreatePdfFile.scala), as ordinary files on the filesystem for a typical overview-local configuration.

Each File in a FileGroup can result in multiple Documents. Currently this can only happen when splitting pages, but in the future we might process zip files, or Outlook msg files which contain an email plus multiple attachments. 

