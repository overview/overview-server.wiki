Using Overview's App API you can drive Overview's document handling engine from your own code, create new visualizations that replace Overview's default Topic Tree, or write interactive document handling or data extraction apps.

![Overview visualization plugin - your visualization goes here!](http://i.imgur.com/uK3t88W.png)

## Architecture
An Overview app is a web application that communicates with Overview bidirectionally through HTTP.

Your app gets access to the text of all documents and can read and write document tags and metadata. It can optionally render an HTML/JS page to be displayed inside the visualization iframe within the Overview UI, called a "View."

In general, Overview handles all the boring parts: importing the documents, displaying them, search, persistence for private data, etc. All you have to write is the text processing and interactive visualization.

Your app can read the text of all documents in the document set, as well as document tags and metadata (extra fields imported along with the documents, such as extra columns in the [CSV that Overview reads](http://overview.ap.org/blog/2014/05/importing-documents-from-a-csv-file/)). Your plugin can also write metadata, which allows the creation of machine-assisted tagging or information extraction applications.

Apps can set a selection (a set of documents), and must respond to selection changed events. In this way, plugins written by different authors can be used in the same system. For example, a user could select all documents within a certain geographic region using a map visualization, then see where these documents fall in time by viewing that same selection in a timeline visualization. 

App calls to Overview:
- get document text and other attributes
- search document set, returning list of matching documents
- write/read persistent objects (use this to store state or preprocessed data)
- read/write document metadata (shared by all apps, visible to user.)
- set selection (a selection is a list of documents)

Overview calls to App
- display visualization (render HTML/JS for iframe)
- selection changed (plugin should change highlighted or displayed objects)


# Calling the API

To access the API, your program needs an **API Token**. That token allows a script to behave like the user who created it, granting permissions on one document set. Keep it secret: anybody who can figure out the token has full read/write access to that document set.

While we work out the kinks, Overview's API is **experimental**; we've hidden the page that lets you generate an API token for a document set. To find it:

1. Browse to a document set.
2. Add "/api-tokens" to the URL. The URL should look like `http://www.overviewproject.org/documentsets/123/api-tokens".
3. Type in your app name and generate a token.

Now you can test your token. On a command-line:

`curl -u 'MYTOKEN:x-auth-token' http://www.overviewproject.org/api/v1/document-sets/123/tags`

This API endpoint will list all the tags on the document set.

## Rules of API requests

* Requests and responses are always in [JSON](http://json.org).
* All requests must be authorized. That means they must have an `Authorization` header of `Basic #{base64encode("MYTOKEN:x-auth-token")}`.
* `GET` and `HEAD` requests won't modify the document set. `POST`, `PUT`, `PATCH` and `DELETE` requests will.

## Next steps

* Steps to [Develop your first app](https://github.com/overview/overview-server/wiki/Developing-your-first-App)
* How to [develop a view app](https://github.com/overview/overview-server/wiki/Writing-a-View-App) which can display a visualization or other interactive UI within Overview 
* [Full API docs](http://docs.overviewproject.apiary.io/)