Start with nothing. By the end of this tutorial, you'll have a real app.

# You

This guide uses the command-line, Git and Python; you'll need a vague understanding of all three.

# Prerequisites

We're coding a Python app, so please install [Python 3](https://www.python.org/). (You can write an app with Python 2, but this tutorial uses Python 3.)

You need to install [NodeJS](http://nodejs.org/) to finish this tutorial. (You can finish an app without it but not this tutorial.)

# Set up Overview locally

Follow the instructions in [[Setting up a development Environment]]. By the end of it, you should be able to browse to http://localhost:9000

Then upload a document set to Overview. The simplest way is to upload a bunch of PDFs.

# Get your authentication variables

Your app needs three variables to access your document set: the document set ID, a viz ID and an API token.

The easiest way to get all three is through one of the simplest apps there is: the Sample Code app.

Let's start the app:

```sh
cd ~/src
git clone https://github.com/overview/overview-apps.git
cd overview-apps/sample-code-generator
npm install
npm start
```

Invoke it:

1. Browse to [http://localhost:9000/documentsets](http://localhost:9000/documentsets) and open your desired document set.
2. Click "New Viz..."
3. Enter "Sample Code" as the name and `http://localhost:9001` as the URL. (The `sample-code-generator` app is running on `localhost:9001`)
4. Click through the no-SSL warning and click "Create Visualization"

Now you'll be looking at the "Sample Code" visualization. Scroll down and click on "Python" to load up some Python sample code.

Copy the source code to a new file, `app.py`. That's it -- your first plugin!

```python3
#!/usr/bin/env python3
import base64
import json
import io
import urllib.request
# Alternatively, use the requests module

document_set_id = "8"
viz_id = "34359738368"
api_token = "o1q5v0bzem9mm6ju3xh9a7rb"
server = "http://localhost:9000"

docs_path = '%s/api/v1/document-sets/%s/documents' % (server, document_set_id)

auth_base64 = base64.b64encode(
  ('%s:%s' % (api_token, 'x-auth-token')).encode('ascii')
).decode('ascii')
headers = {
  'Content-Type': 'application/json',
  'Authorization': 'Basic %s' % auth_base64
}

req = urllib.request.Request(docs_path, headers=headers)
res = urllib.request.urlopen(req) # synchronous
buf = io.TextIOWrapper(res, res.headers.get_content_charset())
data = json.load(buf)

print("Number of documents: %d" % len(data))
print(data)
```

# Understand

The sample program needs four variables:

* `server`, the protocol, hostname and port of the Overview API server.
* `document_set_id`, which points to the document set.
* `viz_id`, which points to your App's private data. (You start with none, and you may keep it that way.)
* `api_token`, your App's password.

Given all those variables, it does this:

1. Builds the URL to an API call, [/document-sets/{id}/documents](http://docs.overviewproject.apiary.io/reference/documents/documents-collection/list-all-documents)
2. Builds an HTTP Request from the URL, using [HTTP Basic authentication](http://en.wikipedia.org/wiki/Basic_access_authentication#Client_side). (The username is your API token; the password is `x-auth-token`.)
3. Queries Overview using the Request, using [urllib.request.urlopen](https://docs.python.org/3/library/urllib.request.html#urllib.request.urlopen). (We pass a Request to `urlopen()` rather than a string, because we need to add the `Authorization` header.)
4. [Decodes](https://docs.python.org/3/library/io.html#io.TextIOWrapper) the bytes of the response into a Unicode string. The string is a JSON representation of information about your documents.
5. [Parses](https://docs.python.org/3/library/json.html#json.load) the JSON string.
6. Prints the result.