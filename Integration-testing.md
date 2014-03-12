Yay, you're going to help us test our entire software stack to make sure all components work together? We want this to be fast, but when we have to choose between correctness and speed, we choose correctness.

Integration tests are run from an outsider's perspective. Outsiders see changes to the website -- nothing else. They cannot read any database, logfile, or other internal data. Integration tests can't, either.

Each test is one story, dealing with one feature. Each test is told from the user's perspective. It should be clear why the feature under test provides value to us -- money, fame, and so forth. If it's not clear how the feature gives us value, please comment the integration test to explain it.

Let's run them.

## Running Integration tests

Set up the test suite:

1. Install [NodeJS](http://nodejs.org/). `npm` must be in your path.
2. Run `auto/setup-integration-tests.sh` from your `overview-server` checkout. This will run an `npm install` command.

And now run the integration test suite:

    ./run # and keep it running in the background
    auto/test-integration.sh

## What a test looks like

Each test looks like this:

```coffeescript
describe 'Login', ->
  ...
  it 'should log in', ->
    @userBrowser
      .tryLogIn(@userEmail, @userEmail)
      .waitForElementByCss('.logged-in')
      .shouldBeLoggedInAs(@userEmail)
      .logOut()
```

Follow along in [test/integration/test/LoginSpec.coffee](https://github.com/overview/overview-server/blob/21cf8543e618077360f62c1ce216eaecd93d5208/test/integration/test/LoginSpec.coffee#L33). A run-down explaining how stuff works:

* The tests are written in [CoffeeScript](http://coffeescript.org/)
* The test framework is [Mocha](http://visionmedia.github.io/mocha/). Mocha is rather straightforward: it only defines `describe`, `before`, `after`, `beforeEach`, `afterEach`.
* Matchers are [Chai's BDD matchers](http://chaijs.com/api/bdd/). `.should` is automatically defined on all objects.
* Tests are _asynchronous_.

Hold on. Asynchronous? What?

## Asynchronicity

Mocha allows asynchronous tests. Here's how they normally work.

Synchronous:

```coffeescript
  it 'should test the + operator synchronously', ->
    (1 + 1).should.equal(2)
```

Asynchronous:

```coffeescript
  it 'should test the + operator asynchronously', (done) -> # "done" is a callback
    setTimeout(->
      (1 + 1).should.equal(2)
      done()
    , 10) # delay the function for 10ms
```

When a Mocha test takes a callback as a parameter, the test won't complete until you call the callback. (No other tests will run, either.) This is essential for testing code that uses the event loop.

But we go one further, for simplicity. We use [mocha-as-promised](https://github.com/domenic/mocha-as-promised) to extend Mocha and [chai-as-promised](https://github.com/domenic/chai-as-promised) to extend Chai, to give ourselves nicer syntax. With mocha-as-promised, any test that returns a _promise_ will be asynchronous.

[Q](https://github.com/kriskowal/q) is one library that returns promises. (Anything with a `.then` method can be a promise.) The Q folks have written a lovely guide on [promises in JavaScript](https://github.com/kriskowal/q/blob/v1/design/README.js).

Less talk, more code? Okay. Here's some code using mocha-as-promised, chai-as-promised and Q:

```coffeescript
  it 'should test + with a promise', -> # notice there's no "done" callback
    deferred = Q.deferred()
    promise = deferred.promise # this has the ".then" method

    setTimeout(->
      deferred.resolve(1 + 1)
    , 10) # delay 10ms

    promise.should.eventually.equal(2) # return another promise
```

Notice that:

* The return value is a promise. So mocha-as-promised will ensure the test completes.
* The returned promise includes a Chai assertion. `eventually` indicates that the assertion operates on a promise and returns a promise.

## Promise chains

Promises do two things:

1. They hold a value
2. They implicitly encode a time

You can "chain" promises together to ensure things happen in a certain order. For instance:

```coffeescript
  it 'should test + with a promise', -> # notice there's no "done" callback
    deferred = Q.deferred()

    setTimeout(->
      deferred.resolve(1)
    , 10) # delay 10ms

    deferred.promise              # first promise
      .then((value) -> value + 1) # second promise
      .then((value) -> value + 1) # third promise
      .should.eventually.equal(3) # final promise
```

Don't you like how CoffeeScript indentation helps out with the dots? It's exactly as if the whitespace weren't there.

## WebDriver

Let's add a web browser. We use [WD.js](https://github.com/admc/wd).

Here's a complete test file:

```coffeescript
browser = require('../lib/browser')

describe 'google.com', ->
  before -> # runs once for the entire file
    @browser = browser.create() # a promise

  after -> # runs once for the entire file
    @browser.quit() # another promise

  beforeEach -> # runs before each test
    @browser # a promise!
      .get("https://google.com") # a promise -- resolved on page load

  it 'should have a search field', ->
    @browser # a promise!
      .elementByCss('[name=q]').should.eventually.exist # a promise

  it 'should search without needing to click a button', ->
    @browser # a promise!
      .elementByCss('[name=q]').type('integration testing')
      .waitForElementByXPath("//a[contains(em, 'Integration testing')]")
      .should.eventually.be.fulfilled
```

There are _lots_ of subtleties:

* `before()`, `after()` and `beforeEach()` all operate on promises.
* There are lots of new methods on the `@browser` promise: `elementByCss()`, `waitForElementByXPath()`, `get()`, and so forth. Here's the [wd.js API](https://github.com/admc/wd/blob/master/doc/api.md).
* The `it` (test) code operates on the `@browser` promise. That should raise warning bells: don't we need the promise returned from `.get()` in `beforeEach()`? No. We don't need it, because the _value_ of all the promises in the promise chain is identical: each value is a handle on the web browser. We only care about the _timing_; and we know that the promise in `beforeEach()` is resolved before the `it` code begins, so the timing is fine. We could have stored a separate `@browser1` promise in `beforeEach()`, but that would be excessive, since we know that `@browser` and `@browser1` would hold the exact same value when we reach the `it` code.
* `@browser.quit()` is important: it lets future tests re-use the browser.
* We use [PhantomJS](http://phantomjs.org/) as our default browser.

## Custom methods

Back to our original example:

```coffeescript
    ...
    @userBrowser
      .tryLogIn(@userEmail, @userEmail)
      .waitForElementByCss('.logged-in')
      .shouldBeLoggedInAs(@userEmail)
    ...
```

Where did `.tryLogIn()` and `.shouldBeLoggedInAs()` come from?

We defined them higher up in the file:

```coffeescript
testMethods = require('../support/testMethods')

describe 'Login', ->
  testMethods.usingPromiseChainMethods
    tryLogIn: (email, password) ->
      @waitForElementByCss('.session-form')
        .elementByCss('.session-form [name=email]').type(email)
        .elementByCss('.session-form [name=password]').type(password)
        .elementByCss('.session-form [type=submit]').click()

    shouldBeLoggedOut: () ->
      @elementByCss('.session-form')
        .should.eventually.exist

  ... # rest of the test file
```

`testMethods.usingPromiseChainMethods` adds some methods to the WD.js promise chain. They are added in a `before` call and removed in an `after` call, so you cannot use them in subsequent `after` blocks.

If your method is going to be useful in the entire unit test suite, consider adding it to `lib/browser.coffee`.

## The test contract in Overview

Our tests must uphold these requirements. This is an appropriate balance between ease of use and speed.

* Start browsers in `before` blocks and quit them in `after` blocks (that is, reuse the same browser for all tests in a file).
* In general, create objects in `before` blocks and delete them in `after` blocks. For instance, if you're testing a DocumentSet, create it once and delete it once. If you're logging in as a user, create the user once and delete it once.
* You can nest `describe` blocks. That works very well with `before` and `after`.
* Each block must leave things as it found them. For instance, if you're testing login and each test is meant to start logged out, then make sure each test _ends_ logged out.

## asUser

Most test pages will start with a user. Use [support/asUser.coffee](https://github.com/overview/overview-server/blob/master/test/integration/support/asUser.coffee) to ensure that happens.