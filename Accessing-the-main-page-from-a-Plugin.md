Sometimes, a plugin will want to reach outside of its iframe. It will want to:

* get state
* set state
* listen for state changes

We use [window.postMessage()](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage) for this.