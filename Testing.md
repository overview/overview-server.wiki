## Run only specific tests

    ./sbt "test-only *DocumentSetFileControllerSpec"

This will work for the main server (aka overview-web). To do this for another project, e.g. worker, common, do

    ./sbt "; project common; test-only *ContentDispositionSpec"
