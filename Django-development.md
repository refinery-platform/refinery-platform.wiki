1. [Database migrations](#database-migrations)
2. [Context Processors](#context-processors)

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

---

# Context Processors
A [context processor](https://docs.djangoproject.com/en/1.5/ref/templates/api/#writing-your-own-context-processors) has a very simple interface: It’s just a Python function that takes one argument, an HttpRequest object, and returns a dictionary that gets added to the template context. This allows us to expose specific settings throughout our templates and javascript.

**Adding settings to the template context**:

To add a specific setting to the template context, simply add a setting specified within: `<BASE_PATH>/refinery/config/config.json` to the dict named `globally_available_settings` located within: `<BASE_PATH>/refinery/core/context_processors.py`

**Accessing these values**:

In Django templates:
`{{ name_of_setting }}`

In JavaScript:
`refinerySettings.name_of_setting`



