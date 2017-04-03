Welcome to the overview-server wiki!

For user documentation, please see the [Overview blog](https://blog.overviewdocs.com/)

## What are we working on?

* Our main [Issue tracker](https://www.pivotaltracker.com/n/projects/928628)
* If *you* have an issue, add it to our [Github issues](https://github.com/overview/overview-server/issues?state=open)

## Running Overview on your own computer

* [Installing and Running Overview](https://github.com/overview/overview-local)
* [[Configuration]]
* [[Handling huge document sets]]

## Developing
* [[Setting up a development environment]]
* Writing Plugins
  * [[Overview API Overview]]
  * [[Developing your first Overview Plugin]]
  * [[Writing a Plugin]]
  * [[Accessing the main page from a Plugin]]
  * [Overview API reference](http://docs.overviewproject.apiary.io/)
  * [[Plugins on Docker Hub]]
  * [[List of Overview Plugin projects]]
* [[Incantations]] -- command line recipes for solving specific problems
* [[Manual Integration Tests]]
* [[Git Workflow]]

## Deploying Overview

Most deployments are though the Dockerized overview-local. 
* [Installing and Running Overview](https://github.com/overview/overview-local)
* How to [update overview-local container images](https://github.com/overview/overview-server/wiki/Updating-docker-images-for-overview-local-deployment) after making changes to the source in overview-server.
* Deployment [[Tagging Policy]]

Some other useful things you may want to do
* [[Reindexing documents]]
* [[Configuring a reverse proxy server]]

We also have a legacy AWS deployment system based on a series of scripts. You almost certainly will not use this.
* [[Deploying and releasing]] -- everyday commands
* [[Deploying from scratch to Amazon]]
* [[Managing Overview on Amazon]]
* [[Creating staging instances on Amazon]]
* [[Viewing logs]]

## Design documents

* [[Glossary]]
* [[Coding Style]]
* [[Server Ports]]
* [[SQL]]
* [[Security]]
* [[Internationalization]] (also known as "i18n")
* Plugins
  * [[Plugin FAQ]]

