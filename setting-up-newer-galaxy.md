> ### Note:
> These instructions have been tested with Galaxy version 15.10 & 16.01

## Preparations

1. Install and configure a [Postgresql](https://wiki.postgresql.org/wiki/Detailed_installation_guides) server.

## Install and Configure Galaxy

### Prepare Postgresql Database

1. Clone the `galaxy` repository that is currently in use by CloudMan. Make sure to choose the right release (See https://wiki.galaxyproject.org/Develop/SourceCode):

   ```bash
   git clone https://github.com/galaxyproject/galaxy
   git checkout release_16.01
   ```
   > ###Note: 
   >
   > To update an existing galaxy instance simply `git checkout release_XX.XX` and then `sh manage_db.sh upgrade`
   >
   > CloudMan currently (Mar 28, 2016) requires _release_16.01_. 

2. Create a PostgreSQL database for use with Galaxy:

   ```bash
   $ psql galaxy
   CREATE DATABASE galaxy;
   ```

3. Create a user account for the `galaxy` database: 

   ```bash
   $ psql galaxy
   CREATE USER galaxy WITH PASSWORD 'galaxy';
   GRANT ALL PRIVILEGES ON DATABASE "galaxy" to galaxy;
   ```

### Configure Refinery Settings

As of commit: https://github.com/parklab/refinery-platform/commit/d9d6d81b8d834daff5763d9392fe6f85d2be0f25
there is a setting: `REFINERY_GALAXY_ANALYSIS_CLEANUP` that allows you to specify how/when galaxy libraries, histories, and workflows should be deleted/purged.

The default option is: `"ON_SUCCESS"` which will perform deletion upon a successful Analysis.

Other available options are: `"ALWAYS"` and `"NEVER"`.

### Configure Galaxy Settings

The following steps assume that you are in your Galaxy's root directory

1. Create a directory named `tool-dependencies`.

   ```bash
   $ mkdir tool-dependencies
   ```
1. Copy the sample configs:

  ```bash
  cp config/galaxy.ini.sample config/galaxy.ini
  cp config/tool_sheds_conf.xml.sample config/tool_sheds_conf.xml
  ```

1. Open `galaxy.ini` in a text editor.

1. Locate `database_connection`, uncomment the line and set `database_connection = postgres://galaxy:galaxy@localhost:5432/galaxy`.

1. Locate `tool_dependency_dir`, uncomment the line and set `tool_dependency_dir = <BASEPATH>/galaxy/tool-dependencies`, where `<BASEPATH>` is the absolute path to your `galaxy` directory.

1. Locate `host`, uncomment the line and set `host = 0.0.0.0`.

1. If the purging of histories is desired, locate `allow_user_dataset_purge` uncomment the line and set `allow_user_dataset_purge` = `True`

1. Optional, to help with debugging job failures: `cleanup_job = onsuccess`

### Launch Galaxy and Create Account

1. Run `sh run.sh` in the root directory of the `galaxy` repository.
1. Go to `http://127.0.0.1:8080` and create a new Galaxy user account using `admin@example.com` as email address and `test123` as password.
1. Go back to `galaxy.ini`, locate `admin_users`, uncomment the line and set `admin_users = admin@example.com`.
1. Restart Galaxy.
1. Log into your Galaxy instance with your admin user account and create an API Key in the _User_ menu. 

### Install Sample Tools and Workflows
1. Uncomment the test toolshed located in: `config/tool_sheds_conf.xml.sample`
2. Copy `config/tool_sheds_conf.xml.sample` into `config/tool_sheds_conf.xml`
3. Open http://127.0.0.1:8080 with your web browser.
4. Log in with your user and password.
5. In the top menu bar click `Admin -> Search Tool Shed -> Galaxy test tool shed` <br>
see https://wiki.galaxyproject.org/Tool%20Shed)
6. Search for `refinery` and click `refinery_test -> Preview and install -> Install to Galaxy`
7. Optionally specify a new category - e.g. `Refinery Platform` and hit `Install`
8. Click `Admin` in the top menu bar and `Manage Installed tools`
9. Click on 'refinery_test' then proceed to click on the test workflows and install each one by clicking on `Repository Actions` -> `import workflow to Galaxy`
10. When you switch back to the home view of Galaxy, you should now see your installed tools in the left navigation bar category as well as the uploaded or imported workflows at `Workflows`.

### Configure Host Environment for Your Galaxy Instance
> ### Note
> _These instructions assume that the user has background knowledge in creating environment variables for their respective OS_.

1. Create an environment variable called `GALAXY_DATABASE_DIR` on your host OS and set it to the database directory of your Galaxy instance, i.e. `<BASEPATH>/galaxy/database`. This directory will be mapped into the VM to give Refinery direct access to the files of your Galaxy instance.

1. _Optional_:  Create an environment variable called `REFINERY_VM_TRANSFER_DIR` and set it to a directory of your choice. This directory will be mapped into the VM and can be used to transfer data between the host and the VM and vice versa, e.g. for bulk import of datasets that are residing on the host into your Refinery instance.
1. Restart your VM with `vagrant reload` to make the above changes effective.

**Creating an Env. Variable (OSX):** 
```bash
export GALAXY_DATABASE_DIR=<BASEPATH>/galaxy/database/
```

**Pro-Tip:** If you don't want to pollute your global environmental space, you can utilize virtualenv's _postactivate_ hook.

1. `workon refinery-deployment`
2. `nano $VIRTUAL_ENV/bin/postactivate`
3. Add the following and make sure you adjust the path to the location of your galaxy's db.

   ```bash
   if [[ -n $GALAXY_DATABASE_DIR ]]
   then
       export GALAXY_DATABASE_DIR_BACKUP=$GALAXY_DATABASE_DIR
   fi
   export GALAXY_DATABASE_DIR=/path/to/galaxy/database
   ```

4. `nano $VIRTUAL_ENV/bin/predeactivate`
5. Add the following

   ```bash
   if [[ -n $GALAXY_DATABASE_DIR_BACKUP ]]
   then
       export GALAXY_DATABASE_DIR=$GALAXY_DATABASE_DIR_BACKUP
       unset GALAXY_DATABASE_DIR_BACKUP
   else
       unset GALAXY_DATABASE_DIR
   fi
   ```

## Configure Refinery and Import Workflows

### Configure Refinery for Your Galaxy Instance

> NOTE: You will not need the port `8080` as shown in these instructions if you are configuring this for a cloudman instance. Simply `http://<master_node_private_ip>` will suffice 

1. Log into the Refinery Admin interface and create a new `Instance` in the `galaxy_connector` app:
```
Base URL: http://192.168.50.1:8080
Data url: datasets
Api url: api
Api key: <APIKEY>
Description: admin account
```
Check _Local Download_ and use the API key generated in the Galaxy instance for `<APIKEY>`.

**Trouble shooting:** If you have problems importing workflows using `./manage.py import_workflows` because the importer doesn't seem to be able to connect to Galaxy then your gateway's address might be wrong. To find out what the actual address of your gate way is run `netstat -rn`. This will print something like this:

```bash
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         10.0.2.2        0.0.0.0         UG        0 0          0 eth0
10.0.2.0        0.0.0.0         255.255.255.0   U         0 0          0 eth0
192.168.50.0    0.0.0.0         255.255.255.0   U         0 0          0 eth1
```

Look for the entry with the destination `0.0.0.0` and copy the _Gateway_ address. Next you have to edit your galaxy_connector instance's base URL. For example `http://192.168.50.1:8080` --> `http://10.0.2.2:8080`.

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