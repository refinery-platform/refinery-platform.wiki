# PyCharm 4
Enable [Django support](http://www.jetbrains.com/pycharm/webhelp/django-2.html) for the project (set `refinery-platform/refinery` directory as Django project root).

## Remote debugging with a remote virtual environment interpreter
Configure a [remote interpreter](http://www.jetbrains.com/pycharm/webhelp/configuring-remote-python-interpreters.html) (Vagrant and/or SSH). Make sure to select the Python interpreter from the Refinery virtualenv on the remote host (e.g.: `/home/vagrant/.virtualenvs/refinery-platform/bin/python` - not the system default).

Create [debug/run configurations for Django server](http://www.jetbrains.com/pycharm/webhelp/run-debug-configuration-django-server.html):
* set Host to `0.0.0.0`, Port to `8000`
* add to Environment variables: `DJANGO_SETTINGS_MODULE=settings.dev` and `PYTHONUNBUFFERED=1`
* choose a corresponding remote interpreter

Additional settings for SSH connection:
* add to Environment variables (to load packages installed into virtual environment): `PYTHONPATH=/path/to/remote/virtualenv/refinery-platform/lib/python2.7/site-packages`
* add to Path mappings (project directory for `manage.py`): `/path/to/local/refinery-platform/refinery` `/path/to/remote/refinery-platform/refinery`

Optionally, forward ports if remote host is behind a firewall, e.g.: `ssh -L18000:localhost:8000 remote-host-name`. Then connect to `http://localhost:18000/` in web browser.

**Troubleshooting**: for some reason remote debugger may exit prematurely with code -1 the first time after configuration is created or changed - simply restart it and it should run successfully the second time.


# Django debug toolbar

To enable the [Django debug toolbar](https://github.com/django-debug-toolbar/django-debug-toolbar) run `fab vm conf:djdt` on the host. Finally, if you want to debug the API append `&debug` to your endpoint of choice, e.g. http://192.168.50.50:8000/api/v1/data_sets/?format=json&debug. This wraps the JSON output as HTML, which in turn will load the toolbar.

**Note**: The `&debug` query parameter only works when the toolbar is enabled.


# Grunt
Grunt is the main task runner for Refinery's front end application. There are three general grunt tasks:

1. `grunt compile`
   Standard task to use.
2. `grunt build`
   Only used in conjunction with `grunt watch`.
3. `grunt watch`
   Useful for convenient UI development.

**grunt compile** is the main task, which does all the heavy lifting to get the front end application ready for production use. This includes copying files to the production directory, minifying and concatenating, including source map creation, as well as translating less to CSS and adding vendor prefixes. Before reporting bugs please make sure you ran this task.

**grunt build** is the smaller brother of compile. It only does as little as possible to get the front end application running. This basically means that no files are minimized and no vendor prefixes are added to CSS.

**grunt watch** is the reason for _grunt build_. This tasks is watching all source files and re-runs certain parts of _grunt build_ automatically when changes are being made and triggers a page reload.

## Grunt watch
Run `fab vm conf:gdev` on the host, then `cd ui`, run `grunt watch`, point Chrome to [192.168.50.50:8000](http://192.168.50.50:8000/) and activate the [LiveReload plugin](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei). Now every time you make a change Chrome will automatically be reload by Grunt.

**Options**:
- `--autoprefix` Explicitly turns on auto-prefixing for `grunt build` and `grunt watch`. This can be useful when visual bugs are observed, e.g. Safari <= 8 doesn't support vendor-free `translate3d`.

**Note**:
- Make sure to have [Grunt's CLI installed](http://gruntjs.com/getting-started#installing-the-cli) on your host machine, which requires Node.js with NPM.
- Be sure that you start Grunt on your local file system and **not** from within the VM.

### Why are there two separate tasks for compiling and building?
The `build` task does as little as possible that is needed to get Refinery up and running, e.g. translating `LESS` into `CSS` and copying `JS` files to their appropriate directory. These tasks is usually very fast, while computationally more challenging tasks like minimized are omitted to make `grunt watch` as responsive as possible.

# Database migrations
[South docs](http://south.readthedocs.org/)  
Usage:  
1. make changes to Django model(s)  
2. create a new migration: `manage.py schemamigration <app_name> --auto`  
3. apply the migration: `manage.py syncdb --migrate` or `manage.py migrate <app_name>`  