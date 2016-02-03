## Deployment

There are a number of different use cases that will be supported for deploying to Amazon AWS (for development, staging, demonstration, supported production). Those use cases and configurations are described in more detail in the [[AWS use cases]] document.


### Components and dependencies

#### Refinery Platform
 * Django application (EC2)
 * PostgreSQL (RDS)
 * Persistent storage (EBS and S3)
 * RabbitMQ (EC2 or SQS)
 * Celery worker nodes (EC2)
 * Solr (EC2 or Elasticsearch)
 * Memcached (EC2 or ElastiCache)
 * Neo4j (EC2 or GrapheneDB)
 * Mail server (SES)

#### Galaxy CloudMan
 * Web application (EC2)
 * Worker nodes (EC2)
 * PostgreSQL (EC2)
 * Persistent storage (EBS)

### Directory structure
Instance storage:
```https://en.wikipedia.org/wiki/Betteridge's_law_of_headlines
/srv/refinery-platform [current]
/srv/static [todo]
```
EBS volume:
```
/data/media [in progress]
/data/import [in progress]
/data/isa-tab [in progress]
```
