## User-action logging

We log all actions the user takes, to improve usability. For instance, we log when the user clicks a document in the document-list part of the page. The client collects these actions and sends them in batches to the server, after a few seconds.

We only use this log to study metrics and usability. As a design requirement, nothing in the database can depend upon these logs being consistent or valid. We could conceivably add a "disable logging" toggle on the client, for privacy.

All this logging is done in CoffeeScript in the `controllers`. To log:
* Add `log = require('globals').logger.for_component('my_controller')` at the top of the file
* Call `log(action, details)` in the controller whenever something happens

[controllers/log_controller.coffee](https://github.com/overview/overview-server/blob/master/app/assets/javascripts/controllers/log_controller.coffee) polls the global `logger` variable and updates as needed. It sends updates to [controllers/LogEntryController.scala](https://github.com/overview/overview-server/blob/master/app/controllers/LogEntryController.scala).