## Running unit tests
```bash
workon refinery-platform
./manage.py test [--with-coverage]
./manage.py test file_store/tests.py:FileStoreModuleTest
./manage.py test file_store/tests.py:FileStoreModuleTest.test_file_path_parens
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
