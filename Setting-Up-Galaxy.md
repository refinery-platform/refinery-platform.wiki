> ## Note
> Currently Refinery uses a slightly modified and older version of Galaxy Central until the issues described in [#476](https://github.com/parklab/refinery-platform/issues/476) have been addressed.

## Preparations

1. Install and configure a [Postgresql](https://wiki.postgresql.org/wiki/Detailed_installation_guides) server.
1. Install and configure [Mercurial](https://www.mercurial-scm.org/wiki/Download) (`hg` command).

## Install and Configure Galaxy

### Prepare Postgresql Database
1. Clone the `galaxy-central-hbc` repository from https://bitbucket.org/hbc/galaxy-central-hbc using Mercurial: `hg clone https://bitbucket.org/hbc/galaxy-central-hbc`.
1. Create a Postgresql database for use with Galaxy: `createdb galaxy-hbc`
1. Create a user account for the `galaxy-hbc` database: 
```bash
$ psql galaxy-hbc
galaxy-hbc=# CREATE USER galaxy WITH PASSWORD 'galaxy';
galaxy-hbc=# GRANT ALL PRIVILEGES ON DATABASE "galaxy-hbc" to galaxy;
galaxy-hbc=# \q
```

### Configure Galaxy Settings
1. Create a directory named `tool-dependencies` in the root directory of your `galaxy-central-hbc` repository.
1. Copy `universe_wsgi.ini.sample` into `universe_wsgi.ini`.
1. Open `universe_wsgi.ini` in a text editor.
1. Locate `database_connection`, uncomment the line and set `database_connection = postgres://galaxy:galaxy@localhost:5432/galaxy-hbc`.
1. Locate `tool_dependency_dir`, uncomment the line and set `tool_dependency_dir = <BASEPATH>/galaxy-central-hbc/tool-dependencies`, where `<BASEPATH>` is the absolute path to your `galaxy-central-hbc` directory.
1. Locate `host`, uncomment the line and set `host = 0.0.0.0`.

### Launch Galaxy and Create Account
1. Call `./run.sh` in the root directory of the `galaxy-central-hbc` repository.
1. Go to `http://127.0.0.1:8080` and create a new Galaxy user account using `admin@example.com` as email address and `test123` as password.
1. Go back to `universe_wsgi.ini`, locate `admin_users`, uncomment the line and set `admin_users = admin@example.com`.
1. Restart Galaxy.
1. Log into your Galaxy instance with your admin user account and create an API Key in the _User_ menu. 

### Install Sample Tools and Workflows
1. Open http://127.0.0.1:8080 with your web browser.
2. Log in with your user and password.
3. In the top menu bar click `Admin -> Search and browse tool sheds -> Galaxy test tool shed -> Browse valid repositories` <br>
(see https://wiki.galaxyproject.org/Tool%20Shed)
4. Search for `refinery` and click `refinery_test -> Preview and install -> Install to Galaxy`
5. Optionally specify a new category - e.g. `Refinery Platform` and hit `Install`
6. Click `Workflow` in the top menu bar and `Upload or import workflow`
7. When you switch back to the home view of Galaxy, you should now see your installed tools in the left navigation bar category as well as the uploaded or imported workflows at `Workflows`.

### Configure Host Environment for Your Galaxy Instance
> ### Note
> _These instructions assume that the user has background knowledge in creating environment variables for their respective OS_.

1. Create an environment variable called `GALAXY_DATABASE_DIR` on your host OS and set it to the database directory of your Galaxy instance, i.e. `<BASEPATH>/galaxy-central-hbc/database`. This directory will be mapped into the VM to give Refinery direct access to the files of your Galaxy instance.

1. _Optional_:  Create an environment variable called `REFINERY_VM_TRANSFER_DIR` and set it to a directory of your choice. This directory will be mapped into the VM and can be used to transfer data between the host and the VM and vice versa, e.g. for bulk import of datasets that are residing on the host into your Refinery instance.
1. Restart your VM with `vagrant reload` to make the above changes effective.

**Creating an Env. Variable (OSX):** 
```bash
export GALAXY_DATABASE_DIR=<BASEPATH>/galaxy-central-hbc/database/
```

## Configure Refinery and Import Workflows

### Configure Refinery for Your Galaxy Instance
1. Log into the Refinery Admin interface and create a new `Instance` in the `galaxy_connector` app:
```
Base URL: http://192.168.50.1:8080
Data url: datasets
Api url: api
Api key: <APIKEY>
Description: admin account
```
Check _Local Download_ and use the API key generated in the Galaxy instance for `<APIKEY>`.
###Adding a Galaxy instance & Creating a WorkflowEngine

Before you can import _Workflows_ from a Galaxy installation into Refinery, the following requirements have to be met:

* You have to add a _Galaxy Instance_ for the Galaxy installation in question to Refinery through the admin UI.

* You have to create a _Workflow Engine_ for this _Galaxy Instance_ using the `create_workflowengine` command, which requires a _Galaxy Instance_ id and the name of a group that should own the workflow engine, e.g. “Public”.

* _Galaxy Instance_ ids can be found here:  http://192.168.50.50:8000/admin/galaxy_connector/instance/

```python
>>> python manage.py create_workflowengine <instance_id> "<group_name>"
```

Alternatively, you can also create a workflow engine through the admin UI, in that case, however, you have to manually assign ownership to the managers of the group that should own the workflow engine.

### Annotate and Import Workflows into Refinery
1. Now you are ready to import workflows into Refinery and execute them on data stored in the Refinery data repository. 
1. You will need to [Annotate or Import your own workflows](https://github.com/parklab/refinery-platform/wiki/Annotating-&-Importing-Galaxy-Workflows) before being able to run an Analysis within Refinery.