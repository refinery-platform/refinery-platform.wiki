####To ensure a full back up of one's Refinery instance, one must ensure that the following items are saved/copied elsewhere.

* The Database
* The File Store - (/vagrant/media/file_store)
* Local Settings - (refinery/config/config.json)

####_Below are some examples of how to accomplish a successful backup, but feel free to use any alternate methods of your own._

***

##Examples:

**Database Backup:**
  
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