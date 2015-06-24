### Are all services running?
Check status of services:

`supervisorctl status`

Restart all services at once:

`supervisorctl restart all`

### Supervisorctl can't connect
Start supervisord:

`supervisord`

### PostgreSQL server crash

```
OperationalError at /
could not connect to server: No such file or directory
    Is the server running locally and accepting
    connections on Unix domain socket "/var/run/postgresql/.s.PGSQL.5432"?
```
Celery leaks memory when `DEBUG=True` in Django settings, so if PostgreSQL server crashes or other services fail to start, check memory use with `free -m` and if the amount of free memory is below 250M, do `supervisorctl restart celerycam` from the Refinery virtualenv and restart the PostgreSQL server with `sudo /usr/sbin/service postgresql start`.