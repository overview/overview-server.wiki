## Overview
* We have two apps on Heroku: overview and overview-server. 
* You need to be logged in either as a collaborator or owner of the accounts in order to deploy the code. If you want to scale the web or worker dynos, you need to be logged in as owner, everything else should be possible as a collaborator.
* The staging and production servers need to be added as git remote repositories:

         git remote add heroku git@heroku.com:overview.git 
         git remote add staging git@heroku.com:overview-test.git

* We need to figure out how to backup the databases: https://devcenter.heroku.com/articles/pgbackups

## Deploy on Staging Server
1. Tag the release using the [[Tagging Policy]]
1. If you want to delete the database: `heroku pg:reset DATABASE`
1. Push the code to the server: `git push staging master`
1. Start up the worker dyno: `heroku ps:scale worker=1 --app overview-test`
1. Check running processes: `heroku ps --app overview-test`
1. Monitor output in a separate terminal: `heroku log --app overview-test`
1. Start the app at http://overview-test.herokuapp.com/documentsets
1. Run [[Manual integration tests]]
1. If the tests pass, deploy on Production Server

## Deploy on Production Server
Worker process should already be running.

1. Backup the database somehow
1. Push the code to the server: `git push heroku master`
1. Check running processes: `heroku ps --app overview`
1. Monitor output in a separate terminal: `heroku log --app overview`
1. Start the app at http://overview-project.org/documentsets
1. Run [[Manual integration tests]]
