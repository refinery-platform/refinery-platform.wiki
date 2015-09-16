To ensure a full back up of one's Refinery instance, one must ensure that the following items are saved/copied elsewhere.

* PostgreSQL database
* File store - (/vagrant/media/file_store)
* Local settings - (refinery/config/config.json)
* Neo4J graph database if used (/opt/neo4j/)

Below are instructions on how to accomplish a successful backup.

---

# Backups

### PostgreSQL database
  
According to: [http://www.postgresql.org/docs/9.1/static/app-pgdump.html](http://www.postgresql.org/docs/9.1/static/app-pgdump.html)

**DB Dump:** 
```bash
$ pg_dump -Fc mydb > db.dump
```
**DB Restore:** 
```bash
$ pg_restore -d newdb db.dump
```
***
**File Store Backup:**

**Compress and save:** 
```bash
$ tar -zcvf filestore_backup.tar.gz /vagrant/media/file_store
```
**Extract:** 
```bash
$ tar -zxvf filestore_backup.tar.gz -C /vagrant/media/file_store
```
***
**Local Settings Backup:**

**Compress and save:** 
```bash
$ tar -zcvf settings_backup.tar.gz refinery/config/config.json
```
**Extract:** 
```bash
$ tar -zxvf settings_backup.tar.gz -C refinery/config/config.json
```

### Neo4J

Refinery is using Neo4J's community server, which does not come with a dedicated backup solution. Thus, we suggest following [Stefan Armbruster's recommendation][neo4j-backup]:

1. Shut down Neo4J

   ```
   $ supervisorctl stop neo4j
   ```

2. Backup `graph.db`

   ```
   $ rsync -azP /opt/neo4j/data/graph.db/ /vagrant/transfer/backups/neo4j
   ```

3. Restart Neo4J

   ```
   $ supervisorctl start neo4j
   ```

---

# Restore

Follow the instructions regarding the [installation](..#installing-and-launching-for-development) of Refinery first and make sure that you replace your backed up settings before provisioning the vm. Then restore the other data step by step.

### Local settings

### PostgreSQL database

### Solr's index

```
$ ./manage.py update_index
```

### Neo4J's graph database

1. Shut down Neo4J

   ```
   $ supervisorctl stop neo4j
   ```

2. Restore `graph.db`

   ```
   $ rsync -azP /vagrant/transfer/backups/neo4j/ /opt/neo4j/data/graph.db
   ```

3. Restart Neo4J

   ```
   $ supervisorctl start neo4j
   ```

[neo4j-backup]: http://stackoverflow.com/a/25569005/981933