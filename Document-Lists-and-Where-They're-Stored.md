Overview stores and searches documents. If you're hacking Overview or a plugin, you'll want to know how to access them.

# First: what's a document?

From Overview's perspective, a document consists of:

* Raw data the user uploaded -- a `.doc` or `.pdf` or `.csv` file, for instance. We call this the "uploaded file". One uploaded file can spawn multiple documents if, for instance, the user opted to generate one document per page.
* Rendered data for display -- a specially-generated PDF. We call this the "file view." Don't confuse this with the uploaded file, even if the uploaded file was a PDF. The file view can have embedded OCR data, for instance.
* Thumbnail -- generated from the file view.
* Extracted text -- which we call "text".
* User data: "metadata" and "PDF notes". (Overview renders "PDF Notes" atop the file view.) The user can overwrite these fields.
* A 64-bit integer ID.

File contents, file views and thumbnails are stored in "blob storage". Blob storage an abstraction around services like Amazon S3: it's scalable and does not require a filesystem.

Text, metadata and PDF notes are stored in Postgres. We also store them in document-set-specific Lucene indexes, to allow advanced searches.

Many computers share document data: web servers (which act on behalf of users), workers (which create documents in the first place), Lucene, Postgres, plugins -- and, of course, the end user.

Overview's document lists solve an entire class of problems:

* *who*: How does one computer tell another computer
* *what*: about a 0-documents to 10M-documents sized subset of a document set (Overview's target scale)
* *when*: in such a way that the list of documents doesn't change over time
* *where*: and data-structure sizes fit bandwidth and storage constraints
* *why*: so the user sees the desired documents

## Biggest: raw document data

*For*: user requests for a single document at a time.

Sometimes, the user requests exactly one document. That makes things easy: we can just stream all the data for a document.

*Maximum size*:

* uploaded files can be hundreds of megabytes large
* file views can also be hundreds of megabytes large
* extracted text can be at most double `max_n_chars_per_document`, which is around 1MB at the time of writing
* user data is limited by the amount we let users upload. Right now we stick with our framework default, 100KB each.

*Maximum size in memory*: uploaded files and file views must always be streamed, so they only consume a buffer -- maybe a few hundred kilobytes. Text and user data won't add up to more than 2MB. (Even perverse metadata JSON like `{"foo":[[[[[[[[[[...]]]]]]]]]]}` can only amount to tens of thousands of Objects.)

## Page: 0-50 documents

*For*: showing the user a list of documents; responding to an API request.

Overview's largest component is its "document list": the search results. We only show the documents the user can see.

*Maximum size in memory*: an API request for all fields, including text, can consume 2MB per document.

We also use pages of documents while streaming: we load a page from the database, then send it to the client; then we load a second page, then send it to the client; and so on. We transmit text over the API when requested; we don't transmit text for the Overview UI.

## [DocumentIdList](https://github.com/overview/overview-server/blob/master/common/src/main/scala/com/overviewdocs/models/DocumentIdList.scala): 0-10M document IDs, in order

*For*: supporting streaming documents and loading pages of documents.

Picture it: The user searches and finds 200k documents. Overview downloads the first page of results. Now, how does the user load the second page?

We can't just re-search and pick page two of the results. What if documents are added to the document set before the user sees page two? The user might see one document twice in the same list, and another document might never appear. (Also, re-searching costs time.)

We cache the list of documents by caching all document IDs. To be specific: we cache the lower 32 bits of each document's IDs. (The upper 32 bits of a document ID are the document-set ID.)

*Maximum size in memory*: `(4b / document) * (10M documents) = 40MB`

This is an important number: **a search result costs at most 40MB**. This is too large to pass to the end user. It's quite large even on an intranet: it can take ~0.5s to pass it from one computer to another.

We use DocumentIdList in a few places:

* We cache search results in Redis after every search. When the user tries to load page N of documents, we just ask Redis for bytes `4*N*pageSize .. 4*N*(pageSize + 1)`. That's 200 bytes for a page of 50 documents.
* The `document_set` and `document_id_list` tables in Postgres store pre-sorted DocumentIdLists, for reasons we'll soon see.