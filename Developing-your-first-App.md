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

Now invoke it:

1. Browse to http://localhost:9000/documentsets and open your desired document set.
2. Click "New Viz..."
3. Enter "Sample Code" as the name and `http://localhost:9001` as the URL. (The `sample-code-generator` app is running on `localhost:9001`)
4. Click through the no-SSL warning and click "Create Visualization"

Now you'll be looking at the "Sample Code" visualization. Scroll down and click on "Python" to load up some Python sample code.