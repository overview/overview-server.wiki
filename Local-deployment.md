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

     # Message broker configuration

     message_queue.broker_uri=${MESSAGE_BROKER_URI}
     message_queue.username=${MESSAGE_BROKER_USERNAME}
     message_queue.password=${MESSAGE_BROKER_PASSWORD}
     message_queue.queue_name="/queue/document-set-commands"
     message_queue.file_group_queue_name="/queue/file-group-commands"
     message_queue.clustering_queue_name="/queue/clustering-commands"


Configuration options will be set by environment variables, like `${MAIL_FROM}`. You can also specify the values directly in the file (eg. `mail.from="foo@bar.com"`).

Explanation of variables:

* `APPLICATION_SECRET` - A random string of characters used to hash session cookies. Play provides a 65 character length key. One way to generate a secret is http://www.wolframalpha.com/input/?i=generate+key+65+characters.
* `DATABASE_URL` - The location of the database in the format `postgres://username:password@host/dbname`
* `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` - Configuration and credentials for a mail server that will send user registration emails.
* `SMTP_SSL` - `true` if your mail server uses ssl, `false` otherwise
* `MAIL_FROM` - The user that will send registration email, eg `no-reply@bar.com`)
* `MESSAGE_BROKER_USERNAME`, `MESSAGE_BROKER_PASSWORD` - comment out or delete these lines if you're ok with the defaults in `application.conf`. If you want to change the credentials, make the appropriate changes in the message broker configuration.

# Worker configuration

Create a file called something like `worker-conf/local.conf`. When you start the workers, make sure to specify `-Dconfig.resource=local.conf` as an option.

The file should look something like this:

    include "application"

    message_queue.username=${MESSAGE_BROKER_USERNAME}
    message_queue.password=${MESSAGE_BROKER_PASSWORD}

Set the variables to the same values used in the server configuration.

# Configuring the message broker

Changing the message broker configuration is only necessary if you're uncomfortable with the username/password for message broker client being public
