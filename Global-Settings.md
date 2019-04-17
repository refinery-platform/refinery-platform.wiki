The following page explains the global settings for Refinery which can be set [`refinery/config/config.json`](../blob/develop/refinery/config/config.json.erb).

---

**AUTO_LOGIN** [_array_]: <user database id [_int_]>

_Description_: When specifying a key value pair you can automatically log in as this user without specifying a password. This can be useful for grouping public data sets.

_Example_: With the setting below you can log in as the user with ID _3_ by going to [http://192.168.50.50:8000/auto_login/?user=3](http://192.168.50.50:8000/auto_login/?user=3). An example demo can be found on the landing page at [http://satori.cloud.refinery-platform.org](http://satori.cloud.refinery-platform.org).

```
[3]
```