If you have both overview and overview-test setup, you need to use `--app overview` or `--app overview-test` at the end of the commands to disambiguate.

## References
[Heroku getting started guide](https://devcenter.heroku.com/articles/quickstart) 

[Managing SSH keys](https://devcenter.heroku.com/articles/keys)

## Getting started


Create an account on [Heroku](https://api.heroku.com/signup/devcenter) and ask another developer to add you as a collaborator to the Overview and Overview-test applications.

Install the [Heroku toolbelt](https://toolbelt.heroku.com/)

Login to Heroku, using `heroku login`. You will be prompted for your Heroku credentials and your public key will be uploaded Heroku (see [Managing SSH keys](https://devcenter.heroku.com/articles/keys) for details on how to control which keys Heroku uses.)

Setup remote repositories:

    git remote add heroku git@heroku.com:overview.git
    git remote add staging git@heroku.com:overview-test.git

## General

Deploy:

    git push heroku master
    git push staging master


Start and stop worker process (substitute `web` instead of `worker` to start and stop the web process):

    heroku ps:scale worker=1 
    heroku ps:scale worker=0

Lists various configuration parameters:

    heroku config

View currently running processes:

    heroku ps

View a running log:

    heroku logs --tail

## Database

Connect to the database:

    heroku pg:psql DATABASE

Delete database:

    heroku pg:reset DATABASE