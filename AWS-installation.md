# Deployment on Amazon AWS

## Summary

The overall process is:

- Fetch Refinery software and dependencies
- Configure Amazon AWS account
- Generate AWS CloudFormation template (using `cfn-pyplates`)
- Create CloudFormation stack

## Software

Clone the code and install the deployment tools:
```shell
git clone git@github.com:parklab/refinery-platform.git
pip install -r refinery-platform/deployment/requirements.txt
```

## AWS account requirements

General AWS background: You will need to already have an AWS account, and know a bit about how to use it: You will need to know how to add an EC2 key pair to the account; how to find and configure the default security group to allow HTTP connection; how to create an IAM account with its own Access Key ID and Secret Access Key; how to configure an RDS instance.

- (The above `pip install` will install the AWS CLI tools)
- You should configure (`aws configure`) the AWS CLI with the
  Access Key ID and the Secret Access Key for the IAM account that
  you are going to use to create the stack.
- The AWS account must have an EC2 key pair with KeyName `id_rsa`
  (this is for SSH; to SSH in, you will need the corresponding
  private key).
- SSH access only works if the default security group allows
  inbound access on port 22 (the SSH port).
- HTTP access only works if the default security group allows
  inbound access on port 80.
- An IAM role called "refinery-web" must already exist and it must
  grant readonly access to the RDS API. (technically it is an
  instance-profile that is used, but creating a role also creates
  an instance-profile).
- A named RDS (PostgreSQL) must exist in the account. A script for creating an RDS is in the [[AWS RDS]] document.
- An unused EBS volume must exist and you must know its volume ID.

## AWS Tags

The resources are tagged, using tags that are in YAML files in the `aws-tags` directory. All the YAML files in this directory are used for tags. You can add more YAML files into the `aws-tags` directory to add your own tags.

## Generate JSON file and start stack:


```
cd refinery-platform/deployment
make volume-stack
```

This will create an EBS volume (using a stack name of _refinery-volume-YYYYMMDDTMMHH_. When it's created you will need its' volume ID. Available in either the stack's output, or in the EC2 volumes list.

In the `aws-config` directory, create a file called `50local.yaml` and put the following content in it, using the Volume ID of the EBS:

```
VOLUME: volume-id
```

(If the RDS name is not `rds-refinery` or the RDS super user password is not `mypassword` then you can also put YAML entried for those in your `50local.yaml` file)

The command

```
make web-stack
```

will create the stack for the web server. It takes maybe 15 minutes for the server to become available.

This creates a stack with a new name every time.
The name of the stack is _refinery-web-YYYYMMDDTHHMM_.

The steps for creating the volume-stack and the web-stack create intermediate CloudFormation JSON files. These are available in `volume.json` and `web.json` if you want to inspect them. These JSON files are passed to the AWS CLI CloudFormation `aws cloudformation create-stack` command in order to create the stack.


## Where is it?

At the moment, you have to find out the IP address of the EC2 instance that the stack creates (use the EC2 panel of the AWS web console), then user a web browser to connect to that IP address.

## Stopping or Deleting a stack

Stacks aren't really stopped, they're deleted.
You can either
use the AWS Web Console
(click the cube in top left, then "Cloud Formation"),
or the command line tools:

```
aws cloudformation delete-stack --stack-name StackNameHere
```

(`aws cloudformation describe-stacks` will show all the stacks
in the AWS account)
