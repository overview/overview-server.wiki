If you have both overview and overview-test setup, you need to use `--app overview` or `--app overview-test` at the end of the commands to disambiguate.


## Getting started


Create an account on [Heroku](https://api.heroku.com/signup/devcenter) and ask another developer to add you as a collaborator to the Overview and Overview-test applications.

Install the [Heroku toolbelt](https://toolbelt.heroku.com/)

Login to Heroku, using `heroku login`. You will be prompted for your Heroku credentials and your public key will be uploaded Heroku (see [Managing SSH keys](https://devcenter.heroku.com/articles/keys) for details on how to control which keys Heroku uses.)

Setup remote repositories:

    git remote add heroku git@heroku.com:overview.git
    git remote add staging git@heroku.com:overview-test.git

## General

Deploy (note that the commands must be run as the app owner for evolutions to run successfully):

    git push heroku master
    git push staging master

Push local branch `bugfix` to staging server:

    git push staging bugfix:master


Start and stop worker process (substitute `web` instead of `worker` to start and stop the web process):

    heroku ps:scale worker=1 
    heroku ps:scale worker=0


    heroku restart            
Lists various configuration parameters:

    heroku config

View currently running processes:

    heroku ps

View a running log (Heroku only keeps the last 1500 lines of the log):

    heroku logs --tail      # View all the log output and continue to monitor the stream
    heroku logs -s heroku   # View only logs from Heroku system, such as the router
    heroku logs -s app      # View only logs from our application

## Database

Connect to the database:

    heroku pg:psql

Delete database:

    heroku pg:reset DATABASE  # DATABASE parameter may be optional


