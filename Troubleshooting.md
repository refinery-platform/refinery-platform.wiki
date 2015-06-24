### Are all services running?
Check status of services:

`supervisorctl status`

Restart all services at once:

`supervisorctl restart all`

### Supervisorctl can't connect
Start supervisord:

`supervisord`

### PostgreSQL server crash
Celery leaks memory when `DEBUG=True` in Django settings, so if PostgreSQL server crashes or other services fail to start, check memory use with `free -m` and if the amount of free memory is below 250M, do `supervisorctl restart celerycam` from the Refinery virtualenv.
