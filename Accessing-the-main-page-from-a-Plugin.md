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

## Automatic "notify:" Messages from Overview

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

Overview will post these messages to the plugin iframe, each containing `event` and `args`, whether or not you have added a listener.

### Calls that "return" values

As mentioned above, there is no return value from `window.postMessage()`. But you _can_ request that Overview send a `notify:` message. This is especially important when your plugin's iframe first loads: first your plugin needs to start listening for messages, and _then_ it can request that Overview notify it of what it cares about.

For instance:

```javascript
window.addEventListener('message', function(ev) {
  if (ev.data.event === 'notify:documentListParams') {
    console.log("The document list is now: " + JSON.stringify(ev.data.args[0]))
  }
})

window.postMessage({ call: 'notifyDocumentListParams' }, '*')
// Very soon, Overview will send a 'notify:documentListParams' message.
```

## List of notify: messages

The Overview web client will automatically send these messages to your plugin after their values change or your plugin requests them.

* `notify:documentListParams`: `args[0]` contains the DocumentListParams, an Object describing the current search criteria for the documents the Overview web client is displaying. In this guide, we've used `{ q: "search" }` as a frequent example. See https://github.com/overview/overview-server/blob/master/web/js/apps/Show/models/DocumentListParams.js for living documentation.
* `notify:documentList`: `args[0]` contains an Object with `{ length: <Number> }`. The document list length changes to `null` whenever the user tries to search for new documents; it will change to non-`null` when the server responds with a count.
* `notify:documentSet`: `args[0]` contains a DocumentSet Object. This has a `metadataSchema` Object describing all metadata fields.
* `notify:document`: `args[0]` contains an Object with `{ id, title, snippet, pageNumber, url, metadata, indexInDocumentList }`.