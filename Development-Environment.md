# PyCharm 4
Enable [Django support](http://www.jetbrains.com/pycharm/webhelp/django-2.html) for the project (set `refinery-platform/refinery` directory as Django project root).

## Remote debugging with a remote virtual environment interpreter
Configure a [remote interpreter](http://www.jetbrains.com/pycharm/webhelp/configuring-remote-python-interpreters.html) (Vagrant and/or SSH). Make sure to select the Python interpreter from the Refinery virtualenv on the remote host (e.g.: `/home/vagrant/.virtualenvs/refinery-platform/bin/python`) - not the system default.

Create [debug/run configurations for Django server](http://www.jetbrains.com/pycharm/webhelp/run-debug-configuration-django-server.html):
* set Host to `0.0.0.0`
* add to Environment variables: `DJANGO_SETTINGS_MODULE=settings`
* choose a corresponding remote interpreter

Additional settings for SSH connection:
* add to Environment variables: `PYTHONPATH=/path/to/remote/virtualenv/refinery-platform/lib/python2.7/site-packages` (to load packages installed into virtual environment)
* add a path mapping (for `manage.py`), e.g.: `/Users/isytchev/code/refinery-platform/refinery` (local) `/srv/scc/apps/refinery-platform/refinery` (remote)