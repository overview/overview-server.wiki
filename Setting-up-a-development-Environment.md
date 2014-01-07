## Basics

You need to be comfortable with command-line tools.

* Install Git. You can follow the directions at https://help.github.com/articles/set-up-git, which provides native apps for Mac OS X and Windows.
* Run `git clone https://github.com/overview/overview-server.git` to download the project where you want it.

## Set up a local PostgreSQL database

### On Mac OS X
Basically, follow the directions at http://russbrooks.com/2010/11/25/install-postgresql-9-on-os-x .
More specifically,
* [install homebrew](https://github.com/mxcl/homebrew/wiki/installation). Then `brew install postgres`.
* Do NOT install the adminpack extension.
* initialize postgres: `initdb /usr/local/var/postgres`
* Edit `/usr/local/var/postgres/postgresql.conf`, to set `max_connections = 48`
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
* create the Overview user: `createuser -h localhost --no-superuser --no-createrole --no-createdb -P overview` and enter password 'overview'
* create the "overview-dev" db, owned by that user: `createdb -h localhost overview-dev --owner=overview`
* create the "overview-test" db, also owned by overview: `createdb -h localhost overview-test --owner=overview`
* If you would like to use a different username or database, please contact [the overview-dev group](https://groups.google.com/forum/?fromgroups=#!forum/overview-dev)
* Don't worry about creating tables and such: that will happen automatically.

## <a id="launching" />Launching Overview on your development machine

Run this in the `overview-server` directory:

    ./run

The first time you launch it, it will take a very long time: it will download all dependencies and compile all files. Expect to wait 30 to 60 minutes on a reasonably fast computer with a decent Internet connection.

You'll be able to tell when it's done because you'll see text like `[overview-server] [debug] application - [/queue/document-set-commands] Session created`.

Browse to [http://localhost:9000](http://localhost:9000) to see Overview in action.

Kill everything with Ctrl+C.

### Creating an Overview user
You have three options:

* Use the default admin login. User and password are 'admin@overview-project.org'.
* Register a new user from the main page. When you register, a confirmation "email" will be output on the console where you ran `./run`. Follow the link in the "email" to complete your registration.
* Or just run in single-user mode: In conf/application.conf, set `overview.multi_user=false`.

## Developing

### Running individual servers

When you're developing the workers, you probably won't want to keep them running all the time. So open one terminal and run this:

    ./run --exclude-servers worker,documentset-worker

Then open a second terminal and run this:

    ./run --only-servers worker,documentset-worker

Now you can run a compile-run-debug-edit cycle, by using Ctrl+C in the second terminal and leaving the first alone.

### Developing the web server

The Play framework gives a special command for starting the web server. If you use `play run` instead of `./run`, you may edit Scala files and they'll be recompiled on the next page load.

On your first terminal:

    ./run --exclude-servers=overview-server

On your second terminal:

    ./sbt run

You'll rarely need to kill the web server (on the second terminal): it will recompile most Scala files when they change. Read the Play documentation for more details.

### Setup Eclipse
* Get the Scala IDE for eclipse at http://scala-ide.org. If you are running Eclipse 4.2 (Juno), make sure you get the correct version of the plugin: http://scala-ide.org/download/nightly.html#scala_ide_helium_nightly_for_eclipse_42_juno
* The Scala IDE Set Diagnostic tool may recommend increasing memory. See http://wiki.eclipse.org/FAQ_How_do_I_increase_the_heap_size_available_to_Eclipse for details. To edit eclipse.ini, right click on the Eclipse icon and select "Show Package Contents". Eclipse.ini is in the Contents/MacOS folder.
* Install the Scala IDE Play plugin http://scala-ide.org/docs/tutorials/play/index.html
* In a terminal, run `./sbt all/compile`
* In a terminal, `play eclipse`
* Start Eclipse
* Import `overview-server` as a project, along with the following sub-directories:
* common
* worker-common
* documentset-worker
* worker

### Testing

* `./sbt test` runs the server tests _and_ sets up the test database (run this first!)
* `./sbt all/test` runs all the tests (server, workers)
* `./sbt it:test` runs the integration tests
* `./sbt {project}/test` runs the tests for subproject `{project}` only.

You may test projects while they are running in other terminals. You may run into problems if you run unit tests at the same time as integration tests, as they use the same database.

### JavaScript unit-testing

If you plan on hacking JavaScript, follow the instructions in `test/assets/javascripts/autotest/README.md`

### CSS editing speedups

If you are going to edit CSS files, follow the instructions in `auto/compile-less-on-linux.sh` for a huge speed increase.
    