Here are some collected command lines and SQL snippets that have proven useful during development of Overview

### Connect to the dev database
Afrer running `./dev` to start the development server, run `auto/psql.sh overview-dev` to get a PSQL prompt connected to the development database

### Run only specific tests
`./sbt "test-only *DocumentSetFileControllerSpec"`

This will work for the main server (aka overview-web). To do this for another project, e.g. worker, common, do

`./sbt "; project common; test-only *ContentDispositionSpec"`

[More](https://github.com/overview/overview-server/wiki/Setting-up-a-development-Environment#hacking-the-worker).

### Really, really clean
Run the `auto/clean-fully.sh` script. Cleans up "everything SBT ever did."

### Dump a document set, like we do for clustering

First, run `./sbt worker/stage` once.

Then something like: `DATABASE_PORT=9010 DATABASE_NAME=overview-dev worker/target/universal/stage/bin/worker -main com.overviewdocs.clustering.DumpDocuments 1 > dump`

### Run an integration test

`cd test/integration && mocha --grep PdfUpload`

Notes:

* `ls test/integration/test` to see the full list of test files
* The `--grep` argument is a regex, and it applies to the full test name. So you can use, say, `PdfUpload.*in.the.default.tree`
* On Linux, use `xvfb-run mocha` instead of just `mocha` to hide Firefox, so you can multitask in peace.

### View document conversion times (and other logs)
* Start `overview-manage show-logs`
* Browse to `http://localhost:9292`
* Click the "Load" icon in the upper-right, then choose "Conversion".
You should see how many conversions we've had recently, and whether they've been quick, slow, very slow or ridiculously slow.

### Turn tooltips back on for a particular use
`UPDATE "user" SET tree_tooltips_enabled = TRUE WHERE email = 'user@useremail.com';`

### How many release build downloads from github?
https://api.github.com/repos/overview/overview-server/releases
 