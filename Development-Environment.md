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


# Django debug toolbar

To enable the [Django debug toolbar](https://github.com/django-debug-toolbar/django-debug-toolbar) open `settings.json` with your favorite editor and set `"DEBUG_TOOLBAR": true`. Restart runserver afterwards, e.g. `supervisorctl restart runserver`. Finally if you want to debug the API append `&debug` to your endpoint of choice, e.g. http://192.168.50.50:8000/api/v1/data_sets/?format=json&debug. This wraps the JSON output as HTML, which in turn will load the toolbar.

**Note**: The `&debug` query parameter only works when the toolbar is enabled.


# UI development with Grunt watch for live reload
Set up local settings by copying the sample to `settings.json`.
```bash
$ cp settings.json.sample settings.json
```
Set the following in settings.json
```json
{
  "DEBUG": true,
  "STATICFILES_DIRS": [
    "static/development",
    "ui/development"
  ]
}
```
Finally go into the UI directory `cd ui`, run `grunt watch`, point Chrome to [192.168.50.50:8000](http://192.168.50.50:8000/) and activate the [LiveReload plugin](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei) in Google Chrome. Now every time you make a change Chrome will automatically reload the page for you.

**Note**:
- Make sure to have [Grunt's CLI installed](http://gruntjs.com/getting-started#installing-the-cli) on your host machine, which requires Node.js with NPM.
- Be sure that you start Grunt on your local file system and **not** from within the VM.

## Why are there two separate tasks for compiling and building?
The `build` task does the least that is needed to get Refinery up and running, e.g. translating `LESS` into `CSS` and copying `JS` files to their appropriate directory. This tasks is usually very fast.
The `compile` task does all the _heavy_ lifting that is needed for best performance when running Refinery in production. This usually includes minification of `CSS` and `JS` files, including map creation, as well as adding vendor prefixes to `CSS`. The more files are there the longer this step may take.

# Database migrations
[South docs](http://south.readthedocs.org/)  
Usage:  
1. make changes to Django model(s)  
2. create a new migration: `manage.py schemamigration <app_name> --auto`  
3. apply the migration: `manage.py syncdb --migrate` or `manage.py migrate <app_name>`  
