**Content:**

1. [Backup](#backup)
2. [Restore](#restore)

---

[AWS backups](https://github.com/refinery-platform/refinery-platform/wiki/AWS-backups)

**Note:**

To ensure a full back up of one's Refinery instance, one must ensure that the following items are saved/copied elsewhere.

* Local settings
* PostgreSQL database
* File store
* Neo4J graph database if used

Below are instructions on how to accomplish a complete backup.

---

# Backup

**Script:**

For convenience we provide a backup script, which performs each step, creates a compressed archive and moves it into Refinery's synced directory. Follow the instructions below to backup your Refinery instance.

Note: If the [enviornmental variable](https://github.com/parklab/refinery-platform/wiki/setting-up-galaxy#configure-host-environment-for-your-galaxy-instance) `REFINERY_VM_TRANSFER_DIR` is set up and you work with the dev vm the final tarball is moved to this transfer directory. Edit `BACKUP_FINAL` if you need to move the final tarball somewhere else.

```bash
$ vagrant ssh
$ workon refinery-platform
$ cd /vagrant
$ ./backup.sh
```

**Note:** The script does not take care of managing backup tarballs!

### Local settings

```bash
$ gzip -c < /vagrant/refinery/config/config.json > /vagrant/transfer/backup/settings/config.json.gz
```
### PostgreSQL database
  
According to: [http://www.postgresql.org/docs/9.1/static/app-pgdump.html](http://www.postgresql.org/docs/9.1/static/app-pgdump.html)

```bash
$ pg_dump -Fc refinery > /vagrant/transfer/backup/postgresql/refinery.dump
```

### File store

```bash
$ rsync -azP /vagrant/media/file_store/ /vagrant/transfer/backup/file_store
```

### Neo4J

Refinery is using Neo4J's community server, which does not come with a dedicated backup solution. Thus, we suggest following [Stefan Armbruster's recommendation][neo4j-backup]:

1. Shut down Neo4J

   ```bash
   $ supervisorctl stop neo4j
   ```

2. Backup `graph.db`

   ```bash
   $ rsync -azP /opt/neo4j/data/graph.db/ /vagrant/transfer/backups/neo4j
   ```

3. Restart Neo4J

   ```bash
   $ supervisorctl start neo4j
   ```

---

# Restore

Follow the instructions regarding the [installation](..#installing-and-launching-for-development) of Refinery first and make sure that you replace your backed up settings before provisioning the vm. Then restore the other data step by step.

If you created your backups using [our backup script](#backup), you can easily restore a backup using our restore script. Follow the instructions below.

```bash
$ vagrant ssh
$ workon refinery-platform
$ cd /vagrant
$ ./restore.sh /vagrant/transfer/20000101.tar.gz
```

**Notes:**
 - Do not rename the backup's tarball created by `backup.sh`, otherwise `restore.sh` will fail.
 - Make sure that all services are running properly; e.g. Solr and Neo4J.

### Local settings

```bash
$ gzip -d < /vagrant/transfer/config.json.gz > /vagrant/refinery/config/config.json
```

### PostgreSQL database

```bash
$ pg_restore -d refinery /vagrant/transfer/backup/postgresql/refinery.dump
```

### File store

```bash
$ rsync -azP /vagrant/transfer/backup/file_store/ /vagrant/media/file_store
```

### Neo4J's graph database

1. Shut down Neo4J

   ```bash
   $ supervisorctl stop neo4j
   ```

2. Restore `graph.db`

   ```bash
   $ rsync -azP /vagrant/transfer/backups/neo4j/ /opt/neo4j/data/graph.db
   ```

3. Restart Neo4J

   ```bash
   $ supervisorctl start neo4j
   ```

### Solr's index

As we are not backing up Solr's index, it needs to be rebuild after restoring the data. Feel free to adjust (or remove) `--batch-size` depending on your server specs. Usually a batch size of 25 works fine even when developing locally.

**Prerequisite:**

- Make sure that the VM is running and that all services started. You can check the status of services using `supervisorctl status`.

```bash
$ ./manage.py update_index --batch-size 25
```

[neo4j-backup]: http://stackoverflow.com/a/25569005/981933