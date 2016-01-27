### Use cases

#### Development stack
* create from scratch
* create using existing persistent storage
* deploy new code and database schema
* terminate the whole stack
* terminate everything except persistent storage
* create AMI(s) to avoid potential delays and errors during provisioning
* create the stack using the AMI(s)
* provision CloudMan with tools, workflows and reference data

#### Staging stack
* same as development stack
* ability to use a copy of production data

#### Production stack
* same as development stack
* ability to roll back deployment (code and database schema)