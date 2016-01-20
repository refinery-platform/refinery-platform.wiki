## Deployment requirements

### Components and dependencies
* Refinery Platform:
 * Django application (EC2)
 * PostgreSQL (RDS)
 * Persistent storage (EBS and S3)
 * RabbitMQ (EC2 or SQS)
 * Celery worker nodes (EC2 or Lambda)
 * Solr (EC2 or Elasticsearch)
 * Memcached (EC2 or ElastiCache)
 * Neo4j (EC2 or GrapheneDB)
 * Mail server (EC2 or SES)
* Galaxy CloudMan:
 * Web application (EC2)
 * Worker nodes (EC2)
 * PostgreSQL (EC2)
 * Persistent storage (EBS)

### Use cases

#### Development stack
* create from scratch
* create using existing persistent storage (RDS/EBS/S3)
* deploy new code and database schema
* terminate the whole stack
* terminate everything except persistent storage (RDS/EBS/S3)
* provision CloudMan with tools, workflows and reference data

#### Staging stack
* same as development stack
* ability to use a copy of production data

#### Production stack
* same as development environment
* ability to roll back deployment (code and database schema)
