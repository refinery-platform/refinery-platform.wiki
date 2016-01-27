> This guide describes how to import an OWL ontology into Refinery (i.e. Neo4J) and link currently imported datasets to its annotation terms.

# General procedure

1. Import the ontology of your needs using `./manage.py import_ontology`.
2. (Re-) Import annotations using `./manage.py import_annotations`.

For details regarding the two steps see below.

# Task description

#### Import ontology into Neo4J

**Tip:** Importing ontologies can consume lots of memory due to logical consistency checks before the actual import. Hence it is important to have as much free memory as possible. In order to reduce the current memory load it can be useful to shut down supervisor via `supervisorctl shutdown` Celery and Runserver are not needed for the import.

```bash
Usage: ./manage.py import_ontology [options]

Imports an OWL ontology into Neo4J using the Owl2neo4J converter
    from https://github.com/flekschas/owl2neo4j.
    

Options:
  -v VERBOSITY, --verbosity=VERBOSITY
                        Verbosity level; 0=minimal output, 1=normal output,
                        2=verbose output, 3=very verbose output
  --settings=SETTINGS   The Python path to a settings module, e.g.
                        "myproject.settings.main". If this isn't provided, the
                        DJANGO_SETTINGS_MODULE environment variable will be
                        used.
  --pythonpath=PYTHONPATH
                        A directory to add to the Python path, e.g.
                        "/home/djangoprojects/myproject".
  --traceback           Print traceback on exception
  -o ONTOLOGY_FILE, --ontology=ONTOLOGY_FILE
                        OWL ontology file, e.g. /vagrant/transfer/GO.owl
  -n ONTOLOGY_NAME, --name=ONTOLOGY_NAME
                        Ontology full name, e.g. Gene Ontology
  -a ONTOLOGY_ABBR, --abbreviation=ONTOLOGY_ABBR
                        Ontology abbreviation or prefix, e.g. GO
  --eqp=EQP             Existencial quantification property, e.g.
                        http://purl.obolibrary.org/obo/RO_0002202
  --version             show program's version number and exit
  -h, --help            show this help message and exit
```

**Example**:

```bash
./manage.py import_ontology -o /vagrant/transfer/PIZZA.owl -a PO -n "Pizza Ontology"
```

Detailed descriptions of the different options can be found in the [OWL2Neo4J's wiki][wiki].

**Verbosity levels**:

0. No output at all
1. Normal output including some output from `owl2neo4j`
2. Verbose output from `owl2neo4j`

#### Add datasets annotation to Neo4J

```bash
Usage: ./manage.py import_annotations [options] 

Annotate available ontology terms with datasets.
    

Options:
  -v VERBOSITY, --verbosity=VERBOSITY
                        Verbosity level; 0=minimal output, 1=normal output,
                        2=verbose output, 3=very verbose output
  --settings=SETTINGS   The Python path to a settings module, e.g.
                        "myproject.settings.main". If this isn't provided, the
                        DJANGO_SETTINGS_MODULE environment variable will be
                        used.
  --pythonpath=PYTHONPATH
                        A directory to add to the Python path, e.g.
                        "/home/djangoprojects/myproject".
  --traceback           Print traceback on exception
  --version             show program's version number and exit
  -h, --help            show this help message and exit
```

**Example**:

```bash
./manage.py import_annotations
```

[wiki]: https://github.com/flekschas/owl2neo4j/wiki/Running-OWL2Neo4J