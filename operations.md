## Refinery operations
[Supervisor](http://supervisord.org/) (available in the `refinery-platform` virtualenv) is used to control *Django development server* and *Celery* processes **only**. Run the following commands from the `refinery-platform` virtual environment in Vagrant VM (or use the full path to the binary in the virtualenv directly. eg: `~/.virtualenvs/refinery-platform/bin/supervisorctl`).

To start Supervisor daemon:
```bash
supervisord
```
To check status of processes under its control:
```bash
supervisorctl status
```
To manage processes:
```bash
supervisorctl <start|stop|restart> <process_name>
```
**Please note**: Supervisor is not configured to start at boot time. It starts automatically only when VM is provisioned:
* during the very first `vagrant up`
* any subsequent `vagrant <reload|up> --provision` or `vagrant provision`.

Most other service dependencies are installed using system packages and all are managed using SysV init scripts (Supervisor and virtual environment are not required):
* PostgreSQL: `$ sudo service postgresql <start|stop|restart|status>` (on AWS this runs in a completely separated RDS instance)
* Apache: `$ sudo service apache2 <start|stop|restart|status>`
* RabbitMQ: `$ sudo service rabbitmq-server <start|stop|restart|status>`
* Solr: `$ sudo service solr <start|stop|restart|status>`
* Neo4j: `$ sudo service neo4j-service <start|stop|restart|status>`
* Memcached: `$ sudo service memcached <start|stop|restart|status>`

## Refinery configuration
Configuration settings are stored in `refinery/config/config.json`. This file is created by Puppet from `refinery/config/config.json.erb` template during provisioning if it doesn't exist already. `config.json.erb` is populated with values set in the Puppet manifests: `deployment/manifests/default.pp` (when deploying in Vagrant environment) and `deployment/manifests/aws.pp` (when deploying in AWS environment).

### Site configuration modes
By default the VM starts in _dev_ mode. Also note that re-provisioning will reset the the VM to default settings.

#### Description
* **prod**: Production settings.
* **dev**: Development settings. Starts Django in debug mode.
* **djdt**: Development settings for Django Debug Toolbar.
* **gdev**: UI development settings. Uses unminimized and raw CSS. Suitable for using `grunt watch`.

#### Changing configurations
Run the following commands on the host:
```bash
workon refinery-deployment
fab vm conf:<mode>
```
Then remove port 8000 from the domain name of the Site object.
Note: Django dev server will not serve static files when prod mode is enabled (`DEBUG=False`).

## Code deployment
To deploy the latest code from Github to Vagrant VM, run the following from the `refinery-deployment` environment on the host:
```bash
fab vm update
```

## Logs

Logs for Django dev server and Celery can be accessed using Supervisor:
```bash
supervisorctl tail [-f] <runserver|celeryd:worker1|celeryd:worker2|celerybeat|celerycam>
```
Actual log file locations:

### Vagrant VM
* `/vagrant/refinery/log` - Django dev server, Celery, Solr, Supervisor
* `/var/log/apache2` - Apache/mod_wsgi
    * Contains logs:
        * `access`
        * `default_error`  
        * `error`  
        * `other_vhosts_access` 
        * `refinery_access`
        * `refinery_error`

### AWS
* `/var/log/cloud-init` and `/var/log/cloud-init-output` - logs from instance initialisation.
* `/srv/refinery-platform/refinery/log` - Django dev server, Celery, Solr, Supervisor
* `/var/log/apache2` - Apache/mod_wsgi
    * Contains logs:
        * `access`
        * `default_error`  
        * `error`  
        * `other_vhosts_access` 
        * `refinery_access`
        * `refinery_error`

## Galaxy cleanup
1. Delete unused histories, libraries and workflows using Galaxy GUI
1. [Purge Histories and Datasets](https://wiki.galaxyproject.org/Admin/Config/Performance/Purge%20Histories%20and%20Datasets) in Galaxy
1. Delete files from `/mnt/galaxy/tmp`

CloudMan instructions:
```bash
sudo su - galaxy
cd /mnt/galaxy/galaxy-app
source .venv/bin/activate
```
to purge histories and libraries (does not remove datasets from disk):
```bash
./scripts/cleanup_datasets/cleanup_datasets.py ./config/galaxy.ini -d 0 -r --purge_histories
./scripts/cleanup_datasets/cleanup_datasets.py ./config/galaxy.ini -d 0 -r --purge_libraries
```
to remove datasets from disk:
```bash
./scripts/cleanup_datasets/cleanup_datasets.py ./config/galaxy.ini -d 0 -r --purge_datasets
```
