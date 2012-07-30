# Steps to (approximately) replicate prototype functionality
Roughly week-long iterations? Date indicates iteration end.


## August 1
* Complete model redesign, for node, selection, PersistentDocumentList queries
* Client: tree view with pan and zoom https://github.com/overview/overview-server/issues/4
* Worker: unit tests for document retrieval and parsing
 
## August 8
Tags can be added, renamed, and removed. System can be deployed to staging server.
* Client API: tags https://github.com/overview/overview-server/issues/10
* Client: tagging UI
* Staging Server https://github.com/overview/overview-server/issues/20
* Worker: edge sampling / cluster generation  https://github.com/overview/overview-server/issues/14

## August 15
User authentication system introduced, with hardcoded user(s). Acceptance test framework selected.
* Login feature https://github.com/overview/overview-server/issues/2
* Client: let users log in 
* Write Selenium tests https://github.com/overview/overview-server/issues/29
* Worker: retrieve document set asynchronously (via Future.select()?)

## August 22
User can see associated Document cloud project and start analysis on them.
* Import from document cloud https://github.com/overview/overview-server/issues/21
* Doc-list page https://github.com/overview/overview-server/issues/3
* Worker: Error handling / propagate state back to server

## August 29
Users can create new accounts
* Create "new login" feature https://github.com/overview/overview-server/issues/1

## September 5
User can undo actions. 
* Undo  https://github.com/overview/overview-server/issues/18

## September 12
* Client: concatenate CoffeeScript files https://github.com/overview/overview-server/issues/33
* Communicate via RabbitMQ, handling errors related to worker not completing a request. 

## September 19
## September 26


### Unscheduled issues
* Client API: /root, /nodes https://github.com/overview/overview-server/issues/11
* DocSetView: tag list https://github.com/overview/overview-server/issues/7
* DocSetView: selection tag list https://github.com/overview/overview-server/issues/8
* DocSetView: selection term list https://github.com/overview/overview-server/issues/9
* worker: language processing https://github.com/overview/overview-server/issues/15
* Create test document set from prototype data https://github.com/overview/overview-server/issues/26
* Create test document set, project, and account in DocumentCloud https://github.com/overview/overview-server/issues/27
* Concatenate CoffeeScript files https://github.com/overview/overview-server/issues/33
* Intermittent NumberFormatException errors https://github.com/overview/overview-server/issues/36

# User Stories

### User Guide
* Should pages have help button?

### Errors
* multiple tabs/browsers leading to inconsistent states
* 404 Errors

### Deployment
* Document process for deploying to live server
* Manage database changes

