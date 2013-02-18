In reverse chronological order:

# 2013-02-18
### Features
* Faster clustering
* Maximum size of document sets increased to 20,000 documents
* Improved UI for importing new document sets.
* Share and clone document sets
* Tweets are displayed nicely

### Bugs Fixed

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)


# 2013-02-11
### Features
* Page up/down keys scrolls document view for document sets created by csv import.
* Arrow keys (up, down, left, right) can be used to navigate the tree.
* We no longer falsely claim to support UTF-16 files for csv import.

### Bugs Fixed
* [At high zoom levels it is not possible to pan using the scroll bar](https://github.com/overview/overview-server/issues/266)
* [Tweets (with https URLs) do not show up in document viewier](https://github.com/overview/overview-server/issues/300)

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)

# 2013-02-04
### Features
### Bugs Fixed

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)


## 2013-01-28
### Features
* The URLs and Error code of documents that could not be retrieved during a DocumentCloud import can now be viewed.

### Bugs Fixed

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)

## 2013-01-21
### Features
* New hybrid clustering algorithm!
* Documents that could not be retrieved from document cloud are no longer included in the clustering.
* The list of users is sorted more conveniently for admins.

### Bugs Fixed

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)

## 2013-01-14
### Features
* Document titles are displayed for document sets imported after this release
* Larger document sets can now be successfully loaded in the Tree view, since the _(other)_ nodes are not expanded.

### Bugs Fixed

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)

## 2013-01-07
### Features
* CSV imports in progress can now be deleted
* Importing private documents should be more reliable.

### Bugs Fixed
* [DocumentCloudSource retrieval continues after user deletes job](https://github.com/overview/overview-server/issues/198)
* [DocumentCloud import of private documents is either unreliable or slow](https://github.com/overview/overview-server/issues/203)

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)

## 2012-12-17
### Features
* Unclustered documents are now collected into a separate node, to improve the appearance and navigability of the tree.

### Bugs Fixed
* [Keyboard shortcut interfere with text entry](https://github.com/overview/overview-server/issues/245)
* [Document list scrolling jumps to top of the list](https://github.com/overview/overview-server/issues/242)
* [Tags don't show up in IE9 after reload](https://github.com/overview/overview-server/issues/204)

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [DocumentCloud import of private documents is either unreliable or slow](https://github.com/overview/overview-server/issues/203)
* [DocumentCloudSource retrieval continues after user deletes job](https://github.com/overview/overview-server/issues/198)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)

## 2012-12-10
### Features
* A vm is now available for users needing to run a local overview server
* Imported CSV files with a column labelled _url_ will now display the documents in an iframe containing the url ( _if_ it is https).
* Nodes with a large number of documents expand somewhat faster
* Upload now works using Safari and IE9

### Bugs Fixed
* [Uploading file with Silverlight/IE9 restarts when complete](https://github.com/overview/overview-server/issues/234)
* [No CSV preview on Safari, upload not possible](https://github.com/overview/overview-server/issues/232)

### Known Issues
* [Keyboard shortcut interfere with text entry](https://github.com/overview/overview-server/issues/245)
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Tags don't show up in IE9 after reload](https://github.com/overview/overview-server/issues/204)
* [DocumentCloud import of private documents is either unreliable or slow](https://github.com/overview/overview-server/issues/203)
* [DocumentCloudSource retrieval continues after user deletes job](https://github.com/overview/overview-server/issues/198)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)

## 2012-12-03
### Features
* Keyboard commands for selecting documents (Ctrl-A) and traversing the document list (arrow keys, i,j).
* CSV import adds empty documents for rows with no text value
* Enhancements to clustering

### Bugs Fixed
* [Windows-1252 not supported by Silverlight](https://github.com/overview/overview-server/issues/228)


### Known Issues
* [Uploading file with Silverlight/IE9 restarts when complete](https://github.com/overview/overview-server/issues/234)
* [No CSV preview on Safari, upload not possible](https://github.com/overview/overview-server/issues/232)
(For now, use Chrome or Firefox for file upload)
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Tags don't show up in IE9 after reload](https://github.com/overview/overview-server/issues/204)
* [DocumentCloud import of private documents is either unreliable or slow](https://github.com/overview/overview-server/issues/203)
* [DocumentCloudSource retrieval continues after user deletes job](https://github.com/overview/overview-server/issues/198)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)

## 2012-11-19
### Features
* Turned off Edge Sampling during clustering to decrease memory use. Clustering is slower, but large queries won't fail.

### Bugs Fixed
_(None)_

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Tags don't show up in IE9 after reload](https://github.com/overview/overview-server/issues/204)
* [DocumentCloud import of private documents is either unreliable or slow](https://github.com/overview/overview-server/issues/203)
* [DocumentCloudSource retrieval continues after user deletes job](https://github.com/overview/overview-server/issues/198)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)


## 2012-11-12
### Features
_No new features_

### Bugs Fixed
_(None)_

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Tags don't show up in IE9 after reload](https://github.com/overview/overview-server/issues/204)
* [DocumentCloud import of private documents is either unreliable or slow](https://github.com/overview/overview-server/issues/203)
* [DocumentCloudSource retrieval continues after user deletes job](https://github.com/overview/overview-server/issues/198)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)

## 2012-11-05
### Features
* Tutorial video added to help page

### Bugs Fixed
_(None)_

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Tags don't show up in IE9 after reload](https://github.com/overview/overview-server/issues/204)
* [DocumentCloud import of private documents is either unreliable or slow](https://github.com/overview/overview-server/issues/203)
* [DocumentCloudSource retrieval continues after user deletes job](https://github.com/overview/overview-server/issues/198)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)


## 2012-10-29
### Features
* Faster clustering using edge sampling
* Faster load times for web pages

### Bugs fixed
* [[client] Tags can be renamed to currently existing tag names](https://github.com/overview/overview-server/issues/164)
* [[server] a tag can be renamed to have the same name as another](https://github.com/overview/overview-server/issues/167)
* [Track users last login](https://github.com/overview/overview-server/issues/102 )
* [Polyfill (JavaScript) parse error](https://github.com/overview/overview-server/issues/147)
* [Exceptions aren't logged or emailed to us](https://github.com/overview/overview-server/issues/180)

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Tags don't show up in IE9 after reload](https://github.com/overview/overview-server/issues/204)
* [DocumentCloud import of private documents is either unreliable or slow](https://github.com/overview/overview-server/issues/203)
* [DocumentCloudSource retrieval continues after user deletes job](https://github.com/overview/overview-server/issues/198)
* [Large node does not expand until you click elsewhere](https://github.com/overview/overview-server/issues/218)


## 2012-10-22
### Features
* Improved efficiency of worker process memory usage
* Increased limit of number of documents that can be processed in one document set to 10,000
* Users who have forgotten their passwords can now reset their password from the main login page
* The interface is now compatible with IE9 (as long as compatibility mode is _NOT_ set).
* Server errors and exceptions are emailed to the dev team so they can respond promptly

### Bugs fixed
* [Edit label does not clear node description using IE9](https://github.com/overview/overview-server/issues/193)
* [Concurrent tag rename leads to inconsistency in tagged nodes](https://github.com/overview/overview-server/issues/192)
* [Ctrl-click opens new tab instead of multi-selecting on IE9](https://github.com/overview/overview-server/issues/191)
* [Error page briefly displayed when viewing documents using IE9](https://github.com/overview/overview-server/issues/190)
* [can't enter documentcloud credentials in IE9](https://github.com/overview/overview-server/issues/188)
[Import progress bar does not update in IE9](https://github.com/overview/overview-server/issues/187)

### Known Issues
* [Can't login to documentcloud to view private documents using IE9](https://github.com/overview/overview-server/issues/189)
* [Tags don't show up in IE9 after reload](https://github.com/overview/overview-server/issues/204)
* [DocumentCloud import of private documents is either unreliable or slow](https://github.com/overview/overview-server/issues/203)