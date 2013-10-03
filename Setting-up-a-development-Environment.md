## Basics
* Install Git. You can follow the directions at https://help.github.com/articles/set-up-git, which provides native apps for Mac OS X and Windows.
* Install the Play 2.1.5 framework. You can grab the official releases from http://www.playframework.com/download. Note that Overview will probably not work with Play-2.2.
* then, `git clone https://github.com/overview/overview-server.git`
* install Foreman (https://github.com/ddollar/foreman)

## Set up a local postgresql database

### On Mac OS X
Basically, follow the directions at http://russbrooks.com/2010/11/25/install-postgresql-9-on-os-x .
More specifically,
* on Mac, [install homebrew](https://github.com/mxcl/homebrew/wiki/installation). Then `brew install postgres`.
* Do NOT install the adminpack extension.
* initialize postgres: `initdb /usr/local/var/postgres`
* Edit /usr/local/var/postgres/postgresql.conf, to set max_connections = 48
* But Postgres needs more shared memory to support this many connections, so:
```
   sudo sysctl -w kern.sysv.shmmax=8388608
   sudo sysctl -w kern.sysv.shmall=2048
```
You may want to set these commands to run at startup.
* start postgres: `pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start`. Maybe set this to run on login, as the link above describes for mac.
* You may want pgAdmin too. Get it [here](http://www.pgadmin.org/download/macosx.php)

### On Ubuntu
* `sudo apt-get install postgresql-9.1`
* To start postgres: `sudo /etc/init.d/postgresql start`
* The installation creates a 'postgres' superuser

### On all platforms (after the above steps)
* create the Overview user: `createuser -h localhost --no-superuser --no-createrole --createdb -P overview` and enter password 'overview'
* create the Overview dev db, owned by that user: `createdb -h localhost overview-dev --owner=overview`
* create the Overview test db, also owned by overview: `createdb -h localhost overview-test --owner=overview`
* If you are using different values for your database, you need to modify the following files:
    * In `conf/application.conf`, change the `db.default.url` setting.
    * In `project/ProjectSettings.scala`, change `appDatabaseUrl` and `testDatabaseUrl`.
    * In `.env`, change `DATABASE_PROPS`
* You need to run the database evolutions to setup all the database tables. The simplest way is to run `play test`. You may want to wait until you have downloaded all 3rd party dependencies, as specified in [Launching Overview on your development machine](#launching) .


## <a id="launching" />Launching Overview on your development machine

### The first time
The first time you want to launch Overview, all third-party dependencies need to be downloaded. To ensure this:

     play all/compile
     play message-broker/update
     play search-index/update

These commands should be run any time the version of Play changes, as well. 

Then you have to let Play setup all the database tables. Do this by running

     play run

then browse to `localhost:9000`. Play will ask you if you want to apply an evolution. Say yes. Then,

    foreman start

to bring up the other processes that Overview uses, such as the indexer. 

### Creating an Overview user
You've got three options

* Use the default admin login. User and password are 'admin@overview-project.org'
* Register a new user from the main page. The confirmation "email" will be printed out to the console where you ran `play run.` Get the confirmation link from there.
* Or just run in single user mode. In conf/application.conf, set `overview.multi_user=false` 

### Normal launch
After you've installed all the dependencies and accepted the database evolution, the below commands are sufficient for a normal launch:

    foreman start
    play run

The fist command starts the the message queue (message broker), search index, and all the workers. The second starts the main server process.

Then browse to `localhost:9000`

## Developing

### Setup Eclipse
* Get the Scala IDE for eclipse at http://scala-ide.org. If you are running Eclipse 4.2 (Juno), make sure you get the correct version of the plugin: http://scala-ide.org/download/nightly.html#scala_ide_helium_nightly_for_eclipse_42_juno
* The Scala IDE Set Diagnostic tool may recommend increasing memory. See http://wiki.eclipse.org/FAQ_How_do_I_increase_the_heap_size_available_to_Eclipse for details. To edit eclipse.ini, right click on the Eclipse icon and select "Show Package Contents". Eclipse.ini is in the Contents/MacOS folder.
* Install the Scala IDE Play plugin http://scala-ide.org/docs/tutorials/play/index.html
* In a terminal, run `play all/compile`
* In a terminal, `play eclipse`
* Startup Eclipse
* Import `overview-server` as a project, along with the following sub-directories:
* common
* worker-common
* documentset-worker
* worker

### Testing

* `play all/test` runs all the tests
* `play it:test` runs the integration tests
* `play test` runs the server tests only
* `play {project}/test` runs the tests for subproject `{project}` only.
* `foreman start -c queue=1,documentSetWorker=1` starts the message queue and documentset-worker only. This incantation allows you to run the queue and documentset worker continuously, while developing the worker, and starting it with `play worker/run`. To start the worker, use the parameter `worker=1`.

### JavaScript unit-testing

If you plan on hacking JavaScript, follow the instructions in `test/assets/javascripts/autotest/README.md`

### CSS editing speedups

If you are going to edit CSS files, follow the instructions in `auto/compile-less-on-linux.sh` for a huge speed increase.
    