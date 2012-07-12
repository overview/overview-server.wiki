# Steps to (approximately) replicate prototype functionality
Roughly week-long iterations?


# User Stories
### Create "new login" feature https://github.com/overview/overview-server/issues/1
* Design user account database
* Return error if account exists
* Create new account if it doesn't exist
* Design and document method for storing passwords and personal info securely
* Use email address as account name? What other info do we need?
* Do we need verification of account creation?
* Do we need password strength checking?
* Do we need change password feature?
* Do we store document cloud credentials?


### Login feature https://github.com/overview/overview-server/issues/2
* Understand Play's authentication mechanism
* When not logged in, accessing any page results in request to login
* On incorrect login, return appropriate error
* On correct login, goto originally requested page, with authentication set.
* Associate documentsets, trees, etc. with user who created them 
* How do we handle repeated. unsuccessful login attempts?
* Are some pages public?

### Doc-list page https://github.com/overview/overview-server/issues/3
* List document sets associated with user
* Clicking on document set leads to tree view
* Do we list all document sets?
* What other operations do we need to support? Delete?
* Is "Document Set" the right term for users? "Project" might be an alternative.

### DocSet Viewer: Tree View https://github.com/overview/overview-server/issues/4
* Model redesign needed for more efficiency

### Client API: tags https://github.com/overview/overview-server/issues/10
* Add a tag to a selection of Documents
* Rename a tag in a selection of Documents
* Delete a tag from a selection of Documents
* Should there be a global tag rename?

### Client API: /root, /nodes https://github.com/overview/overview-server/issues/11
* Model redesign needed

### Worker: Tree generation https://github.com/overview/overview-server/issues/14
* Get documents associated with a query/document cloud query 
* Generate Tree
* Save Tree to database
* Communicate via RabbitMQ
* Handle errors, including no doc cloud access, crashing worker process, exception in worker process
* Should document retrieval be a separate process?

### Undo https://github.com/overview/overview-server/issues/18
* Decide what user actions are undoable
* Save actions in Database
* Undo last action
* How deep is undo command stack and how long does it last? Do we have a session concept? 
* How do users initiate undo in UI?
* Is there client side undo? Node selection and expansion for example.
* What does browser back button do?
* do we need redo?

### Staging Server https://github.com/overview/overview-server/issues/20
* Create Heroku server with worker dyno
* Documented process for deployment to staging server
* Documented testing process
* Can we do clean install (eg. wipe out Database)?

### Import from document cloud https://github.com/overview/overview-server/issues/21
* Figure out how to get and deal with Document Cloud credentials.
* Return list of user projects
* Create new Overview project from Document Cloud project (kicking off worker process)
* Are there any issues with sending document cloud credentials to worker process (cleartext password in our database)?

### Write Selenium tests https://github.com/overview/overview-server/issues/29
* Figure out which acceptance test framework to use
* Run acceptance tests separately from unit tests

### User Guide
* Should pages have help button?

### Errors
* multiple tabs/browsers leading to inconsistent states
* 404 Errors

### Deployment
* Document process for deploying to live server
* Manage database changes

### Not listed:
* DocSetView: tag list https://github.com/overview/overview-server/issues/7
* DocSetView: selection tag list https://github.com/overview/overview-server/issues/8
* DocSetView: selection term list https://github.com/overview/overview-server/issues/9
* worker: language processing https://github.com/overview/overview-server/issues/15
* Create test document set from prototype data https://github.com/overview/overview-server/issues/26
* Create test document set, project, and account in DocumentCloud https://github.com/overview/overview-server/issues/27
* Concatenate CoffeeScript files https://github.com/overview/overview-server/issues/33
* Intermittent NumberFormatException errors https://github.com/overview/overview-server/issues/36
ermittent NumberFormatException errors https://github.com/overview/overview-server/issues/36
