## Refinery operations
[Supervisor](http://supervisord.org/) (available in the `refinery-platform` virtualenv) is used to control Django development server and Celery processes. Run the following commands from the `refinery-platform` environment in Vagrant VM.

To start Supervisor daemon:

    $ supervisord

To check status of processes under its control:

    $ supervisorctl status

To manage processes:

    $ supervisorctl <start|stop|restart> <process_name>

## Code deployment
To deploy the latest code from Github to Vagrant VM, run the following from the `refinery-deployment` environment on the host:

    $ fab vm update
