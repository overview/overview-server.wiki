This guide is for somebody who:

1. Has already [[developed a standalone app|Developing your first App]];
2. Wants a new App that displays something within Overview proper; and
3. Knows how to set up a web server (in any language).

# A change of perspective

A View App is deceptively simple. All you need to do is think about it.

Think about the [sample code generator](https://github.com/overview/overview-apps/tree/master/sample-code-generator). You've already seen it. It's a View App.

Look at [its source code](https://github.com/overview/overview-apps/blob/master/sample-code-generator/index.js).

Here come some mind benders. Absorb them:

* A View App is a web server.
* The person who calls the web server is the _user_. (It's an `iframe` in the Overview web page.)
* The user requests `/metadata` with no arguments to verify that an App URL is valid.
* When the user turns on your app, he or she will request `/show` with `server`, `documentSetId`, `vizId` and `apiToken` in the query string. The response will go into the iframe.
* That is all.

A View App needn't use the Overview API. It needn't use cookies. It needn't worry about authentication. Heck, you can upload a couple of flat files to S3 and call that a View App.

In sum: a View App is an App that is invoked in an iframe.

# Using a web framework

Let's pretend [Django](https://www.djangoproject.com/) is your favorite web framework. (I, the author, chose Django because I have never used it and I want to prove you can use any framework.)

First, we start a web server according to the [Django tutorial](https://docs.djangoproject.com/en/1.7/intro/tutorial01/). We don't need a database, which makes things easier:

```sh
django-admin.py startproject my_view_app
cd my_view_app/my_view_app
edit settings.py
  # (optional) Delete all INSTALLED_APPS except for django.contrib.staticfiles and my_view_app
  # (optional) Delete all MIDDLEWARE_CLASSES
  # (optional) Delete all DATABASES
edit urls.py
  # Add these patterns:
  # url(r'^metadata$', 'my_view_app.views.metadata', name='metadata'),
  # url(r'^show$', 'my_view_app.views.show', name='show'),
cd ..
python3 manage.py runserver
```

Now write `my_view_app/my_view_app/views.py`:

```python3
from django.http import HttpResponse
from django.shortcuts import render

def metadata(request):
    response = HttpResponse('ok')
    response['Access-Control-Allow-Origin'] = '*'
    return response

def show(request):
    return render(request, 'show.html', { 'request': request })
```

Then create `my_view_app/my_view_app/templates` and write `my_view_app/my_view_app/templates/show.html`:

```html
<!doctype html>
<html>
  <head>
    <title>My View App</title>
  </head>
  <body>
    <p>This is my view app.</p>
    <p>My parent is <strong>{{ request.GET.server }}</strong>.</p>
  </body>
</html>
```

You're done! [http://localhost:8000](http://localhost:8000) is a View App, and it's up and running.