Yay, you're going to help us test our entire software stack to make sure all components work together? We want this to be fast, but when we have to choose between correctness and speed, we choose correctness.

Integration tests are run from an outsider's perspective. Outsiders see changes to the website -- nothing else. They cannot read any database, logfile, or other internal data. Integration tests can't, either.

Let's run them.

## Running Integration tests

Set up the test suite:

1. Install [NodeJS](http://nodejs.org/). `npm` must be in your path.
2. Run `auto/setup-integration-tests.sh` from your `overview-server` checkout. This will run an `npm install` command.

And now run the integration test suite:

    `./run` # and keep it running in the background
    `auto/test-integration.sh`
