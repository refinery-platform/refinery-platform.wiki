## Quick start
Configure the following prerequisites in your AWS account:
- EC2 key pair (by default named `id_rsa`)
- Inbound access on ports 80 and 22 for the default security group
- an admin e-mail address (for example, `refinery-registration@your-domain.org`) that is verified with SES. AWS has [instructions for verifying e-mail addresses](http://docs.aws.amazon.com/ses/latest/DeveloperGuide/verify-email-addresses.html)
- (in order to send registration emails) [move your account out of the SES sandbox](http://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html)

Clone the code:
```shell
git clone git@github.com:parklab/refinery-platform.git
cd refinery-platform/deployment
```
Install the deployment tools:
```shell
pip install -r requirements.txt
```
[Install the AWS CLI as per AWS instructions](http://docs.aws.amazon.com/cli/latest/userguide/installing.html). Configure the AWS CLI with the Access Key ID, the Secret Access Key for the IAM account that you are going to use to create the stack (enter `us-east-1` for the region):
```shell
aws configure
```

Check that you're AWS credentials are configured properly.
Try running the command:

```
aws ec2 describe-regions
```## Quick start
Configure the following prerequisites in your AWS account:
- EC2 key pair (by default named `id_rsa`)
- Inbound access on ports 80 and 22 for the default security group
- an admin e-mail address (for example, `refinery-registration@your-domain.org`) that is verified with SES. AWS has [instructions for verifying e-mail addresses](http://docs.aws.amazon.com/ses/latest/DeveloperGuide/verify-email-addresses.html)
- (in order to send registration emails) [move your account out of the SES sandbox](http://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html)

Clone the code:
```shell
git clone git@github.com:parklab/refinery-platform.git
cd refinery-platform/deployment
```
Install the deployment tools:
```shell
pip install -r requirements.txt
```
[Install the AWS CLI as per AWS instructions](http://docs.aws.amazon.com/cli/latest/userguide/installing.html). Configure the AWS CLI with the Access Key ID, the Secret Access Key for the IAM account that you are going to use to create the stack (enter `us-east-1` for the region):
```shell
aws configure
```

Check that you're AWS credentials are configured properly.
Try running the command:

```
aws ec2 describe-regions
```

you should see JSON output that describes the available regions.

In the `aws-config` directory, create a file called `50local.yaml` (you can use the `50local.yaml.template` as a template if you like).
You will need entries for `ADMIN`, `DEFAULT_FROM_EMAIL`, and `SERVER_EMAIL`.

If you have existing RDS and EBS snapshots (from a previous launch of the refinery stack) then you can add entries for `RDS_SNAPSHOT` and `DATA_SNAPSHOT`.
If those entries are not supplied, then an RDS and an EBS will be created from scratch.

It is highly recommended that you pick a password for the Django admin user (the default one is very easy to guess); you can run `bin/random-password` which will generate one and write it to the config file `aws-config/90generated-password.yaml`, or you can add an `ADMIN_PASSWORD` entry to the `50local.yaml` you are creating.

The `ADMIN`, `DEFAULT_FROM_EMAIL`, and `SERVER_EMAIL` entries should be an e-mail address that the AWS account is allowed to send e-mail from:

```yaml
ADMIN: "refinery-registration@example.org"
DEFAULT_FROM_EMAIL: "refinery-registration@example.org"
SERVER_EMAIL: "refinery-registration@example.org"
```

(if the AWS account is not allowed to send e-mail then the server will start but actions that involve e-mail, like user registration, will fail. To fix this you will need to verify your e-mail address with SES, and move your account out of the SES sandbox)

Launch the stack:
```shell
make web-stack
```

If you have multiple stacks in the same AWS account, it will be useful to note how you can refer to this stack again (for example, to delete it).
Each stack has a unique and very long identifier, which is output by the `create-stack` command;
each stack has a unique name which is `refinery-web-ISO8601DATETIME`;
the stack can be tagged (this isn't done automatically yet).

The stack generally will not have a predictable or stable IP address.

You can, by hand, give your instance a stable IP address by creating an Elastic IP (AWS EC2 web console) and attaching it to the EC2 instance when the instance is up.
Otherwise, you have to find out the IP address of the EC2 instance that the stack creates (use the EC2 panel of the AWS web console), then use a web browser to connect to that IP address.

If you use an Elastic IP then you can create a DNS (A) record to give the stack a proper name (eg, myinstance.example.org).

The configuration of the stack is recorded in a single JSON file and this is stored in an S3 bucket;
a fresh S3 object is created to store the configuration and its location is output.

## AWS Tags

Tags can be used for anything, but are often used for separate billing cost-centers.

The resources are tagged, using tags that are in YAML files in the `aws-tags` directory. All the YAML files in this directory are used for tags. You can add more YAML files into the `aws-tags` directory to add your own tags.

## JSON file and application stack

The name of the stack that is created is `_refinery-web-YYYYMMDDTMMHH_`.

The steps for creating the stack create intermediate CloudFormation JSON files.
This are available in `web.json` if you want to inspect them.
This JSON files are passed to the AWS CLI CloudFormation `aws cloudformation create-stack` command in
order to create the stack.

## Stopping or Deleting a Stack

Deleting a stack will still consume AWS resources because of the way we have configured the stack (see below).

Stacks aren't really stopped, they're deleted.
You can either use the AWS Web Console (click the cube in top left, then "Cloud Formation"), or the command line tools:

```shell
aws cloudformation delete-stack --stack-name StackNameHere
```
(`aws cloudformation describe-stacks` will show all the stacks in the AWS account)

The `DeletionPolicy` applied to the stack means that before the RDS and the data volume EBS are destroyed, snapshots are taken.
__These snapshots persist forever and will be charged to your AWS bill.__

These snapshots can be used to "reanimate" the stack with the data in the same state that it was when the stack was destroyed.
To do that, supply the `RDS_SNAPSHOT` and `DATA_SNAPSHOT` identifiers in the `aws-config/` files (mentioned in the quick start above).
The RDS snapshot and EBS snapshot are taken automatically by the cloudformation system and
not given very helpful names.
Hopefully you can work out which ones you need from the snapshot section of the RDS and EC2 Web panels
(they should be tagged).

If you do not need the data then you do not need the snapshots and you should delete them to avoid being billed for them.

If you used the previous iteration of the cloudformation stack system for refinery, then you will have a separate EBS volume and RDS instance.
You can snapshot those and then supply the snapshot ids (as `RDS_SNAPSHOT` and `DATA_SNAPSHOT`).

To snapshot from the CLI (deliberate syntax error because you must supply the snapshot identifier):

```
aws rds create-db-snapshot --db-instance-identifier rds-refinery --db-snapshot-identifier
```

(there are similar commands for snapshotting an EBS, but the only time I (drj) did it, I used the Web UI)

## Troubleshooting
* Output of deployment scripts (Bash and Puppet) is stored in `/var/log/cloud-init-output.log`
* Puppet manifest can be (re-)applied by running: `sudo /usr/bin/puppet apply --modulepath=/srv/refinery-platform/deployment/modules /srv/refinery-platform/deployment/manifests/aws.pp`


you should see JSON output that describes the available regions.

In the `aws-config` directory, create a file called `50local.yaml` (you can use the `50local.yaml.template` as a template if you like).
You will need entries for `ADMIN`, `DEFAULT_FROM_EMAIL`, and `SERVER_EMAIL`.

If you have existing RDS and EBS snapshots (from a previous launch of the refinery stack) then you can add entries for `RDS_SNAPSHOT` and `DATA_SNAPSHOT`.
If those entries are not supplied, then an RDS and an EBS will be created from scratch.

It is highly recommended that you pick a password for the Django admin user (the default one is very easy to guess); you can run `bin/random-password` which will generate one and write it to the config file `aws-config/90generated-password.yaml`, or you can add an `ADMIN_PASSWORD` entry to the `50local.yaml` you are creating.

The `ADMIN`, `DEFAULT_FROM_EMAIL`, and `SERVER_EMAIL` entries should be an e-mail address that the AWS account is allowed to send e-mail from:

```yaml
ADMIN: "refinery-registration@example.org"
DEFAULT_FROM_EMAIL: "refinery-registration@example.org"
SERVER_EMAIL: "refinery-registration@example.org"
```

(if the AWS account is not allowed to send e-mail then the server will start but actions that involve e-mail, like user registration, will fail. To fix this you will need to verify your e-mail address with SES, and move your account out of the SES sandbox)

Launch the stack:
```shell
make web-stack
```

If you have multiple stacks in the same AWS account, it will be useful to note how you can refer to this stack again (for example, to delete it).
Each stack has a unique and very long identifier, which is output by the `create-stack` command;
each stack has a unique name which is `refinery-web-ISO8601DATETIME`;
the stack can be tagged (this isn't done automatically yet).

The stack generally will not have a predictable or stable IP address.

You can, by hand, give your instance a stable IP address by creating an Elastic IP (AWS EC2 web console) and attaching it to the EC2 instance when the instance is up.
Otherwise, you have to find out the IP address of the EC2 instance that the stack creates (use the EC2 panel of the AWS web console), then use a web browser to connect to that IP address.

If you use an Elastic IP then you can create a DNS (A) record to give the stack a proper name (eg, myinstance.example.org).

The configuration of the stack is recorded in a single JSON file and this is stored in an S3 bucket;
a fresh S3 object is created to store the configuration and its location is output.

## AWS Tags

Tags can be used for anything, but are often used for separate billing cost-centers.

The resources are tagged, using tags that are in YAML files in the `aws-tags` directory. All the YAML files in this directory are used for tags. You can add more YAML files into the `aws-tags` directory to add your own tags.

## JSON file and application stack

The name of the stack that is created is `_refinery-web-YYYYMMDDTMMHH_`.

The steps for creating the stack create intermediate CloudFormation JSON files.
This are available in `web.json` if you want to inspect them.
This JSON files are passed to the AWS CLI CloudFormation `aws cloudformation create-stack` command in
order to create the stack.

## Stopping or Deleting a Stack

Deleting a stack will still consume AWS resources because of the way we have configured the stack (see below).

Stacks aren't really stopped, they're deleted.
You can either use the AWS Web Console (click the cube in top left, then "Cloud Formation"), or the command line tools:

```shell
aws cloudformation delete-stack --stack-name StackNameHere
```
(`aws cloudformation describe-stacks` will show all the stacks in the AWS account)

The `DeletionPolicy` applied to the stack means that before the RDS and the data volume EBS are destroyed, snapshots are taken.
__These snapshots persist forever and will be charged to your AWS bill.__

These snapshots can be used to "reanimate" the stack with the data in the same state that it was when the stack was destroyed.
To do that, supply the `RDS_SNAPSHOT` and `DATA_SNAPSHOT` identifiers in the `aws-config/` files (mentioned in the quick start above).
The RDS snapshot and EBS snapshot are taken automatically by the cloudformation system and
not given very helpful names.
It can be a little to tricky to find which ones are the right ones to use.
The stack events do contain the snapshot-id of the snapshot that is taken.
You can access the stack's events using the Web UI CloudFormation panel
(while the stack is being deleted, it appears in the usual view;
after the stack is deleted, you can still find the stack by switching the filter from `Active` to `Deleted`).



Hopefully you can work out which ones you need from the snapshot section of the RDS and EC2 Web panels
(they should be tagged).

If you do not need the data then you do not need the snapshots and you should delete them to avoid being billed for them.

If you used the previous iteration of the cloudformation stack system for refinery, then you will have a separate EBS volume and RDS instance.
You can snapshot those and then supply the snapshot ids (as `RDS_SNAPSHOT` and `DATA_SNAPSHOT`).

To snapshot from the CLI (deliberate syntax error because you must supply the snapshot identifier):

```
aws rds create-db-snapshot --db-instance-identifier rds-refinery --db-snapshot-identifier
```

(there are similar commands for snapshotting an EBS, but the only time I (drj) did it, I used the Web UI)

## Troubleshooting
* Output of deployment scripts (Bash and Puppet) is stored in `/var/log/cloud-init-output.log`
* Puppet manifest can be (re-)applied by running: `sudo /usr/bin/puppet apply --modulepath=/srv/refinery-platform/deployment/modules /srv/refinery-platform/deployment/manifests/aws.pp`
* The configuration used by the instance is stored in an S3 object; a copy of that configuration is placed in `/home/ubuntu/s3-config`
* Various other file are create in `/home/ubuntu` to record state that the instance "discovers": `rds` the RDS connection details (derived from the RDS name); `region` the AWS region (derived from CloudFormation Template); `s3-config` the configuration (mentioned above); `smtp-iam` (IAM credentials, converted from IAM User Secret Key)
