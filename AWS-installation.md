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
- A named RDS (PostgreSQL) must exist in the account. There must be a PostgreSQL superuser account called `root`, and you must know its password (the default assumed by these scripts is `mypassword`, so if you choose that, then you won't need to specify it again). Hints on setting up a suitable RDS for testing are in thie [[AWS RDS]] document.

## Generate JSON file and start stack:

A CloudFormation stack is
described by a JSON file
(`deploy.json` below) and
created with the AWS CLI command
`aws cloudformation create-stack`.
In our case we generate the JSON
from a Python description using `cfn-pyplates`.

You should have the name of your RDS in hand.
I use `rds-refinery` below.
If the RDS root account has a password
that isn't `mypassword`,
then you will need to add the `RDSSuperuserPassword` parameter.

**on branch drj11/ebs** this is different: run `make web.json` to create the CloudFormation file.

```shell
cd refinery-platform/deployment
cfn_py_generate web_cfn.py web.json
aws cloudformation create-stack --stack-name test-$(date +%Y%m%dT%H%M) --template-body file://web.json --parameters 'ParameterKey=RDSName,ParameterValue=rds-refinery'
```

Running `cfn_py_generate` is instantaneous (< 1 second); running `create-stack` is also essentially instantaneous, but the server that it creates and configures won't be available for about 15 minutes.

This creates a stack with a new name every time.
The name of the stack is _test-YYYYMMDDTHHMM_.

If you want to use a different name,
change the value after the `--stack-name` option.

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
