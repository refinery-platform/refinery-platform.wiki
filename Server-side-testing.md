## Running unit tests
For quick and nearly immediate feedback during development we have deemed the best practice for running tests to be: consistently running the tests specific to the Django app you are currently working in.

This can be done by:
```bash
coverage run manage.py test <app_name>
```
This way, even if changes from the current app you are working break tests within another app, the test failures will still be caught by Continuous Integration since all of our test are run upon every push.

Other options to run unit tests are:
```bash
workon refinery-platform

# Run all Unit tests
coverage run manage.py test 

# Run an entire test case's Unit tests
coverage run manage.py test file_store/tests.py:FileStoreModuleTest

# Run a single Unit test
coverage run manage.py test file_store/tests.py:FileStoreModuleTest.test_file_path_parens
```

## Running Selenium tests
``` bash
coverage run manage.py test --pattern="selenium_tests.py" 
```

## Running all tests (Selenium & Unit)
``` bash
coverage run manage.py test --pattern="*tests.py" 
```

## Testing infrastructure code
Test in Vagrant and on AWS by deploying from scratch and to an already existing installation:
* apply changes to an existing Vagrant installation: `vagrant provision`
* deploy from scratch: `git clone` to a new directory (e.g., `/tmp`) then `vagrant up`
* spin up a new dev stack on AWS using the latest production EBS and RDS snapshots
* spin up a new dev stack on AWS without using existing snapshots

## Resources
* [Tools for Testing in Django: Nose, Coverage and Factory Boy](http://www.marinamele.com/2014/03/tools-for-testing-in-django-nose.html)
* [Testing in Django](https://docs.djangoproject.com/en/1.7/topics/testing/)
* [unittest](https://docs.python.org/2.7/library/unittest.html#module-unittest)
* [django-nose](https://pypi.python.org/pypi/django-nose)
* [coverage](https://pypi.python.org/pypi/coverage)
