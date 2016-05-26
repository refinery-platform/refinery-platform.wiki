Why is this useful?

- Some of the ontology imports, when done manually, are memory hoggers and require at least 8G of ram to successfully import. This is troublesome on our EC2 instances on AWS since they are normally configured with 4G. Whereas when we are importing from a pre-imported Neo4J database this issue does not arise.