Coming Soon! We are actively developing the plugin-API and hope to have a preliminary version available in July 2014.

If you want to know when the plugin API is ready for developers to test, follow [overviewproject](https://twitter.com/overviewproject) on Twitter, register for our mailing list when you sign up on [overviewproject.org](http://overviewproject.org) or just email info@overviewproject.org and tell us you're interested.

The Visualization API is designed to allow you to replace Overview's default Topic Tree with any type of interactive visualization you wish.

![Overview visualization plugin - your visualization goes here!](http://i.imgur.com/uK3t88W.png)

## Architecture
The basic idea is that your plugin gets access to the text of all documents, and must render an HTML/JS page to be displayed inside the visualization iframe within the Overview UI.

In general, Overview handles all the boring parts: importing the documents, displaying them, search, persistence for private plugin data, etc. All you have to write is the text processing and interactive visualization.

Your plugin can read the text of all documents in the document set, as well as document tags and metadata (extra fields imported along with the documents, such as extra columns in the [CSV that Overview reads](http://overview.ap.org/blog/2014/05/importing-documents-from-a-csv-file/)). Your plugin can also write metadata, which allows the creation of machine-assisted tagging or information extraction applications.

Plugins can set a selection (a set of documents), and must respond to selection changed events. In this way, plugins written by different authors can be used in the same system. For example, a user could select all documents within a certain geographic region using a map visualization, then see where these documents fall in time by viewing that same selection in a timeline visualization. 

Plugin calls to Overview:
- get document text
- write/read persistent objects
- read/write document metadata

Overview calls to Plugin
- display visualization (render HTML/JS for iframe)
- selection changed


Plugins will run within the Worker process Java Virtual Machine. They can be written in any language that will run on the JVM, which includes Python (via [Jython](http://www.jython.org/)) and Ruby (via [JRuby](http://jruby.org/))