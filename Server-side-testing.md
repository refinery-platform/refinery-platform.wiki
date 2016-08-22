## Running tests
```bash
workon refinery-platform
./manage.py test [--with-coverage]
./manage.py test file_store/tests.py:FileStoreModuleTest
./manage.py test file_store/tests.py:FileStoreModuleTest.test_file_path_parens
```

## Resources
* [Tools for Testing in Django: Nose, Coverage and Factory Boy](http://www.marinamele.com/2014/03/tools-for-testing-in-django-nose.html)

## Technologies
* [unittest](https://docs.python.org/2.7/library/unittest.html#module-unittest)
* [django-nose](https://pypi.python.org/pypi/django-nose)
* [coverage](https://pypi.python.org/pypi/coverage)
