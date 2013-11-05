Assumptions:
* No SSL for server
* Web server, workers, search index, and message broker all run on the same host

# Configuring the web server

Create a file called something like `conf/local.conf`. When you start the server, make sure to specify `-Dconfig.resource=local.conf` as an option.

The file should look something like this:

     include "application"

     assets.compress=yes
     overview.multi_user=true

     application.secret=${APPLICATION_SECRET}
     db.default.url=${DATABASE_URL}

     smtp.mock=false
     smtp.host=${SMTP_HOST}
     smtp.port=${SMTP_PORT}
     smtp.ssl=${SMTP_SSL}
     smtp.user=${SMTP_USERNAME}
     smtp.password=${SMTP_PASSWORD}

     mail.from=${MAIL_FROM}


Configuration options will be set by environment variables, like `${MAIL_FROM}`. You can also specify the values directly in the file (eg. `mail.from="foo@bar.com"`).

Explanation of variables:

* `APPLICATION_SECRET` - A random string of characters used to hash session cookies. Play provides a 65 character length key. One way to generate a secret is http://www.wolframalpha.com/input/?i=generate+key+65+characters.
* `DATABASE_URL` - The location of the database in the format `postgres://username:password@host/dbname`
* `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` - Configuration and credentials for a mail server that will send user registration emails.
* `SMTP_SSL` - `true` if your mail server uses ssl, `false` otherwise
* `MAIL_FROM` - The user that will send registration email, eg `no-reply@bar.com`)

# Worker configuration

When starting the worker processes (`worker` and `documentset-worker`), specify:

    -Ddatasource.default.driver=org.postgresql.Driver \
    -Ddatasource.default.url="<database_url>" 

Where `database_url` points to your database as decribed above.
