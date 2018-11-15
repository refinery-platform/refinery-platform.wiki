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
- EC2 key pair (by default named `id_rsa`)
- an admin e-mail address (for example, `refinery-registration@your-domain.org`) that is verified with [SES](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/Welcome.html). AWS has [instructions for verifying e-mail addresses](http://docs.aws.amazon.com/ses/latest/DeveloperGuide/verify-email-addresses.html). This e-mail address will appear in the `From:` field of emails that Refinery sends out, and so will need to be verified with SES.
- (in order to send registration emails) [move your account out of the SES sandbox](http://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html)
- install [jq](https://stedolan.github.io/jq/) v1.6 or higher

For production sites we recommend that you use HTTPS (TLS).
In which case you will need a domain and a TLS certificate for that domain.
Certificates can be obtained from Amazon Web Services;
they are free of charge, but the domain administrator must approve the request.
See [AWS Certificate Manager documentation](https://aws.amazon.com/certificate-manager/) for details.
Note: if you already have a TLS certificate, that's okay too.
You do not need to obtain your TLS certificate from Amazon, but it must be registered in the AWS Certificate Manager.


Check that you're AWS credentials are configured properly.
Try running the command:

```
aws ec2 describe-regions
```

you should see JSON output that describes the available regions.

### Configuration

For deployments which will have users actively registering for new accounts, the [instructions to set up Google reCAPTCHA v2](https://github.com/refinery-platform/refinery-platform/wiki/Google-reCAPTCHA-v2) should be followed. These instructions will guide you in how to acquire the necessary API keys and where to utilize them in the `config.yaml.erb` template.

Follow the [Terraform instructions](https://github.com/refinery-platform/refinery-platform/tree/develop/deployment/terraform#terraform) for creating the portions of our infrastructure currently handled there. These instructions will also guide you in generating the `config.yaml` (from the `config.yaml.erb` template) which is necessary to continue with the [CloudFormation](https://aws.amazon.com/cloudformation/) portion of our infrastructure deployment. 

If you want to reference existing RDS and EBS snapshots (from a previous launch of the refinery stack) then you can add entries for `RDS_SNAPSHOT` and `DATA_SNAPSHOT` in `config.yaml`. If those entries are not supplied, then an RDS and an EBS will be created from scratch.

You will need a password for the Django admin user; set the `ADMIN_PASSWORD` entry in `config.yaml`.
If not set, a reasonably secure password will be generated and placed in `aws-config/auto-config.yaml`.

*SSH*. There are two ways to configure SSH access to the EC2 instance.
The first is that the AWS EC2 key-pair that the instance is configured to be initialized with can be specified with the `KEY_NAME` configuration variable.
This key-pair must already exist in the AWS account.
The second is a list of users identified by their `github.com` user names.
The `SSH_USERS` key in the config file is a space-separated list of users to allow;
each user's public SSH key (keys, if there are multiple) is fetched from `github.com` using the public API.

Note: anyone who can SSH in will have the equivalent of full admin access to the refinery instance.

Ex: 
`SSH_USERS: scottx611x ngehlenborg`

The `ADMIN`, `DEFAULT_FROM_EMAIL`, and `SERVER_EMAIL` entries should be an e-mail address that the AWS account is allowed to send e-mail from:

```yaml
ADMIN: "refinery-registration@example.org"
DEFAULT_FROM_EMAIL: "refinery-registration@example.org"
SERVER_EMAIL: "refinery-registration@example.org"
```

Refinery Platform uses AWS SES (Simple Email Service) to send e-mail.
For this to work, you need to request that your AWS account be moved out of the SES sandbox:
http://docs.aws.amazon.com/ses/latest/DeveloperGuide/request-production-access.html

For testing purposes you can proceed by using a small number of manually verified e-mail address.

User registration needs working e-mail (an e-mail is sent to a prospective account).

If you have a TLS certificate, specify its ARN in the `TLS_CERTIFICATE` key of this config file.
The ELB will be configured to accept HTTPS requests, and will redirect HTTP to HTTPS.
If your certificate was provided by AWS you can get its ARN from ACM: `aws acm list-certificates`. Otherwise, you can get its ARN from IAM: `aws iam list-server-certificates`.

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
python stack.py create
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

The configuration of the stack is recorded in a single JSON file and this is stored in an S3 bucket (the bucket is either freshly created or re-used from a previous invocation); a fresh S3 object within that bucket is created to store the configuration and its location is output.

## Deleting a Stack

Note: as a temp workaround, you should stop EC2 instance before deleting the stack to [avoid errors and potential data loss](https://github.com/refinery-platform/refinery-platform/issues/1722)

Do not delete the storage stack unless you are absolutely sure that you will not need to re-use it (S3 buckets will be retained but you will not be able to add them to a different storage stack because CloudFormation refuses to manage resources that already exist). Otherwise, delete the main app stack then the storage stack.

Deleting stacks will still consume some AWS resources because of the way we have configured the stack (see below). You can either use the AWS Web Console (click the cube in top left, then "Cloud Formation"), or the command line tools:

```shell
aws cloudformation delete-stack --stack-name StackNameHere
```
(`aws cloudformation describe-stacks` will show all the stacks in the AWS account)

The `DeletionPolicy` applied to the stack means that before the RDS and the data volume EBS are destroyed, snapshots are taken.
__These snapshots persist forever and will be charged to your AWS bill.__
There are limits to the number of manual (RDS) snapshots an account can have, and these snapshots are counted as manual.
If you reach this limit you will not be able to fully delete the stack; delete some snapshots and you should be able to proceed.

The `{STACK_NAME}-static` and `{STACK_NAME}-media` buckets will retained and should be deleted manually before re-launching the storage stack.

These snapshots can be used to "reanimate" the stack with the data in the same state that it was when the stack was destroyed. To do that, supply the `RDS_SNAPSHOT` and `DATA_SNAPSHOT` identifiers in the `aws-config/config.yaml` file (mentioned in the quick start above).

The RDS snapshot and EBS snapshot are taken automatically by the CloudFormation system and not given very helpful names.
It can be a little to tricky to find which ones are the right ones to use. The stack events do contain the snapshot-id of the snapshot that is taken. You can access the stack's events using the Web UI CloudFormation panel (while the stack is being deleted, it appears in the usual view; after the stack is deleted, you can still find the stack by switching the filter from `Active` to `Deleted`).

![Image showing the snapshot ID when the snapshot action has its twister open](https://cloud.githubusercontent.com/assets/1215412/15146920/b0ffc152-16b5-11e6-976d-e40bb27dab21.png)

Hopefully you can work out which ones you need from the snapshot section of the RDS and EC2 Web panels (EBS snapshots are tagged, but it seems that RDS snapshots cannot be tagged).

If you do not need the data then you do not need the snapshots and you should delete them to avoid being billed for them.

If you used the previous iteration of the cloudformation stack system for refinery, then you will have a separate EBS volume and RDS instance. You can snapshot those and then supply the snapshot ids (as `RDS_SNAPSHOT` and `DATA_SNAPSHOT`).

To snapshot from the CLI (deliberate syntax error because you must supply the snapshot identifier):

```
aws rds create-db-snapshot --db-instance-identifier rds-refinery --db-snapshot-identifier
```

(there are similar commands for snapshotting an EBS, but the only time I (@drj) did it, I used the Web UI)

Delete storage stack; in `deployment/terraform/live` directory:
```shell
terraform workspace select <workspace-name>
terraform plan -destroy
```
The last command above will show an error message about deleting `module.object_storage.aws_s3_bucket.media_files`. This is a safeguard against deleting the data file bucket by accident. If this is actually what you intend to do then comment out the line `prevent_destroy = true` in `aws_s3_bucket.media_files` resource in `deployment/terraform/modules/s3/main.tf` then run:
```shell
terraform destroy
```
Revert the edit in `deployment/terraform/modules/s3/main.tf` then remove the workspace (if no longer needed):
```shell
terraform workspace delete <workspace-name>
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
* The configuration used by the instance is stored in an S3 object; a copy of that configuration is placed in `/home/ubuntu/s3-config`
* Various other file are create in `/home/ubuntu` to record state that the instance "discovers": `rds` the RDS connection details (derived from the RDS name); `region` the AWS region (derived from CloudFormation Template); `s3-config` the configuration (mentioned above); `smtp-iam` (IAM credentials, converted from IAM User Secret Key)
