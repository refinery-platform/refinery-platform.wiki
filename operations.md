## Refinery operations
[Supervisor](http://supervisord.org/) (available in the `refinery-platform` virtualenv) is used to control *Django development server* and *Celery* processes **only**. Run the following commands from the `refinery-platform` virtual environment in Vagrant VM.

To start Supervisor daemon:
```bash
$ supervisord
```
To check status of processes under its control:
```bash
$ supervisorctl status
```
To manage processes:
```bash
$ supervisorctl <start|stop|restart> <process_name>
```
**Please note**: Supervisor is not configured to start at boot time. It starts automatically only when VM is provisioned:
* during the very first `vagrant up`
* any subsequent `vagrant <reload|up> --provision` or `vagrant provision`.

Most other service dependencies are installed using system packages and all are managed using SysV init scripts (Supervisor and virtual environment are not required):
* PostgreSQL: `$ sudo service postgresql <start|stop|restart|status>`
* Apache: `$ sudo service apache2 <start|stop|restart|status>`
* RabbitMQ: `$ sudo service rabbitmq-server <start|stop|restart|status>`
* Solr: `$ sudo service solr <start|stop|restart|status>`
* Neo4j: `$ sudo service neo4j-service <start|stop|restart|status>`
* Memcached: `$ sudo service memcached <start|stop|restart|status>`

## Refinery configuration
Configuration settings are stored in `refinery/config/config.json`. This file is created by Puppet from `refinery/config/config.json.erb` template during provisioning if it doesn't exist already. `config.json.erb` is populated with values set in the Puppet manifests: `deployment/manifests/default.pp` (when deploying in Vagrant environment) and `deployment/manifests/aws.pp` (when deploying in AWS environment).

## Code deployment
To deploy the latest code from Github to Vagrant VM, run the following from the `refinery-deployment` environment on the host:

    $ fab vm update

## Deployment in production

### CloudMan
* Create Refinery user and API key then disable account registrations
* Set system timezone to Eastern Time
* Configure autoscaling (min: 1, max: 2, custom type: m4.2xlarge)
