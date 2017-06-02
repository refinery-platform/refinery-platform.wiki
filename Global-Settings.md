The following page explains the global settings for Refinery which can be set [`refinery/config/config.json`](../blob/develop/refinery/config/config.json.erb).

---

**AUTO_LOGIN** [_object_]: <user identifier [_string_]>:<user db id [_int_]>

_Description_: When specifying a key value pair you can automatically log in as this user without specifying a password. This can be useful for grouping public data sets.

_Example_: With the setting below you can log in as the _super cool user_ by going to [http://192.168.50.50:8000/auto_login/?user=super_cool_user](http://192.168.50.50:8000/auto_login/?user=super_cool_user). An example demo can be found on the landing page at [http://satori.cloud.refinery-platform.org](http://satori.cloud.refinery-platform.org).

```
{
  'super_cool_user': 3
}
```

_Default_: `{}`

---

**JAVA_ENTITY_EXPANSION_LIMIT** [_int_]:

_Description_: This setting is used by OwlNeo4J. Find out more at [https://github.com/flekschas/owl2neo4j#import-ontology](https://github.com/flekschas/owl2neo4j#import-ontology) under _Importing large ontologies_.

_Default_: `1000000`

---

**SATORI_DEMO** [_boolean_]:

_Description_: When setting this to `true` Refinery is loaded with a special theme that emphasizes the dataset exploration interface on the dashboard.

_Example_: [http://satori.cloud.refinery-platform.org](http://satori.cloud.refinery-platform.org)

_Default_: `false`