# Steps to (approximately) replicate prototype functionality
Roughly week-long iterations? Date indicates iteration end.


## August 1
* Complete model redesign, for node, selection, PersistentDocumentList queries
* Server: API for /root, /nodes https://github.com/overview/overview-server/issues/11
* Pretty document set list page https://github.com/overview/overview-server/issues/42
 
## August 8
Tags can be added, renamed, and removed. System can be deployed to staging server.
* Server: tags API https://github.com/overview/overview-server/issues/10
* Client: tree view with pan and zoom https://github.com/overview/overview-server/issues/4
* Client: tagging UI https://github.com/overview/overview-server/issues/7  https://github.com/overview/overview-server/issues/8
* Staging Server: https://github.com/overview/overview-server/issues/20
* Worker: edge sampling / cluster generation  https://github.com/overview/overview-server/issues/14

## August 15
User authentication system introduced, with hardcoded user(s). Acceptance test framework selected.
* Server: Login feature https://github.com/overview/overview-server/issues/2
* Client: Let users log in 
* Worker: retrieve document set asynchronously https://github.com/overview/overview-server/issues/31
* Write Selenium tests https://github.com/overview/overview-server/issues/29
* Create test document set, project, and account in DocumentCloud https://github.com/overview/overview-server/issues/27

## August 22
User can see associated Document cloud project and start analysis on them.
* Import from document cloud https://github.com/overview/overview-server/issues/21
* Doc-list page https://github.com/overview/overview-server/issues/3
* Worker: Error handling / propagate state back to server

## August 29
Users can create new accounts
* Server: Create "new login" feature https://github.com/overview/overview-server/issues/1
* Client: pretty new user registration page https://github.com/overview/overview-server/issues/41 
* Client: pretty main page https://github.com/overview/overview-server/issues/39

## September 5
User can undo actions. 
* Undo  https://github.com/overview/overview-server/issues/18
* Client: basic help page https://github.com/overview/overview-server/issues/43

## September 12
* Client: concatenate CoffeeScript files https://github.com/overview/overview-server/issues/33
* Communicate via RabbitMQ, handling errors related to worker not completing a request. 

## September 19
## September 26


### Unscheduled issues
* DocSetView: selection term list https://github.com/overview/overview-server/issues/9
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