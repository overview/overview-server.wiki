Overview runs with a maximum document set size. It will read a CSV file or uploaded PDFs past this size, but all of the documents over this limit will be discarded. It's set in [worker-conf/application.conf](https://github.com/overview/overview-server/blob/master/worker-conf/application.conf):

    # Maximum number of documents to retrieve for a document set
    max_documents=200000

But that doesn't guarantee that the worker process has enough memory to actually succeed. You need to change the command line the worker JVM starts with, in [ runner / src / main / scala / org / overviewproject / runner / Main.scala](https://github.com/overview/overview-server/blob/master/runner/src/main/scala/org/overviewproject/runner/Main.scala)

    Seq(Flags.DatabaseUrl, Flags.DatabaseDriver, "-Dlogback.configurationFile=workerdevlog.xml", "-Xmx2g"),

That "-Xmx2g" means give the worker a maximum of 2GB of memory to play with.

In normal operation you would set max_documents so that all user document sets are going to be truncated  rather than running out of memory on the worker. This seems to be about 2GB per hundred thousand documents. It does depend on the length of each document, though, so really you can only aim for "almost all".

If you want to try your luck getting that huge document set in, set max_documents some huge number and give the worker as much physical memory as you have, less a half gig or so for the OS.

