
## Failure - the gift nobody wants

In the DocumentSetWorker, Akka actors are used to perform various tasks. The actors can fail in various ways:

- An expected failure, handled by our code, leading to some nice error message for the user.
- An unexpected failure, that our code should recover from and log as an error (generating an email to us).
- A catastrophic failure, such as an Out of Memory Error, where we can make no guarantees about the consistency of the JVM, and should lead to restarting the whole process.

Our current approach is to also retry the failing operations in the last 2 cases. We retry an infinity number of times, relying on log emails to notify us to intervene manually.


### Expected Failures

When executing code that may throw an exception, actors catch the exception, and convert it to an error message. For example, if PdfBox throws an exception during text extraction, the Actor catches the exception, writes a DocumentProcessingError entry in the database, and reports the text extraction task as done. From the system perspective, this failure represents successfully completing the task.

### Unexpected Failures

Akka defines a supervision hierarchy, where parent actors are responsible for handling uncaught exceptions in their child actors. Since we want our system to continue running, the supervisors in the DocumentSetWorker simply restart any failing child actors, and log the exception. The job queue used to manage Text Extraction for File Import jobs will detect if a worker actor dies, remove it from the worker pool, and reschedule the task the worker was working on.

