# Manage Synonyms for Search

> This document explains how to enable synonym search for Solr's data set search, add synonyms and remove synonyms.

**Content:**

1. [Install a Synonym Analyzer](#1-install-a-synonym-analyzer)
2. [Enable Synonym Search](#2-enable-synonym-search)
3. [Add, Update or Remove Synonyms](#3-add-update-or-remove-synonyms)

---

### 1. Install a Synonym Analyzer

> For the sake of completeness this section still remains but you can safely ignore it because the synonym analyzer is installed by default in `/solr/lib/`. Don't waste your precious time and jump right to [Enable Synonym Search](#2-enable-synonym-search)! Cheers.

In order to enable searching across synonyms, a custom query analyzer needs to be installed. At the moment only [Nolan Lawson's synonym query analyzer](https://github.com/healthonnet/hon-lucene-synonyms) is supported. Follow the steps to install it.

1. Get the source code and compile it on a unix system:

   ```
   git clone https://github.com/healthonnet/hon-lucene-synonyms
   cd hon-lucene-synonyms
   mvn clean install
   ```

2. Copy the compiled JAR to your Refinery's transfer directory:

   ```
   cp ./target/hon-lucene-synonyms-2.0.0.jar /path/to/your/tranfer/dir/
   ```

3. Start Vagrant, _ssh_ into the VM, _workon_ refinery-deployment, and enable synonym search by setting `SOLR_SYNONYMS` to `true` in your `config/config.json`.

   **Pro-Tipp:** You need to restart runserver or Apache for the changed to take effect.

4. Install the plugin like so:

   ```
   ./manage.py install_solr_plugin --jar /vagrant/transfer/hon-lucene-synonyms-2.0.0.jar
   ```

   **Expert-Tipp:** Listen to the smart Refinery Platform and restart Solr now: `sudo service solr restart`. If you plan to add synonyms right away you can wait with the restart until you're done with everything.

Cheers! You've successfully installed the synonym query analyzer. Next add some fancy synonyms.

#### Uninstallation

In case you got annoyed by finding to many great search results, you can remove the Solr plugin like so:

```
./manage.py uninstall_solr_plugin --name hon-lucene-synonyms-2.0.0.jar
```

**Note:** Nolan will be very sad. 😢

### 2. Enable Synonym Search

Enable or disable the synonym search like so:

1. Start Vagrant, _ssh_ into the VM, _workon_ refinery-deployment, and enable synonym search by setting `SOLR_SYNONYMS` to `true` in your `config/config.json`.

   **Pro-Tipp:** You need to restart runserver and Apache for the changed to take effect.

### 3. Add, Update or Remove Synonyms

1. Prepare a text file with synonyms in a format compatible with Solr.

   **Pro-Tipp:** Be lazy and use the scripts available at https://github.com/refinery-platform/solr-synonyms.

2. Move or copy the synonyms file to your transfer directory:

   ```
   mv ./my-fancy-synonyms.txt /path/to/your/tranfer/dir/
   ```

3. Start Vagrant, _ssh_ into the VM, _workon_ refinery-deployment, and import the synonyms:

   ```
   ./manage.py solr_synonyms --synonyms /vagrant/transfer/my-fancy-synonyms.txt --identifier mfs
   ```

  If you want to update synonyms simply use the same command as above. In case you want to get rid of synonyms simple omit `--synonyms` but keep `--identifier`.

   **Pro-Tipp:** `./manage.py solr_synonyms -h` for details.

4. Restart Solr and let the magic happen:

   ```
   sudo service solr restart
   ```