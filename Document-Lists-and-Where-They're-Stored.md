Overview stores and searches documents. If you're hacking Overview or a plugin, you'll want to know how to access them.

# First: what's a document?

From Overview's perspective, a document consists of:

* Raw data the user uploaded -- a `.doc` or `.pdf` or `.csv` file, for instance. We call this the "uploaded file". One uploaded file can spawn multiple documents if, for instance, the user opted to generate one document per page.
* Rendered data for display -- a specially-generated PDF. We call this the "file view." Don't confuse this with the uploaded file, even if the uploaded file was a PDF. The file view can have embedded OCR data, for instance.
* Extracted text -- which we call "text".
* User data: "metadata" and "PDF notes". (Overview renders "PDF Notes" atop the file view.) The user can overwrite these fields.
* A 64-bit integer ID.

File contents and file views are stored in "blob storage". Blob storage an abstraction around services like Amazon S3: it's scalable and has no filesystem.

Text, metadata and PDF notes are stored in Postgres. We also store them in document-set-specific Lucene indexes, to allow advanced searches.

Many computers share document data: web servers (which act on behalf of users), workers (which create documents in the first place), Lucene, Postgres, plugins -- and, of course, the end user.

Overview's document lists solve an entire class of problems:

* *who*: How does one computer tell another computer
* *what*: about a 0-documents to 10M-documents sized subset of a document set (Overview's target scale)
* *when*: in such a way that the list of documents doesn't change over time
* *where*: and data-structure sizes fit bandwidth and storage constraints
* *why*: so the user sees the desired documents
