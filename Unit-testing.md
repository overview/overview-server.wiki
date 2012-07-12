
Unit tests that require accessing the database, need to:
* Create and start a Play FakeApplication
* Call `Ebean.beginTransaction()` before the test
* Call `Ebean.endTransaction()` after the test

There are helper classes to take care of these details:

* In the `overview-common` project:
  * Test classes should subclass DatabaseTest, which provides appropriate @Before and @After methods
  * You can add additional setup and tear down by providing your own @Before and @After methods in the subclass. JUnit will call the superclass method automatically in the correct order.
* In the `overview-server` project:
  * `import helpers.DbContext`
  * Set each test case to be `in new DbContext`
  * To add additional setup and teardown, make a new trait extending `DbContext`, overriding `before` and/or `after`.


For example:


    trait AdditionalContext extends DbContext {
      override def before = {
        super.before
        // additional code here
      }
      override def after = {
        // additional code here
        super.after
      }
    }

There is no support in the overview-worker project yet for testing with the database.
           
 
