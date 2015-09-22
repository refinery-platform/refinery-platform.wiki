1. [Data model](#data-model)
  1. [Web Interface](#web-interface)
2. [Data model](#data-model)
  1. [Ontology](#ontology)
  2. [Dataset Annotations](#dataset-annotations)
  3. [ACL and Permissions](#acl-and-permissions)
  4. [Constraints and Indices](#constraints-and-indices)

---

> If you are looking for a guide about how to import ontologies please see here:
> [Importing ontologies and annotations into Neo4J][import]

# General

### Web Interface

Neo4J's web interface is accessible at http://192.168.50.50:7474.

# Data model

The following paragraphs describe the current data model implemented in Neo4J. By convention we use Cypher syntax to describe nodes with labels as `(LabelOne:LabelTwo)` and relationships as `[relationshipType]`.

### Ontology

Ontologies are organized according to the [OWL2Neo4J][owl2neo4j] converter. Thus we have a set of nodes and relationship, representing classes and their properties, plus some meta data nodes.

**(Class)**: Representing OWL classes. Each _(Class)_ hold a unique `uri` property, a indexed `name` property and additionally a `rdfs:label` property if an English label is available.

**(Ontology)**: Representing an OWL ontology. Used for storing meta data such as import date, version or download location.

**[rdfs:subClassOf]**: Defines class hierarchy.

Future:

**(Relationship)**: Representing an OWL object property, i.e. relationship between two classes. Used for storing meta data such as definitions.

**(Property)**: Representing an OWL data property, represented as a key-value property of the class in Neo4J. Used for storing meta data such as definitions.

### Dataset Annotations

**(DataSet)**: Representing a Refinery dataset and has a unique `uuid` property to hold Refinery's dataset uuid.

### ACL and Permissions

**(User)**: Representing a Refinery user. Each _(User)_ has a unique `id` to hold Refinery's user ID and a `name` holding the user's name. The latter is just for convenience and to make the graph more accessible to humans.

**[readAccess]**: Defines that a _(User)_ has read access to a _(DataSet)_

The reason for directly modelling _(User)_ instead of simply labelling datasets is because this keeps the number of database hits in Neo4J low. As described on [Graphaware][graphaware] (and on [Stackoverflow][stackoverflow]) Neo4J is very efficient at following nodes first relationships. Comparing the performance, i.e. number of database accesses, between a query relationship based and a label based query yield that the relationship query only needs about 10% of database hits compared to the label based query. Below is description how to rerun the assessment.

Data: Data was generated using [Neogen][neogen] and the following Cypher code.

```
(c:TClass {uri: {randomNumber: [6]}} *300)-[:subClassOf *n..n]->(c)
(ds:TDataSet {id: {randomNumber: [6]}} *15)-[:annotatedWith *n..n]->(c)
(p:TPerson {name: firstName} *5)-[:readAccess *n..n]->(ds)
```

Relationship-based query:

```
PROFILE MATCH (parent:TClass)<-[:subClassOf]-(child), (p:TPerson {name:'Leo'}) OPTIONAL MATCH (ds:TDataSet)-[:annotatedWith]->(child), (ds)-[:readAccess]-(p) RETURN COUNT(child);
```
 

Label-based query: (Make sure to label the datasets for _leo_ (or any other fake user) first.)

```
PROFILE MATCH (parent:TClass)<-[:subClassOf]-(child) OPTIONAL MATCH (ds:TDataSet:Leo)-[:annotatedWith]->(child) RETURN COUNT(child);
```

### Constraints and Indices

The following constraints are applied to Neo4J to keep the data consistent. Note that an index is automatically created for every _unique_ contraint.

```
CREATE CONSTRAINT ON (n:Class) ASSERT n.uri IS UNIQUE;

CREATE CONSTRAINT ON (n:Ontology) ASSERT n.uri IS UNIQUE;
CREATE CONSTRAINT ON (n:Ontology) ASSERT n.name IS UNIQUE;

CREATE CONSTRAINT ON (n:DataSet) ASSERT n.uuid IS UNIQUE;

CREATE CONSTRAINT ON (n:User) ASSERT n.id IS UNIQUE;

CREATE INDEX ON :Class(name);
```

Future:

```
CREATE CONSTRAINT ON (n:Relationship) ASSERT n.uri IS UNIQUE;
CREATE CONSTRAINT ON (n:Relationship) ASSERT n.name IS UNIQUE;

CREATE CONSTRAINT ON (n:Property) ASSERT n.uri IS UNIQUE;
CREATE CONSTRAINT ON (n:Property) ASSERT n.name IS UNIQUE;
```

[graphaware]: http://graphaware.com/neo4j/2015/01/16/neo4j-graph-model-design-labels-versus-indexed-properties.html
[import]: https://github.com/parklab/refinery-platform/wiki/Importing-ontologies-and-annotations
[neogen]: https://github.com/neoxygen/neo4j-neogen/tree/0.5.9
[owl2neo4j]: https://github.com/flekschas/owl2neo4j/wiki/How-is-OWL-translated-into-a-labeled-property-graph
[stackoverflow]: https://stackoverflow.com/questions/27956367/neo4j-label-vs-indexed-property/27968326