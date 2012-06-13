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
* create the Overview user: `createuser -h localhost --no-superuser --no-createrole --createdb -P overview` and enter a  password
* create the Overview db, owned by that user: `createdb -h localhost -O overview overview`

## You'll want pgAdmin too
* get it [here](http://www.pgadmin.org/download/macosx.php)
