# Steps to (approximately) replicate prototype functionality
Roughly week-long iterations? Date indicates iteration end.


## August 1
* ✓ Complete model redesign, for node, selection, PersistentDocumentList queries
* ✓ Server: API for /root, /nodes https://github.com/overview/overview-server/issues/11
* ✓ Pretty document set list page https://github.com/overview/overview-server/issues/42
 
## August 8
Tags can be added, renamed, and removed. System can be deployed to staging server.
* ✓ Server: tags API https://github.com/overview/overview-server/issues/10
* ✓ Worker: save generated trees to DB https://github.com/overview/overview-server/issues/50
* ✓ Client: tagging UI https://github.com/overview/overview-server/issues/7  https://github.com/overview/overview-server/issues/8
* ✓ Worker: retrieve document set asynchronously https://github.com/overview/overview-server/issues/31

## August 15
✓ User authentication system introduced, with hardcoded user(s). Acceptance test framework selected.

## August 22
User can see associated Document cloud project and start analysis on them.
* ✓ [Jonas] Server: Server-side authentication https://github.com/overview/overview-server/issues/2
* ✓ [Adam] Client: Login on main page. Use bootstrap, proper page.
* ✓ [Adam] Client: delete document set https://github.com/overview/overview-server/issues/51 
* Worker: generate node descriptions https://github.com/overview/overview-server/issues/57
* [✓ Adam,Jonas,Jonathan] Document set progress reporting / error handling / propagate state back to server / display for client https://github.com/overview/overview-server/issues/55 https://github.com/overview/overview-server/issues/58 https://github.com/overview/overview-server/issues/65
* ✓ [Jonas] Staging Server: https://github.com/overview/overview-server/issues/20

## August 29
Users can create new accounts
* ✓ [Adam] TreeView: mouse-wheel zoom https://github.com/overview/overview-server/issues/71
* ✓ [Adam] TreeView: make scrollbar draggable https://github.com/overview/overview-server/issues/72
* ✓ [Adam] TreeView: style scrollbar https://github.com/overview/overview-server/issues/73
* [Adam] TreeView: show tag counts https://github.com/overview/overview-server/issues/74
* ✓ [Adam] Figure out emailing
* [Adam,Jonas] Server: Create "new login" feature https://github.com/overview/overview-server/issues/1
* ✓ [Adam] Client: pretty new user registration page https://github.com/overview/overview-server/issues/41
* [Adam,Jonas] Import from document cloud https://github.com/overview/overview-server/issues/21
* ✓ Create test document set, project, and account in DocumentCloud https://github.com/overview/overview-server/issues/27

## September 5
* [Jonathan] Buy SSL certificate
* [Jonas] Put SSL certificate onto server
* [Adam] TreeView: try pretty-printing https://github.com/overview/overview-server/issues/75
* [Adam] Client: pretty main page https://github.com/overview/overview-server/issues/39
* [Adam] Client: Add nav bar to all pages https://github.com/overview/overview-server/issues/54
* [Adam] Client: basic help and contact page page https://github.com/overview/overview-server/issues/43
* Visual design https://github.com/overview/overview-server/issues/52

## September 12
* [Adam,Jonas] Undo  https://github.com/overview/overview-server/issues/18
* [Adam] Client: Style all pages https://github.com/overview/overview-server/issues/53
* Communicate via RabbitMQ, handling errors related to worker not completing a request. 

## September 19
## September 26


### Unscheduled issues
* [Adam] Client: concatenate CoffeeScript files https://github.com/overview/overview-server/issues/33


### Errors
* multiple tabs/browsers leading to inconsistent states
* 404 Errors

### Deployment
* Document process for deploying to live server
* Manage database changes