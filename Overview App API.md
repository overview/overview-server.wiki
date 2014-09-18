An Overview App is a program that uses Overview.

You can make one. You know you want to.

Using Overview's App API you can drive Overview's document handling engine from your own code, create new visualizations that replace Overview's default Topic Tree, or write interactive document handling or data extraction apps.

![Overview visualization plugin - your visualization goes here!](http://i.imgur.com/uK3t88W.png)

## Architecture
Here's a diagram of a simple app:

![Standalone App Diagram](https://docs.google.com/drawings/d/1JsKocMsVSl3yybwcG1phKkUCM3tNDwKo0Dkg42nc2lk/pub?w=459&h=300)

Here's what it means:

* Overview is a web service that stores documents.
* Your App is a program that you write (possibly from scratch). Use whatever programming language you like.
* Your App can read and write information on Overview using [API methods](http://docs.overviewproject.apiary.io/).
* Overview does not control or restrict your App. You may store as much data as you wish in Overview's databases; you may use as many or as few API calls as you wish.

Your app gets access to the text of all documents and can read and write document tags and metadata. It can optionally render an HTML/JS page to be displayed inside the visualization iframe within the Overview UI, called a "View."

In general, Overview handles all the boring parts: importing the documents, displaying them, search, persistence for private data, etc. All you have to write is the text processing and interactive visualization.

Your app can read the text of all documents in the document set, as well as document tags and metadata (extra fields imported along with the documents, such as extra columns in the [CSV that Overview reads](http://overview.ap.org/blog/2014/05/importing-documents-from-a-csv-file/)). Your plugin can also write metadata, which allows the creation of machine-assisted tagging or information extraction applications.

Apps can set a selection (a set of documents), and must respond to selection changed events. In this way, apps written by different authors can be used together. For example, a user could select all documents within a certain geographic region using a map visualization, then see where these documents fall in time by viewing that same selection in a timeline visualization. 

App calls to Overview:
- get document text and other attributes
- search document set, returning list of matching documents
- write/read persistent objects (use this to store state or preprocessed data)
- read/write document metadata (shared by all apps, visible to user.)
- set selection (a selection is a list of documents)

Overview calls to App
- display visualization, if your app creates Views (see below; render HTML/JS for iframe)
- selection changed (plugin should change highlighted or displayed objects)


### What an app looks like

Here's an example simple Node app, written in JavaScript. It searches for documents containing the word `"word"` and then tags them.

***Warning*** Overview's API isn't complete yet! These methods might not all work.

```javascript
var documentSetId = 1; // REPLACE ME
var apiToken = 'api-token'; // REPLACE ME
var search = 'word'; // REPLACE ME
var request = require('request');

function path(end) {
  return 'https://www.overviewproject.org/api/v1/document-sets/' + documentSetId + end;
}

var req = request.defaults({
  auth: { user: apiToken, pass: 'x-auth-token' }
});

function GET(path, done) {
  req.get(path(path), done);
}

function POST(path, json, done) {
  req.post({ url: path(path), method: 'post', json: json }, done);
}

console.log('Fetching list of document IDs containing search string', search);
GET('/documents?fields=id&q=' + encodeURIComponent(search), function(error, response, ids) {
  if (error) throw error;

  if (ids.length == 0) {
    console.log('No matches. Exiting.');
  } else {
    console.log('Number of matches:', ids.length);

    console.log('Creating tag');
    POST('/tags', { title: "App search results: " + search }, function(error, response, tag) {
      if (error) throw error;

      console.log('Tagging documents');
      var idPairs = ids.map(function(id) { return [ id, tag.id ] });
      POST('/document-tags', idPairs, function(error, response, body) {
        console.log('Tagged ' + body.length + ' documents');
      }));
    }));
  }
}));
```

### View Apps

A standalone app is missing a user interface. You can make your standalone app into a full-fledged interactive application, but you'll probably end up to re-implementing search, tags, document lists, and so on.

You're probably using Overview because you don't hate the website. Now you can put your program _in_ Overview, like the picture above. Here's a diagram of how the pieces fit together:

![View App Diagram](https://docs.google.com/drawings/d/1YDy5xt_-B3sEQRl7-G20B0IGGdIACPuV4wBpS34Fr-8/pub?w=700&h=374)

Here's what's different:

* Your App is a web server
* Overview includes your App in an `<iframe>` element. The user activates your app by creating a new "view" of some type that is supported by your app (just like the user creates a new Topic Tree now.)
* Overview passes your App `server`, `documentSetId`, `vizId` and `apiToken`, by opening the URL `https://your.app/show?server=https%3a%2f%2fwww.overviewproject.org&apiToken=api-token&documentSetId=123&vizId=456`
* Your App still reads and writes using the Overview API
* Your App's iframe and the main page communicate using [Window.postMessage](https://developer.mozilla.org/en-US/docs/Web/API/Window.postMessage)
* Your App can alter the "selection", which is the set of parameters that decides what's in the document list. The Overview API server may query your App to translate the "selection" to a list of document IDs.

### Whoa, isn't a whole web server a lot of work?

We're talking a _minimal_ web server:

* You don't need to store anything. Overview can handle storage for you.
* You only need to handle two routes: `/metadata` and `/show`.
* You don't need server-side logic. `/metadata` and `/show` can be flat files.
* You don't need any background processes.

Start by hosting flat files somewhere. You can code everything in JavaScript. Then if you want to add advanced features such as selections, add server-side logic.

On the other hand, you may prefer to code background processes and lots of routes. If so, go for it!

## Calling the API

To access the API, your program needs an **API Token**. That token allows a script to behave like the user who created it, granting permissions on one document set. Keep it secret: anybody who can figure out the token has full read/write access to that document set.

While we work out the kinks, Overview's API is **experimental**; we've hidden the page that lets you generate an API token for a document set. To find it:

1. Browse to a document set.
2. Add "/api-tokens" to the URL. The URL should look like `http://www.overviewproject.org/documentsets/123/api-tokens".
3. Type in your app name and generate a token.

Now you can test your token. On a command-line:

`curl -u 'MYTOKEN:x-auth-token' http://www.overviewproject.org/api/v1/document-sets/123/tags`

This API endpoint will list all the tags on the document set.

### Rules of API requests

* Requests and responses are always in [JSON](http://json.org).
* All requests must be authorized. That means they must have an `Authorization` header of `Basic #{base64encode("MYTOKEN:x-auth-token")}`.
* `GET` and `HEAD` requests won't modify the document set. `POST`, `PUT`, `PATCH` and `DELETE` requests will.

## Next steps

* Steps to [Develop your first app](https://github.com/overview/overview-server/wiki/Developing-your-first-App)
* How to [develop a view app](https://github.com/overview/overview-server/wiki/Writing-a-View-App) which can display a visualization or other interactive UI within Overview 
* [Full API docs](http://docs.overviewproject.apiary.io/)