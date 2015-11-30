1. [PyCharm 5](#pycharm-5)
2. [Django debug toolbar](#django-debug-toolbar)
3. [Refinery configuration modes](#refinery-configuration-modes)

---

## PyCharm 5
Enable [Django support](http://www.jetbrains.com/pycharm/webhelp/django-2.html) for the project (set `refinery-platform/refinery` directory as Django project root).

### Remote debugging with a remote virtual environment interpreter
Configure a [remote interpreter](http://www.jetbrains.com/pycharm/webhelp/configuring-remote-python-interpreters.html) (Vagrant and/or SSH). Make sure to select the Python interpreter from the Refinery virtualenv on the remote host (e.g.: `/home/vagrant/.virtualenvs/refinery-platform/bin/python` - not the system default).

#### Django dev server
Create [run/debug configuration for Django server](http://www.jetbrains.com/pycharm/webhelp/run-debug-configuration-django-server.html):
* set Host to `0.0.0.0`, Port to `8000`
* add to Environment variables: `DJANGO_SETTINGS_MODULE=config.settings.<CONFIG>` and `PYTHONUNBUFFERED=1`
  * `<CONFIG>` is a deployment mode supported by our Fabric script (`fab vm conf:<CONFIG>`) and by default one of `dev`, `prod`, `gdev`, or `djdt`. 
  * The value of `<CONFIG>` used for the `DJANGO_SETTINGS_MODULE` has to match the value of `<CONFIG>` used when launching the VM.
* choose a corresponding remote interpreter

#### Celery
> **NOTE:** Adding [`CELERY_ALWAYS_EAGER = True`](https://github.com/parklab/refinery-platform/wiki/Celery-development#syncing-tasks) to your settings file will run Celery tasks on the main thread, making debugging much easier.

Create [run/debug configuration for Python](https://www.jetbrains.com/pycharm/help/run-debug-configuration-python.html):
* set Script to the path to of `manage.py` on the host
* set Script parameters to run the Celery worker, for example: `celeryd -c 4 -Q celery --events`
* set Environment variables and remote interpreter as above

Additional settings for SSH connection:
* add to Environment variables (to load packages installed into virtual environment): `PYTHONPATH=/path/to/remote/virtualenv/refinery-platform/lib/python2.7/site-packages`
* add to Path mappings (project directory for `manage.py`): `/path/to/local/refinery-platform/refinery` `/path/to/remote/refinery-platform/refinery`

Optionally, forward ports if remote host is behind a firewall, e.g.: `ssh -L18000:localhost:8000 remote-host-name`. Then connect to `http://localhost:18000/` in web browser.

**Troubleshooting**:

1. Remote debugger may exit prematurely with code -1 the first time after configuration is created or changed - simply restart it and it should run successfully the second time.
1. Ignore `New process is launching (breakpoints won't work in the new process)` message from the debugger - breakpoints do work if "Attach to subprocess automatically while debugging" is enabled.
1. The default configuration after (re-)provisioning is `prod`

## Django debug toolbar

To enable the [Django debug toolbar](https://github.com/django-debug-toolbar/django-debug-toolbar) run `fab vm conf:djdt` on the host. Finally, if you want to debug the API append `&debug` to your endpoint of choice, e.g. http://192.168.50.50:8000/api/v1/data_sets/?format=json&debug. This wraps the JSON output as HTML, which in turn will load the toolbar.

**Note**: The `&debug` query parameter only works when the toolbar is enabled.


## Refinery configuration modes

By default the VM starts in _dev_ mode. Also note that re-provisioning will reset the the vm to default settings.

#### Description

**prod**: Production settings.

**dev**: Development settings. Starts Django in debug mode.

**djdt**: Development setting with Django debug toolbar.

**gdev**: UI development settings. Uses unminimized and raw CSS. Suitable for using `grunt watch`

### Changing configurations

```bash
$ workon refinery-deployment
$ fab vm conf:<CONFIG>
```