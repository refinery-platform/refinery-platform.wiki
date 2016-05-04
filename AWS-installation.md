## Quick start
Configure the following prerequisites in your AWS account:
- EC2 key pair named `id_rsa`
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

If you use an Elastic IP then you can create a DNS (A) record to give the stack a proper name (eg, drj.genometranslationcommons.org).

The configuration of the stack is recorded in a single JSON file and this is stored in an S3 bucket;
a fresh S3 object is created to store the configuration and its location is output.

## Summary

The overall process is:
- Fetch Refinery software and dependencies
- Configure Amazon AWS account
- Generate AWS CloudFormation template (using `cfn-pyplates`)
- Create CloudFormation stack

## AWS account requirements

You will need to already have an AWS account, and know a bit about how to use it:
- how to add an EC2 key pair to the account
- how to find and configure the default security group to allow HTTP connection
- how to create an IAM account with its own Access Key ID and Secret Access Key
- how to configure an RDS instance

## AWS Tags

The resources are tagged, using tags that are in YAML files in the `aws-tags` directory. All the YAML files in this directory are used for tags. You can add more YAML files into the `aws-tags` directory to add your own tags.

## JSON file and application stack

The name of the stack is `_refinery-volume-YYYYMMDDTMMHH_`. When it's created you will need its' volume ID. Available in either the stack's output, or in the EC2 volumes list.
(If the RDS name is not `rds-refinery` or the RDS super user password is not `mypassword` then you can also put YAML entries for those in your `50local.yaml` file)
The name of the stack is `_refinery-web-YYYYMMDDTHHMM_`.

The steps for creating the volume-stack and the web-stack create intermediate CloudFormation JSON files. These are available in `volume.json` and `web.json` if you want to inspect them. These JSON files are passed to the AWS CLI CloudFormation `aws cloudformation create-stack` command in order to create the stack.

## Stopping or Deleting a stack

Stacks aren't really stopped, they're deleted.
You can either use the AWS Web Console (click the cube in top left, then "Cloud Formation"), or the command line tools:

```shell
aws cloudformation delete-stack --stack-name StackNameHere
```
(`aws cloudformation describe-stacks` will show all the stacks in the AWS account)