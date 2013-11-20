
## Jobs 

Each job has components that persist
- Inputs (often the output of some other job)
- Progress
- Output (when the job is complete)

New jobs are triggered in different ways:
- Client input: From user to server
- Message queue message: From server to worker
- Akka message: From worker to child worker
- Database change: From worker to unrelated worker

There are different types of jobs. Since the information needed to be stored is mostly progress state, let's try keeping them all in one table:

       CREATE TABLE document_set_job {
         id                  BIGSERIAL PRIMARY KEY,
         job_type            INTEGER,
         document_set_id     BIGINT NOT NULL REFERENCES document_set (id),
         step_number         INTEGER NOT NULL,
         total_parts         INTEGER NOT NULL,
         parts_complete      INTEGER NOT NULL,
         time_remaining      INTERVAL NOT NULL,
         parent_job          BIGINT REFERENCES document_set_job (id),
         guid                UUID,     -- only jobs related to a specific file upload need this.
         parameters          VARCHAR,  -- parameters that do not need to be selected on. Could be a JSON string.
       };

       CREATE TABLE document_set_job_type {
          id            INTEGER,
          description   VARCHAR(255)
       };


We can define a sequence of jobs, ordered by step number. Parallel parts could have the same step number. Sub-jobs could be created for each part of the job. To get a fine grained progress state, progress of incomplete sub-jobs could be queried and added. The query could be done dynamically when requested, or by a separate actor.

An alternative would be to have some monitoring actor (grand-mother worker) to which all process updates are sent. My sense is that this approach would be more complex. We would still need the db objects, but workers would send messages to the monitor instead of updating the db directly.

## States

### PDF Upload 
 
_The below needs to be modified to handle the user specifying options on the processing. This means that the uploads can start before processing begins. Once the options are provided, processing jobs must be queued up for already uploaded files. We may need some sort of job manager after all, to handle processing jobs not starting until options are provided, and to not start clustering until all uploaded files have been processed._

#### Server 

       INSERT INTO document_set_job_type VALUES
         (1, "pdf_upload_group"),
         (2, "pdf_upload_file");


- A document set exists or is created.
- When server receives upload request
  + A pdf_upload_group job is created. If client provides number of files that would be helpful. Otherwise the whole upload is treated a 1 chunk.
  + For each file being uploaded, a child pdf_upload_file job is created
- When a file upload is complete
  + upload job progress is updated and pdf_upload_file is deleted. The output of the job is a grouped_file_upload.
  + process_file message is sent to worker. This message signals transfer of ownership of grouped_file_upload, turning it into an input of the processing step.
- When StartClustering request is received
  + A StartClustering message is sent to the clustering queue. Clustering parameters, like stopwords, are included in parameters.
  + The pdf_upload_group job is deleted.
  + Note that it's an error for the client to sent StartClustering before all files are uploaded. The client _can_ start a new upload job, however.
- We may want a "done adding files" request, if clustering is not going to immediately follow upload.
- When upload PDF page is reloaded, any pdf_upload_file should be presented as a failed upload. StartClustering should not be sent until all failed uploads are 


### Mother Worker

       INSERT INTO document_set_job_type VALUES 
         (4, "process_file")'


- When a process file message is received
  + A process_file job is created, with the guid, and other options (split_document, perform_ocr)
  + When a worker is available, start the worker
  + When processing is done, delete the process_file_job
  + Ack the message
  + Duplicate messages will increase the number of job parts, but the parts will be marked completed even if the text extraction is ignored.


#### Clustering Worker 

       INSERT INTO document_set_job_type VALUES
         (3, "cluster");


- Should receive a StartClustering message from server
- Creates a Cluster job with a step number 1 higher than the highest step number of any other top-level jobs for that document set.
- Polls the database for Clustering jobs where there are no other jobs with lower step numbers
- Acks the message when clustering is complete 
- The output is a tree of clustered documents. If a tree already exists when clustering is done, then stop, and ack the message. Reclustering would require deleting the current clustering first. If we want multiple clustering outputs available, each needs a guid.


## Document Splitting 

- The Mother worker creates a job for each text processing job. Page splitting is a potential parameter of that job.
- The child actor creates new grouped_file_uploads for each page, and sends Mother worker a process_file message for each one.
- The grouped_file_upload for the whole document is deleted, and the job is marked as done.


## OCR/Multiple workers 

We have multiple workers already, but for OCR we probably want _remote_ workers.
I think we can have the mother worker create remote actors, and simply farm jobs to them in the same way the local actors work. If we want dynamic resizing of the cluster of workers, things get tricky. It may be simpler to have daughter actors be independent, but then they need to register themselves with the MotherWorker (and need to handle the MotherWorker dying/disappearing). 

## Cloning

Some actor does this. Probably split up into two jobs clone_document_set_job and clone_clustering_job, that must be performed in sequence. Later on, we can clone document sets and visualizations independently (it may make sense to clone a document set but not its visualizations, though not vice versa).



## Resumable uploads 

We need some way to clear failed uploads by deleting them. Since an upload may look like it has failed, even though the worker has successfully processed it (or is in the middle of processing), deleting an upload means canceling the processing of a specific file. We can probably adapt the cancel mechanism we use to cancel the whole upload.


## Stories

1. Document Splitting - Create document_set_job table, create process_file_jobs
2. Progress Bar - Move PDF upload to job datastructure. Figure out how to combine multiple progress status objects.
3. Clone uploaded document set - Move cloning out of clustering worker.
4. Deleting Document sets is slow - Move deletion to worker completely

We may not get to cleaning up the clustering worker until we need to separate clustering from document set creation.
