# **THIS PAGE IS NOT FINALIZED**

**Database Backup:**
  
  According to: [http://www.postgresql.org/docs/9.1/static/app-pgdump.html](http://www.postgresql.org/docs/9.1/static/app-pgdump.html)

    **Dump** `$ pg_dump -Fc mydb > db.dump`

    **Restore** `$ pg_restore -d newdb db.dump`

**File store Backup:**

    **Compress and save** `tar -zcvf filestore_backup.tar.gz /vagrant/media/file_store`

    **Extract** `tar -zxvf filestore_backup.tar.gz -C /vagrant/media/file_store

**Local settings:**
    `????`

**job queues in RabbitMQ:**
    `????`