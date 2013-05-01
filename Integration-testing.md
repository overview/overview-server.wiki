## Running Integration tests

To run all integration tests:

    play it:test

To run a specific integration test:

    play 'it:test-only CucumberSuite -- "test-name"'
    play 'it:test-only CucumberSuite -- @tagname'
    
Where _test-name_ is the name of the Feature or Scenario to run. All tests that match _test-name_ will be run.
If a test is annotated with a tag, @tagname can be used to select it. 

To run a test continuously, use the `~` operator:

    play '~ it:test-only CucumberSuite -- "test-name"'

## Running Integration tests without a browser

To run the tests without a browser popping up, install _xvfb-run_. Then run the tests:

    xvfb-run play it:test

Running with _xvfb-run_ works well on Linux. We have not tried it on OS X yet. See http://www.seleniumwebdriver.com/google-selenium-webdriver/anyone-running-firefox-in-xvfb-on-*osx*/ for a discussion about the issues.

## Writing Integration tests

### Write the feature
Features are defined in `.feature` files in the `src/it/resources/features` directory.
The format is:

      Feature: <feature name>
        <feature description>

      Scenario: <scenario name>
        <scenario steps>

      Scenario: <scenario name>
        <scenario steps>

The goal is to create a readable description of the feature, in the domain language of the user.
The _feature description_ is written according to the user story convention: "In order to _< value specification >_ As a _< user role >_ I need to _< user goal >_". The _feature description_ is not interpreted.
The _scenario steps_, set up a context ( _Given_ ), specify actions ( _When_ ), and define the expected outcome ( _Then_ ). For example:

     Scenario: Viewing the index
        Given there is a document set "my document set" owned by "user@example.org"
          And I am logged in as "user@example.org"
        When I browse to the document set index
        Then I should see the document set "my document set"

Multiple steps can be combined using the word _And_.
Try to reuse steps from other scenarios. Words in quotes are parameters that can be substituted with other values. Unfortunately we don't have an easy way to list all available steps, so look at existing _.feature_ files.

For more details on how to write Features, see the [Cucumber Documentation](https://github.com/cucumber/cucumber/wiki/A-Table-Of-Content#documentation)

### Run the Integration test

If you're lucky the test will run and pass or fail outright. If some of the steps used in the test are not defined, the tests will output a stub implementation:

    You can implement missing steps with the snippets below:

    Then("""^I should see the document set "([^"]*)"$"""){ (arg0:String) =>
      //// Express the Regexp above with the code you wish you had
      throw new PendingException()
    }

### Implement missing steps

Scenario steps are defined in `src/it/scala`. Copy the stub implementation and insert the code needed to perform the step. _Then_ steps can use _specs2_ matchers to perform a test.

Now you are ready to make the tests pass!

## Eclipse setup

To implement scenario steps using Eclipse, some further setup is needed:

1. Add `src/it/scala`, using `Build Path -> Add as Source Folder`
1. Configure the build path, and add external jars located in `$PLAY_DIR/repository/cache`:
  * `com.icegreen/greenmail/jars/greenmail_1.3.1bjar`
  * `info-cukes/cucumber-core/jars/cucumber-core-1.1.1.jar`

Unfortunately, these steps need to be repeated after `play eclipse` is run.