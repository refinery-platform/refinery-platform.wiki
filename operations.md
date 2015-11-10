## Refinery operations

[Supervisor](http://supervisord.org/) (available in the `refinery-platform` virtualenv) is used to control Django development server and Celery processes.
To start Supervisor daemon:

    (refinery-platform)vagrant@refinery:/vagrant/refinery$ supervisord

To check status of processes under its control:

    (refinery-platform)vagrant@refinery:/vagrant/refinery$ supervisorctl status

To manage processes:

    (refinery-platform)vagrant@refinery:/vagrant/refinery$ supervisorctl <start|stop|restart> <process_name>
