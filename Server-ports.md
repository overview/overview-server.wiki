These are the default ports each process will use...

## web-server

* Port 9000: HTTP web server. Must be accessible to load balancer or end-user.
* Port 9031: Akka (listens for messages from worker). Must be accessible to `worker`. Configure with `MESSAGE_BROKER_CLIENT_PORT`.

## worker

* Port 9030: Akka (listens for messages from web-server). Must be accessible to `web-server`. Configure with `MESSAGE_BROKER_PORT`.

## database (Postgres)

We provide a PostgreSQL server on port `9010` in our Docker containers, for both `overview-local` and Development modes.

The Postgres server must be accessible from `web-server` and `worker`.

Advanced users only: if you prefer to manage your own PostgreSQL server, go ahead! If you want to use the default PostgreSQL port of 5432, for instance, just set `DATABASE_PORT` to `5432`.

## cache (Redis)

We provide a Redis server on port `9020` in our Docker containers, for both `overview-local` and Development modes.

The Redis server must be accessible from `web-server`.

Advanced users only: if you prefer to manage your own Redis server, go ahead! If you want to use the default Redis port of 6379, for instance, just set `REDIS_PORT` to `6379`.