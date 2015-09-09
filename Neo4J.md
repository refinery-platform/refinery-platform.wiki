1. [Data model](#data-model)
  1. [Web Interface](#web-interface)
2. [Data model](#data-model)
  1. [Ontology](#ontology)
  2. [Dataset Annotations](#dataset-annotations)
  3. [ACL and Permissions](#acl-and-permissions)

---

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

### Dataset Annotations

**(DataSet)**: Representing a Refinery dataset and has a unique `uuid` property to hold Refinery's dataset uuid.

### ACL and Permissions

**(User)**: Representing a Refinery user. Each _(User)_ has a unique `id` to hold Refinery's user ID and a `name` holding the user's name. The latter is just for convenience and to make the graph more accessible to humans.

**[readAccess]**: Defines that a _(User)_ has read access to a _(DataSet)_

[owl2neo4j]: https://github.com/flekschas/owl2neo4j/wiki/How-is-OWL-translated-into-a-labeled-property-graph