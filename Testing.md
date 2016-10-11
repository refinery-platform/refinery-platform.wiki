* Without properly testing your code, you will never know if the code works as it should, now or in the future when the codebase changes. Countless hours can be lost fixing problems caused by changes to the codebase.
* Testing helps you structure good code, find bugs, and write documentation.
* Focus on unit tests. Write A LOT of these. These tests are much easier to write and debug vs. integration tests, and the more you have, the less integration tests you will need.

[Testing in Django (Part 1) - Best Practices and Examples](https://realpython.com/blog/python/testing-in-django-part-1-best-practices-and-examples/)

### Acceptance testing tools
We are using [pytest-selenium](https://github.com/pytest-dev/pytest-selenium) to run [Selenium](http://docs.seleniumhq.org/). Travis provides an easy-to-use integration with [Saucelabs](https://saucelabs.com/): It links to a movie if your test fails, which can be tremendously useful. For local development you are better off running these tests against a local Firefox, and dropping into the Python debugger as needed.

* We could use a different Python test framework, but the integration with pytest-selenium is particularly smooth.
* There is no point in trying other headless browser options, like PhantomJS: PhantomJS, in particular, is based on browser code that is far out of date, and doesn't support all the functionality we need.
* Selenium can, theoretically, be used to target other browsers besides FF, but Chrome, for instance, requires another piece of software to make the communication possible. Not worth the trouble for now.
* The Selenium API is available for multiple languages, but it's essentially the same everywhere: Don't be scared if the SO link is for Selenium in Java: You'll be able to translate what you learn.

Older links:
* ([Introduction to Django Selenium Testing](https://lincolnloop.com/blog/introduction-django-selenium-testing/))
* [SeleniumBase](https://github.com/seleniumbase/SeleniumBase) - an open-source Python framework for jump-starting your browser automation and testing goals
* [Ghost Inspector](https://ghostinspector.com/) - automated UI testing made easy (100 tests per month free; more tests per month if you sign up for https://www.runscope.com/ghostinspector ?)
* [UI Testing with Ghost Inspector](http://www.slideshare.net/harvardwww/ui-testing-with-ghost-inspector)
