## Quick start
[Install the AWS CLI as per AWS instructions](http://docs.aws.amazon.com/cli/latest/userguide/installing.html). Configure the AWS CLI with the Access Key ID, the Secret Access Key for the IAM account that you are going to use to deploy Refinery (enter `us-east-1` for the region):
```shell
$ aws configure
```

Install [Terraform](https://www.terraform.io) v0.11, for example:
```shell
$ brew install terraform
```

Download Refinery code:
```shell
$ git clone git@github.com:parklab/refinery-platform.git
```

Create a Python 2.7 virtual environment (optional but recommended, assumes `virtualenvwrapper` is installed):
```bash
$ cd refinery-platform/deployment
$ mkvirtualenv -a $(pwd) refinery-deployment
```

Install deployment tools (assumes header files for Python are installed):
```bash
$ pip install -r deployment/requirements.txt
```

Create `deployment/terraform/live/terraform.tfvars` and configure the site name, for example:
```HCL
site_domain = "www.example.org"
``` 

Create S3 bucket to store Terraform config and initialize Terraform:
```shell
$ aws s3 mb s3://<terraform-bucket-name> --region us-east-1
$ cd deployment/terraform/live
$ terraform init -upgrade -backend-config="bucket=<terraform-bucket-name>" -backend-config="region=us-east-1"
```

Create site infrastructure (note that you will incur AWS charges even if you have free tier available):
```shell
$ terraform apply
```

Set up a CNAME or AWS Alias record for the `site_domain` with the host name of the Elastic Load Balancer.

Once the site is fully provisioned (35-45 minutes) open `site_domain` in your web browser.

## Production deployment
Configure the following prerequisites in your AWS account:
- EC2 key pair for SSH access to the app server instance
- admin e-mail address (for example, `refinery-admin@example.org`) that is verified with [SES](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/Welcome.html). AWS has [instructions for verifying e-mail addresses](http://docs.aws.amazon.com/ses/latest/DeveloperGuide/verify-email-addresses.html). This e-mail address will appear in the `From:` field of emails that Refinery sends out, and so will need to be verified with SES.
- [move your account out of the SES sandbox](http://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html) in order to be able to send email notification from the app server instance
- install [jq](https://stedolan.github.io/jq/) v1.6 or higher (optional)

Obtain a TLS certificate for the hostname you will be using for `site_domain` in `terraform.tfvars` and add it to the AWS Certificate Manager.

Obtain and configure [Google reCAPTCHA v2](https://github.com/refinery-platform/refinery-platform/wiki/Google-reCAPTCHA-v2)

### Configuration

Follow the [Terraform instructions](https://github.com/refinery-platform/refinery-platform/tree/develop/deployment/terraform#terraform) for creating the portions of our infrastructure currently handled there. These instructions will also guide you in generating the `config.yaml` (from the `config.yaml.erb` template) which is necessary to continue with the [CloudFormation](https://aws.amazon.com/cloudformation/) portion of our infrastructure deployment. 

The `ADMIN`, `DEFAULT_FROM_EMAIL`, and `SERVER_EMAIL` entries should be an e-mail address that the AWS account is allowed to send e-mail from:
```yaml
ADMIN: "refinery-registration@example.org"
DEFAULT_FROM_EMAIL: "refinery-registration@example.org"
SERVER_EMAIL: "refinery-registration@example.org"
```

#### Tagging ####
Tags can be used for anything, but are often used for separate billing cost-centers.
Copy `aws-config/tags.yaml.template` to `aws-config/tags.yaml`. Make sure to provide values for all the keys or remove entries that are not applicable for your environment.

Tags and values for Refinery Platform and Stem Cell Commons projects' internal use:
```
department: {dbmi,hsph}
environment: {dev,test,prod}
project: {scc,higlass,satori,...}
product: {refinery,cloudman}
subproduct: platform
```

### Launching
Follow the instructions [here](https://github.com/refinery-platform/refinery-platform/wiki/Terraform) to create the terraform-specific AWS assets needed for a cloud deployment. Currently, some of these outputs need to be passed along to CloudFormation (`config.yaml`) which can be done manually after running `terraform apply` or with an [`erb` template approach](https://github.com/refinery-platform/refinery-platform/blob/develop/deployment/terraform/README.md) automatically

Create the main app stack; in `deployment` directory:
```shell
$ python stack.py create
```

If you have multiple stacks in the same AWS account, it will be useful to note how you can refer to this stack again (for example, to delete it).
Each stack has a unique and very long identifier, which is output by the `create-stack` command;
each stack has a unique name which you chose earlier and set `STACK_NAME` to (`python stack.py name` will extract this name from the config file and show you).

Create a Route 53 record using the `SITE_URL` from `config.yaml` to point to the ELB DNS name:
* Type: `A - IPv4 address`
* Alias: `Yes`
* Alias Target: `<ELB load balancer name>`
* Routing Policy: `Simple`
* Evaluate Target Health: `No`

## Deleting a Stack

`aws cloudformation describe-stacks` will show all the stacks in the AWS account

Note: as a temp workaround, you should stop EC2 instance before deleting the stack to [avoid errors and potential data loss](https://github.com/refinery-platform/refinery-platform/issues/1722)

```shell
$ aws cloudformation delete-stack --stack-name StackNameHere
```

The `DeletionPolicy` applied to the stack means that before the RDS and the data volume EBS are destroyed, snapshots are taken.
__These snapshots persist forever and will be charged to your AWS bill.__
There are limits to the number of manual (RDS) snapshots an account can have, and these snapshots are counted as manual.
If you reach this limit you will not be able to fully delete the stack; delete some snapshots and you should be able to proceed.

The `{STACK_NAME}-log` and `{STACK_NAME}-media` buckets will retained and should be deleted manually before re-launching the storage stack.

If you do not need the data then you do not need the snapshots and you should delete them to avoid being billed for them.

To snapshot from the CLI (deliberate syntax error because you must supply the snapshot identifier):
```
aws rds create-db-snapshot --db-instance-identifier rds-refinery --db-snapshot-identifier
```

(there are similar commands for snapshotting an EBS, but the only time I (@drj) did it, I used the Web UI)

Delete Terraform stack; in `deployment/terraform/live` directory:
```shell
$ terraform workspace select <workspace-name>
$ terraform destroy
```
The last command above will show an error message about deleting `module.object_storage.aws_s3_bucket.media_files`. This is a safeguard against deleting the data file bucket by accident. If this is actually what you intend to do then empty the media files bucket and run:
```shell
$ terraform destroy
```

Optionally remove the workspace (if no longer needed):
```shell
$ terraform workspace delete <workspace-name>
```
See [Terraform wiki page](https://github.com/refinery-platform/refinery-platform/wiki/Terraform) for more details.

## Updating the stack
1. Copy [`fabricrc.sample`](https://github.com/parklab/refinery-platform/blob/develop/fabricrc.sample) to your `$HOME` dir on the [host where you've configured your deployment environment](https://github.com/parklab/refinery-platform#configure-deployment-environment-on-the-host); set `test_branch` to the actual release branch (for example: `release-1.3.0`).
1. Obtain Refinery EC2 test instance public IP and assign it to `test_host` (and so on for other hosts if necessary).
1. Run `fab test update` to update the `test_host` (from `refinery-deployment` virtual environment).

_Notes_:
* database migrations will be applied if necessary
* UI code will be rebuilt
* relevant services will be restarted
* see [`fabfile.py`](https://github.com/parklab/refinery-platform/blob/develop/fabfile.py) for details
* system configuration changes *will not* be applied

To update system and/or CloudFormation configuration it is necessary to delete and re-create the stack (make sure to check out the correct code commit before running the `make web-stack` command).

## Tips and operational guidelines
* Make sure to apply tags to resources for corresponding projects, environments, products and subproducts (don't just use the default tags)
* Prod stack should be the only one running continuously
* Test stack should be up during release testing only
* Dev stacks should not exist for more than a day
* Terminate unused Galaxy clusters and worker nodes (the most expensive resource)
* Cleanup unused EBS and RDS snapshots

## Troubleshooting
* Output of deployment scripts (Bash and Puppet) is stored in `/var/log/cloud-init-output.log`
* Puppet manifest can be (re-)applied by running: `sudo /usr/bin/puppet apply --modulepath=/srv/refinery-platform/deployment/modules /srv/refinery-platform/deployment/manifests/aws.pp`
* Check that your AWS credentials are configured properly: `aws ec2 describe-regions`
