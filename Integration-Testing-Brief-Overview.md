# Summary of brief overview
* Test Framework: [Mocha](http://visionmedia.github.io/mocha)
* Asserters: [Chai](http://chaijs.com/api/bdd/) and [Chai as Promised](https://github.com/domenic/chai-as-promised/)
* Browser/Selenium Client: [wd.js](https://github.com/admc/wd) (see also: [Selenium](http://docs.seleniumhq.org/projects/webdriver/))
* Creating Promises: [Q](https://github.com/kriskowal/q)
* Helper functions: [test/integration/lib](https://github.com/overview/overview-server/tree/master/test/integration/lib) and [test/integration/support](https://github.com/overview/overview-server/tree/master/test/integration/support)
* Integration Tests: [test/integration/test](https://github.com/overview/overview-server/tree/master/test/integration/test)

# Mocha

[Mocha](http://visionmedia.github.io/mocha) is our integration test framework, which makes our tests look something like:

    describe 'TestSuite name', ->
      before -> 
        # Setup code that runs once before all tests

      after -> 
        # Tear down code that runs once after all tests

      beforeEach -> 
         # Setup code that runs before each test
         # Since most of our setup loads web pages, which takes a long time, 
         # we tend to put our setup code in before

      afterEach ->
         # Teardown code. If you don't use beforeEach, you probably don't need to worry about this

      it 'should test a specific feature', ->
         # actual test code


It's also possible to nest tests, to take advantage of common setup

    describe 'TestSuite name', ->
      before ->  # setup
      after ->   # teardown

      it 'should test a specific feature', ->
        # test code

      describe 'the nested context', ->
        before -> # only applies to this level
        after -> # only applies to this level

        it 'should also test this feature', ->
          # test code that inherits the enclosing context defined by 
          # the top-level before and after


The `before` and `after` functions should ensure that the tests are (roughly) in the same state when they leave the tests as when they started. Practically, we try to ensure that the database is unchanged (newly created document sets are deleted, for example), but don't worry about the browser being at the same page.
See the [Mocha documentation](http://visionmedia.github.io/mocha/#pending-tests) for details on how to do cool things like skip tests, or only run one test.

# Promises 
What we need next for writing tests is a browser that will perform the actions necessary to test our features, and asserters that let us know if the tests pass or fail. To deal with the inherently asynchronous nature of a web application, we build our tests by chaining together [Promises](http://promisesaplus.com/). Using and understanding promises can be tricky, but learning about them here will just distract from learning how to write integration tests. I will assume that the following points are sufficient:

* A promise represents a result pending the completion of some computation, like the loading of a web page.
* When the promise completes, the next promise in the chain is started. We can thus write sequences representing clicking on a link, waiting for the page to load, and looking for a particular element.

We use the Chai assertion library in our test (http://chaijs.com/api/bdd/), which provides the standard assertions you'd expect. Chai As Promised (https://github.com/domenic/chai-as-promised/), lets us use assertions with promises, mostly by providing the `eventually` assertion.

Browser functionality comes from the wd.js WebDriver/Selenium2 client (https://github.com/admc/wd).
  
Before reading all the wd.js documentation, take a look at some of the helper functions we provide to simplify writing tests

# Helpers

## browser

The main help class is `browser` (`lib/browser.coffee`). A browser provides an interface to promise-generating methods that are standard to wd.js (and Selenium).

    require('../lib/browser')


    # Other test setup here
    before -> @myBrowser = browser.create()  # We start a Firefox browser
    after -> @myBrowser.quit() # Kill the browser after tests

    it 'should do browser stuff', ->
      @myBrowser
        .get(SomeUrl)
        .waitForElementByCss('.some-button') # Use wait for non-instantaneous effects
        .click()
        .waitForElementByCss('.something-appearing-after-click').should.eventually.exist # Chai asserters

Rather than using `waitForElementByCss` and its relatives, try our helper functions `elementBy` and `waitForElementBy`.

    @myBrowser
      .get(SomeUrl)
      .waitForElementBy(tag: 'a', contains: 'click me', visible: true)
      .click()

Both methods take the same arguments, and `waitForElement` can be given an additional timeout parameter.
There arguments you can use are: name, value, class, className, contains, tag, visible (true by default). To specify a timeout use the form:

     @myBrowser.waitForElementBy({class: 'button', name: 'History Reset'}, 10000) # specify timeout in ms

Look in the source for other functions that may be useful (like, `listenForJqueryAjaxComplete`/`waitForJqueryAjaxComplete`).


## asUser

Since most tests involve starting browsers and logging in as a user, `asUser` (support/asUser.coffee) defines before and afters that take care of the common setup and tearDown. asUser provides 

* `@userBrowser` - A browser logged in as a random user that is created (and deleted) for the test
* `@adminBrowser` - A browser logged in as the default admin user.

By using asUser, you don't have to worry about creating or quitting the browser.

    asUser = require('../support/asUser')
  
    describe 'Test a feature', ->
    
      asUser.usingTemporaryUser()

      # no before/after needed to setup/teardown browser or temporary user

      it 'should do something while logged in', ->
        @userBrowser
          .get(someUrl)
          # rest of test


## MYO helper functions

We like our tests to be readable, which sometimes requires the definition of nicely named helper functions. In order for the helper functions to work in the promise chains, they need to be added with `testMethods.usingPromiseChainMethods` (support/testMethods)
  

    testMethods = require('../support/testMethods')

    describe 'Test a feature', ->
      testMethods.usingPromiseChainMethods
        doSomeComplexAction: ->
          @    # refers to the browser that calls the method
            .get(SomeUrl)
            # do the steps needed for the complex action

      it 'should test a feature', ->
        @userBrowser
          .doSomeComplexAction()
          # rest of the test



# Promise tricks

If your test needs actions to be executed in two browsers, you need to combine the promises:

Sequentially:

    @userBrowser
        .doSomething()
        .then(=> @adminBrowser.doSomethingAsAdmin())
      
Note that the return value of the `then` is an `@adminBrowser` promise, so any subsequent actions added in the chain will be run as `@adminBrowser`, not `@userBrowser`. To avoid confusion, it is best to not switch browsers except at the end of a promise chain.

In parallel: The [Q library](https://github.com/kriskowal/q) has many ways to create promises, including `Q.all`

    Q = require('q')

    Q.all([
      @userBrowser.doSomething()
      @adminBrowser.doSomethingAsAdmin()
    ])


# More details

To get more details on how to setup and write integration tests, as well as a more comprehensive explanation of the concepts described here, read [[Integration Test Details|Integration Testing]].