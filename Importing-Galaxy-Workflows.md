Before you can import _Workflows_ from a Galaxy installation into Refinery, the following requirements have to be met:

* You have to add a _Galaxy Instance_ for the Galaxy installation in question to Refinery [through the admin UI](https://github.com/refinery-platform/refinery-platform/wiki/setting-up-newer-galaxy#configure-refinery-for-your-galaxy-instance).

* You have to create a _Workflow Engine_ for this _Galaxy Instance_ using the `create_workflowengine` command, which requires a _Galaxy Instance_ id and the name of a group that should own the workflow engine, e.g. “Public”.

* _Galaxy Instance_ ids can be found here:  http://192.168.50.50:8000/admin/galaxy_connector/instance/

```python
>>> python manage.py create_workflowengine <instance_id> "<group_name>"
```

Alternatively, you can also create a workflow engine through the admin UI, in that case, however, you have to manually assign ownership to the managers of the group that should own the workflow engine.

* You have to [annotate](https://github.com/parklab/refinery-platform/wiki/annotating-galaxy-workflows) all workflows in the Galaxy installation that you want to import.

Once these requirements have been met, run the `import_workflows` command:
    
```python
>>> python manage.py import_workflows
```

This command will attempt to import _Workflows_ from all _Workflow Engines_ registered in your Refinery server. All Galaxy workflows that are annotated as Refinery _Workflows_ will be parsed and imported if annotated correctly. Annotation errors will be reported, as well as the total number of _Workflows_ imported from each _Workflow Engine_.

Existing _Workflows_ in your Refinery server will be deactivated but not deleted. Deactivated workflows can no longer be executed but their information can be accessed through the _Analyses_ in which they were run.

## Troubleshooting
Error message: `NotUserNorGroup: User/AnonymousUser or Group instance is required`

Cause: _Workflow Engine_ is not owned by any group
