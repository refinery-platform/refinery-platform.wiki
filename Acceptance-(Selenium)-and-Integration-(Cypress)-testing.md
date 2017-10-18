### Acceptance Tests: Selenium

Acceptance tests specific to Refinery UI code are to be written [here](https://github.com/refinery-platform/refinery-platform/blob/develop/refinery/selenium_testing/selenium_tests.py) and should extend the `RefinerySeleniumTestBase` class defined there.

If selenium-based tests are to be written for any other reason than testing Refinery UI code they should exist in a file within their respective Django app called: `selenium_tests.py`

> Note: As of merging: [#2217](https://github.com/refinery-platform/refinery-platform/pull/2217) only `tool_manager/selenium_tests.py` & `selenium_testing/selenium_tests.py` are run through our Continuous Integration. You will need to edit `.travis.yml` to have your tests be run. PR [#2217](https://github.com/refinery-platform/refinery-platform/pull/2217) has good examples of how to do so.

We are using [pytest-selenium](https://github.com/pytest-dev/pytest-selenium) to run [Selenium](http://docs.seleniumhq.org/). 

* We could use a different Python test framework, but the integration with pytest-selenium is particularly smooth.
* There is no point in trying other headless browser options, like PhantomJS: PhantomJS, in particular, is based on browser code that is far out of date, and doesn't support all the functionality we need.
* The Selenium API is available for multiple languages, but it's essentially the same everywhere: Don't be scared if the SO link is for Selenium in Java: You'll be able to translate what you learn.

Older links:
* ([Introduction to Django Selenium Testing](https://lincolnloop.com/blog/introduction-django-selenium-testing/))
* [SeleniumBase](https://github.com/seleniumbase/SeleniumBase) - an open-source Python framework for jump-starting your browser automation and testing goals
* [Ghost Inspector](https://ghostinspector.com/) - automated UI testing made easy (100 tests per month free; more tests per month if you sign up for https://www.runscope.com/ghostinspector ?)
* [UI Testing with Ghost Inspector](http://www.slideshare.net/harvardwww/ui-testing-with-ghost-inspector)

### Integration Tests: Cypress

[Cypress](https://docs.cypress.io) is a newer alternative to Selenium. It is integrated with a desktop client which makes tests easier to write and to debug. The downside is that these tests run outside python, so it is impossible to mock individual method calls: Instead you either hit a live server, or you mock the entire API request and response. To install the client and run tests locally:
```
$ cd refinery/ui
$ npm install cypress --save-dev
$ ./node_modules/.bin/cypress open --config baseUrl=http://192.168.50.50:8000
```
Note that this is done on the host and *outside* vagrant. Tests can also be run from the command-line, as we do on Travis, but in development the desktop client is very useful.

Our tests are at [refinery/ui/cypress/integration](https://github.com/refinery-platform/refinery-platform/tree/master/refinery/ui/cypress/integration) and results of past runs can be viewed on the [Cypress Dashboard](https://dashboard.cypress.io/#/projects/odo3mu/runs).