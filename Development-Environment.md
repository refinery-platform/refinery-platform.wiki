# PyCharm 4
Enable [Django support](http://www.jetbrains.com/pycharm/webhelp/django-2.html) for the project (set `refinery-platform/refinery` directory as Django project root).

## Remote debugging with a remote virtual environment interpreter
Configure a [remote interpreter](http://www.jetbrains.com/pycharm/webhelp/configuring-remote-python-interpreters.html) (Vagrant and/or SSH). Make sure to select the Python interpreter from the Refinery virtualenv on the remote host (e.g.: `/home/vagrant/.virtualenvs/refinery-platform/bin/python` - not the system default).

Create [debug/run configurations for Django server](http://www.jetbrains.com/pycharm/webhelp/run-debug-configuration-django-server.html):
* set Host to `0.0.0.0`, Port to `8000`
* add to Environment variables: `DJANGO_SETTINGS_MODULE=settings` and `PYTHONUNBUFFERED=1`
* choose a corresponding remote interpreter

Additional settings for SSH connection:
* add to Environment variables (to load packages installed into virtual environment): `PYTHONPATH=/path/to/remote/virtualenv/refinery-platform/lib/python2.7/site-packages`
* add to Path mappings (project directory for `manage.py`): `/path/to/local/refinery-platform/refinery` `/path/to/remote/refinery-platform/refinery`

Optionally, forward ports if remote host is behind a firewall, e.g.: `ssh -L18000:localhost:8000 remote-host-name`. Then connect to `http://localhost:18000/` in web browser.

**Troubleshooting**: for some reason remote debugger may exit prematurely with code -1 the first time after configuration is created or changed - simply restart it and it should run successfully the second time.
