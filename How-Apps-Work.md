An Overview App is a program that uses Overview.

You can make one. You know you want to.

## You

You need to know how to program to understand these documents. You can use any programming language.

## Standalone Apps

Here's a diagram of the simplest app:

![Standalone App Diagram](https://docs.google.com/drawings/d/1JsKocMsVSl3yybwcG1phKkUCM3tNDwKo0Dkg42nc2lk/pub?w=459&amp;h=300)

Here's what it means:

* Overview is a web service that stores documents.
* Your App is a program that you write (possibly from scratch). Use whatever programming language you like.
* Your App can reads and writes information on Overview using [API methods](http://docs.overviewproject.apiary.io/).
* Overview does not control or restrict your App. You may store as much data as you wish in Overview's databases; you may use as many or as few API calls as you wish.

### What an app looks like

Here's an example simple Node app, written in JavaScript. It searches for documents containing the word `"word"` and then tags them.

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