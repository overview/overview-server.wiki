Where to start? How about [ImportJob](https://github.com/overview/overview-server/blob/master/common/src/main/scala/com/overviewdocs/models/ImportJob.scala): our progress-reporting mechanism. No matter how you upload files, Overview can always tell you:

* The [DocumentSet](https://github.com/overview/overview-server/blob/master/common/src/main/scala/com/overviewdocs/models/DocumentSet.scala) the files will go into. (Overview always creates a document set first and adds files to it second.)
* Progress-reporting information: a way to set the user's expectations.

Beyond that, our import pipelines have a bit in common:

* Every pipeline creates [Document](https://github.com/overview/overview-server/blob/master/common/src/main/scala/com/overviewdocs/models/Document.scala) objects. 
* Documents are always generated in Overview's "worker" process (as opposed to its "web server" process).

# What We're Generating

Each import pipeline creates Documents. Document data is stored in a few places:

* Most document data is in the Postgres database, in the `document` table. In particular, document text and title (which Overview generates within these pipelines) and document notes and metadata (which the user provides) are stored here.
* Tags are in the `tag` table, and document-tag lists are in the `document_tag` table.
* Processed uploaded files are [File](https://github.com/overview/overview-server/blob/master/common/src/main/scala/com/overviewdocs/models/Document.scala)s, with metadata in the `file` table and file contents in [BlobStorage](https://github.com/overview/overview-server/blob/master/common/src/main/scala/com/overviewdocs/blobstorage/BlobStorage.scala) (Amazon S3 or the filesystem). Alongside each _uploaded_ file is a _generated PDF_ file Overview lets the user view.
* When the user chooses to split by page, Overview generates a PDF per page for the user to view: that's  in the `page` table and in BlobStorage.
* Thumbnails are in BlobStorage.
* Each document set also has a [Lucene](https://lucene.apache.org/core/) index containing document titles, text and metadata. The worker maintains those indexes on the filesystem.

# Pipelines

## File Upload Pipeline

1.
    User uploads files into GroupedFileUploads (and Postgres Large Objects).

    1. On demand, the server creates a [FileGroup](https://github.com/overview/overview-server/blob/master/common/src/main/scala/com/overviewdocs/models/FileGroup.scala) to hold all the files the user will upload. (There is one FileGroup per User+DocumentSet, and DocumentSet may be null here.)
    2. The user streams each file into a [GroupedFileUpload](https://github.com/overview/overview-server/blob/master/common/src/main/scala/com/overviewdocs/models/GroupedFileUpload.scala), assigning a client-generated GUID to handle resuming. See [js-mass-upload](https://github.com/overview/js-mass-upload) for design details.
    3. The user clicks "Finish". Overview creates the [DocumentSet](https://github.com/overview/overview-server/blob/master/common/src/main/scala/com/overviewdocs/models/DocumentSet.scala) if it's a new document set, then Overview sets `FileGroup.addToDocumentSetId` and kicks off the worker process.
2.
    [Worker creates documents](https://github.com/overview/overview-server/blob/master/worker/src/main/scala/com/overviewdocs/jobhandler/filegroup/AddDocumentsImpl.scala). For each uploaded file:
    1. Worker generates a "view" PDF (for the user to see) out of the raw uploaded file:
        * For a non-PDF file (e.g., `.doc`), we convert to PDF by shelling to LibreOffice
        * For a PDF file, we use [PdfOcr.makeSearchablePdf](https://github.com/overview/pdfocr)
    2. Worker copies the PDF raw uploaded file and "view" PDF file to BlobStorage.
    3. Worker reads the PDF text and creates and indexes a Document. If the user chose to split by page, worker generates a document per page and writes the page-view PDFs to BlobStorage in this step. Worker also generates thumbnails in this step.
    4. Worker deletes the GroupedFileUpload and its associated Postgres Large Object. (Now, if Overview restarts, it won't re-process this file.)
    Worker can have many [actors](https://github.com/overview/overview-server/blob/master/worker/src/main/scala/com/overviewdocs/jobhandler/filegroup/AddDocumentsWorker.scala), each processing a GroupedFileUpload. Worker [aggregates](https://github.com/overview/overview-server/blob/master/worker/src/main/scala/com/overviewdocs/jobhandler/filegroup/AddDocumentsWorkBroker.scala) progress reports from these simultaneous sources.

    Step 2i may generate [DocumentProcessingError](https://github.com/overview/overview-server/blob/master/common/src/main/scala/com/overviewdocs/models/DocumentProcessingError.scala) objects instead of Document objects, if Overview can't handle the file the user uploaded. (Implementation note: step 2iii may generate DocumentProcessingErrors as well, but there's no good reason for that.)
3. Worker sorts the documents and writes the result to `document_set.sorted_document_ids`.
4. Worker deletes the FileGroup.

When the user asks for a progress report, the web server builds an ImportJob from the `file_group` table.

## DocumentCloud Pipeline

TODO

## CSV-Import Pipeline

TODO

## 