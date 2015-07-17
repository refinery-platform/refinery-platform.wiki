# Solr

## Admin interface

http://192.168.50.50:8983/solr/

## Location

Search indexes are grouped by files, e.g. `search_indexes.py` into cores (collection of documents) for every app. E.g. data set and project related indexes are in `core/search_indexes.py`.

## Updating indexes

There are two slightly different steps to take depending on whether the index model has changed or not.

### Identical model but new data

```bash
python manage.py update_index --using=<core> --batch-size=25
```

`<core>` represents the Django app in which the `search_indexes.py` file is located. `update_index` can also just update a certain document type, e.g. only updated data sets but not projects.

```bash
python manage.py update_index core.DataSet --batch-size=25
```

### Updated index model

When you edited the index you need to take the following three steps.

1. `python manage.py build_solr_schema --using=core > ./solr/core/conf/schema.xml`
2. `supervisorctl restart solr`
3. `python manage.py rebuild_index --using=core --batch-size=25`

**Troubleshooting**:
* You may need to increase the memory for the virtual machine to prevent accidental memory issues.
* Another option to keep the memory usage under control is to decrease the `--batch-size`.

# Celery
Running tasks in the same thread as the main process (normally it runs in a separate process) will make debugging much easier. You can tell Celery to run the task in sync by adding this setting to your settings:
`CELERY_ALWAYS_EAGER = True`
([source](http://stackoverflow.com/a/12705610))
