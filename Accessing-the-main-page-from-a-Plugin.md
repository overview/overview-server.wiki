Sometimes, a plugin will want to reach outside of its iframe. It will want to:

* get state
* set state
* listen for state changes

To do this, use [window.postMessage()](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage).

# Example Code

Here's a plugin that documents how to set Overview's selection from within a plugin:

https://github.com/overview/overview-apps/blob/master/document-list-params/show.html

# Guide To Overview's window.postMessage() Interface

## Message-sending Concepts

Here's what you need to know:

* This interface is made for plugins to control the **Overview web client** on behalf of the user.
* `window.parent.postMessage()` happens from the **plugin web page**. If you want your plugin's HTTP backend to control Overview's web client, you'll need to do it through your plugin web page.
* `window.parent.postMessage(...)` returns immediately, and it never gives a return value.
* Your plugin web page can _only_ `postMessage` to the Overview web client it appears in: it cannot message any other recipient. In particular, the Overview web client is _not_ the [Overview REST API](https://overviewproject.docs.apiary.io/), nor is it Overview's web server. (Your plugin may access Overview's REST API over traditional HTTP; it may not send requests to Overview's HTTP web server outside of the API.)

## Calling Conventions

Think of a `postMessage()` call like a function call. Here's an example:

```javascript
const message = {
  call: 'refineDocumentListParams', // call
  args: [ { q: 'search' } ],        // arguments
}
window.postMessage(message, '*')    // postMessage() with message and origin
```

* The **call** is one of the messages documented below.
* The **args** is an Array of arguments. Most calls accept one argument, so use a single-element Array.
* `window.postMessage()` requires an "origin" argument, and we passed `'*'` here. That's a red flag, so let's go into detail. The _origin_ security layer lets your plugin prevent itself from sending a message to a server you don't expect. That keeps your plugin's _data_ away from an evil Overview lookalike. If your plugin derives its data from a valid `apiKey` (which an evil Overview lookalike can't guess), and if your plugin is accessible from multiple Overview instances (such as a development instance, a staging instance and a production instance), then it makes sense to pass `'*'` as the origin. Many plugins don't store any data _at all_: for them, an origin of `'*'` is fine.

## Automatic Messages from Overview

The Overview web page will keep your plugin abreast of what the user is doing. Listen for its messages like this:

```javascript
window.addEventListener('message', function(ev) {
  // TODO make sure ev.origin is what we expect. This is only important if your
  // plugin opens an iframe itself -- in that case, this message may come from its
  // parent or its child iframe, and we want to adjust our actions accordingly

  console.log(`Event: ${JSON.stringify(ev.data.event)}`)    // e.g. "notify:documentListParams"
  console.log(`Arguments: ${JSON.stringify(ev.data.args)}`) // e.g. [ { q: "search" } ]
  // (Now do something with the message, if you care about it.)
})
```

Overview will post these messages to the plugin iframe, each containing `event` and `args`, whether or not you add a listener.

