Sometimes, a plugin will want to reach outside of its iframe. It will want to:

* get state
* set state
* listen for state changes

To do this, use [window.postMessage()](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage).

## Setting and watching the documentListParams

Here's a plugin that documents how to set the selection outside the iframe:

https://github.com/overview/overview-apps/blob/master/document-list-params/show.html