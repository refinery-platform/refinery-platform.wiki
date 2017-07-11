## Why is this technique useful?

- Some of the [ontology imports](https://github.com/refinery-platform/ontology-imports), when done manually, are memory hogs and require at least 8G to successfully import. This is troublesome on our EC2 instances since they are normally configured with 4G and upping this value just for the means of importing ontologies is a hassle. When we are importing from a pre-imported Neo4J database this issue does not arise.

- Manually importing ontologies/annotations can take a very long time (hours). Using the pre-imported Neo4J DB is super speedy 🏃.

## Steps to install:

1. Log into the EC2 instance.
2. Download the Neo4J DB backup located in our `data.cloud.refinery-platform.org` S3 bucket: `wget http://data.cloud.refinery-platform.org.s3.amazonaws.com/data/stem-cell-commons/neo4j/2015/graph.db.zip` to `/var/lib/neo4j/data/`.
3. Stop the Neo4J service: `sudo service neo4j-service stop`.
4. Remove the current (empty) database. `sudo rm -rf graph.db`. (Assuming you cd'ed into `/var/lib/neo4j/data/`)
2. Unzip `graph.db.zip`-> `graph.db`
5. Change the ownership of `graph.db`: `sudo chown -R neo4j:nogroup /var/lib/neo4j/data/graph.db`
6. Start the Neo4J service again: `sudo service neo4j-service start`
7. Download the ontology fixtures at `https://raw.githubusercontent.com/refinery-platform/ontology-imports/master/django-fixure-stemcellcommons.json` and load the fixture via `./manage.py loaddata <PATH_TO_FIXTURE/django-fixure-stemcellcommons.json>`.
8. Import the annotations (using the -c "clear" flag): `./manage.py import_annotations -c`

Now (if there are datasets already existing within the instance) you should be able to click the `Explore` button on the dashboard and see the [Satori](http://satori.refinery-platform.org/) data visualization tool in action!

> **NOTE:** During local development you can access Neo4J's interface at `192.168.50.50:7474`, but you'll need to utilize ssh tunneling to view the Neo4J instance that exists on EC2

There is an example here of how to achieve this with Neo4J:
[Ssh tunnel into remote tool's interface](https://github.com/parklab/refinery-platform/wiki/Ssh-tunnel-into-remote-tool's-interfaces)

---

### Helpful commands (i.e. Cypher queries):

in the Neo4J interface there is an input field at the top where you can run some helpful Cypher queries:

- `MATCH (o:Ontology) RETURN o;` Tells you what ontologies have been imported into Neo4J (not Refinery!)
- `MATCH (o:Ontology) RETURN o.uri;` Returns the URI of all available ontologies in Neo4J
- `MATCH (u:User {name:<USER_NAME>})-[]-(ds) RETURN u, ds;` Returns the user with user name <USER_NAME> and all data sets that the user has read access to.
- `MATCH (ds:DataSet {id:<DATASET_DB_ID>})-[]-(t) RETURN ds, t;` Returns the data set with the database ID <DATASET_DB_ID> and all ontology terms that have been used for annotation.
- `MATCH (as:AnnotationSetsUsername) RETURN as;` Returns the annotation of the user _Username_. Note that Neo4J always capitalizes user names, hence user with the user name _username_, _uSeEnAmE_, or _USERNAME_ are all treaty as one user with an annotation set called _AnnotationSetsUsername_. If this returns nothing the exploration won't work.