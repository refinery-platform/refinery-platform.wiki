1. [Database migrations](#database-migrations)

---

# Database migrations
[South docs](http://south.readthedocs.org/)  
Usage:  
1. make changes to Django model(s)  
2. create a new migration: `manage.py schemamigration <app_name> --auto`  
3. apply the migration: `manage.py syncdb --migrate` or `manage.py migrate <app_name>`