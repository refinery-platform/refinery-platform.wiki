1. [Database migrations](#database-migrations)

---

# Database migrations
Database migrations are handle by South. Take a look at [South's documentation](http://south.readthedocs.org/) for detailed information.

**Procedure**:  
1. make changes to Django model(s)  
2. create a new migration: `./manage.py schemamigration <app_name> --auto`  
3. apply the migration: `./manage.py syncdb --migrate` or `./manage.py migrate <app_name>`

**Trouble shooting**:
- _The Admin interface still shows the old schema._

  Make sure to restart the server. E.g. in dev mode run `$ supervisorctl restart runserver`.