## Basics
* Install Git 
* Install the Play 2.0 framework
* then, `git clone https://github.com/overview/overview-server.git`

## Local postgresql db
Basically, follow the directions at http://russbrooks.com/2010/11/25/install-postgresql-9-on-os-x
More specifically,

* on Mac, [install homebrew](https://github.com/mxcl/homebrew/wiki/installation). Then `brew install postgres`. On other OSes, figure it out and write it here!
* initialize postgres: `initdb /usr/local/var/postgres`
* start postgres: `pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start`. Maybe set this to run on login, as the link above describes for mac.
* create the Overview user: `createuser -h localhost --no-superuser --no-createrole --createdb -P overview` and enter password 'overview'
* create the Overview dev db, owned by that user: `createdb -h localhost -U overview overview-dev`
* create the Overview test db, also owned by overview: `createdb -h localhost -U overview overview-test`
* You'll want pgAdmin too. Get it [here](http://www.pgadmin.org/download/macosx.php)

## Eclipse setup
* Run `play compile`
* Run `play eclipsify`
* Startup Eclipse
* Follow directions at http://scala-ide.org/docs/tutorials/play20scalaide20/index.html 
** Setup the workspace to refresh automatically (but leave build automatically unchecked)
** Use Scala editor for html files
** Import overview-server, overview-worker, overview-common as 3 separate projects (in that order).
** Remove the `classes_managed` references, but do not add the `src_managed` directory
It's not perfect.

## JavaScript unit-testing

If you plan on hacking HTML and JavaScript, do this:

* Install CoffeeScript from http://coffeescript.org/ and make sure `coffee` is in your `PATH`
* From the project root, run `tests/assets/javascripts/test-server.sh` and leave it open
* Browse to `http://localhost:9876/capture` in every web browser you wish to test with, and keep the tabs open (these can be on different computers)
* Run `./tests/assets/javascripts/test-runner.sh`