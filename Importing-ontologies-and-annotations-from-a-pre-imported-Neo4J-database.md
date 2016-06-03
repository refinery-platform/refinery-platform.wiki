##Why is this technique useful?

- Some of the [ontology imports](https://github.com/refinery-platform/ontology-imports), when done manually, are memory hogs and require at least 8G to successfully import. This is troublesome on our EC2 instances since they are normally configured with 4G and upping this value just for the means of importing ontologies is a hassle. When we are importing from a pre-imported Neo4J database this issue does not arise.

- Manually importing ontologies/annotations can take a very long time (hours). Using the pre-imported Neo4J DB is super speedy 🏃.

##Steps to install:

1. Log into the EC2 instance.
2. Download the Neo4J DB backup located in our `data.cloud.refinery-platform.org` S3 bucket: `data.cloud.refinery-platform.org/data/stem-cell-commons/neo4J/2015/graph.db.zip` to `/var/lib/neo4j/data/`.
3. Stop the Neo4J service: `sudo service neo4j-service stop`.
4. Remove the current (empty) database. `rm -rf graph.db`. (Assuming you cd'ed into `/var/lib/neo4j/data/`)
2. Unzip `graph.db.zip`-> `graph.db`
5. Change the ownership of `graph.db`: `sudo chown -R neo4j:nogroup /var/lib/neo4j/data/graph.db`
6. Start the Neo4J service again: `sudo service neo4j-service start`
7. Import the annotations (using the -c "clear" flag): `./manage.py import_annotations -c`

Now (if there are datasets already existing within the instance) you should be able to click the `Explore` button on the dashboard and see the [Satori](http://satori.refinery-platform.org/) data visualization tool in action!

> **NOTE:** During local development you can access Neo4J's interface at `192.168.50.50:7474`, but you'll need to utilize ssh tunneling to view the Neo4J instance that exists on EC2

There is an example here of how to achieve this with Neo4J:
[Ssh tunnel into remote tool's interface](https://github.com/parklab/refinery-platform/wiki/Ssh-tunnel-into-remote-tool's-interfaces)

---

###Helpful commands:

in the Neo4J interface there is an input field at the top where you can run some helpful commands:

- `MATCH (n:Ontology) RETURN n;` Tells you what ontologies have been imported

> **NOTE:** Scott is not entirely sure what the commands below do, but Fritz definitely does!
- `MATCH (n:Ontology) RETURN n.uri;`
- `MERGE (u:User {id:{user_id}, name:{user_name}})`
- `MATCH (u:User {name:{user_name}})-[]-(o) RETURN u, o;`
- `MATCH (ds:DataSet {id:{dataset_id}})-[]-(o) RETURN ds, o;`
- `MATCH (ds:AnnotationSetsFritz) RETURN ds;`