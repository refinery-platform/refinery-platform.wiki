[Terraform Documentation](https://www.terraform.io/docs/)

Tested with Terraform version v0.11.7 and AWS provider v1.16.0

Install Terraform using Homebrew (on OS X):

```shell
$ brew install terraform
```

Create S3 bucket (if doesn't already exist) to store Terraform infrastructure states and enable versioning on it:

```shell
$ aws s3 mb s3://<state-bucket-name> --region us-east-1
$ aws s3api put-bucket-versioning \
    --bucket <state-bucket-name> --versioning-configuration Status=Enabled
```

Note: all commands below should be executed from `deployment/terraform/live` directory.

Initialize Terraform (once per repo clone):

```shell
$ terraform init \
    -backend-config="bucket=<state-bucket-name>" \
    -backend-config="region=us-east-1"
```

- > **NOTE:** When terraform init is re-run with providers already installed, it will use an already-installed provider that meets the constraints in preference to downloading a new version. To upgrade to the latest acceptable version of each provider, run terraform init -upgrade. This command also upgrades to the latest versions of all Terraform modules. https://www.terraform.io/docs/configuration/providers.html#provider-versions


Initialize site infrastructure configuration:

```shell
$ terraform workspace new <workspace-name>
```
Note: <workspace-name> will be used as a prefix for naming infrastructure resources like S3 buckets.
It will appear in `config.yaml` as `S3_BUCKET_NAME_BASE`.

Create site infrastructure resources on AWS (or update if exists):

```shell
$ terraform apply
```
1. check that proposed actions are correct before typing `yes` to confirm
1. copy `identity_pool_id`, `public_subnet_id`, `rds_db_subnet_group_name`, `s3_bucket_name_base` and `vpc_id` from Terraform output to `config.yaml`
1. follow the [instructions to create the main stack](https://github.com/refinery-platform/refinery-platform/wiki/AWS-deployment) (until main stack is converted to Terraform)

---

#### Switch to a different site infrastructure configuration:

```shell
$ terraform workspace select <workspace-name>
```
update `terraform.tfvars` (_make sure values match the current workspace_)

#### Delete site infrastructure resources on AWS:

```shell
$ terraform destroy
```
check that proposed actions are correct before typing `yes` to confirm

#### Delete site infrastructure configuration:

```shell
$ terraform workspace delete <workspace-name>
```

#### To pull module updates (after editing):

```shell
$ terraform get
```

#### To update providers to the latest version
Note: also upgrades all modules to the latest versions
```shell
$ terraform init -upgrade \
    -backend-config="bucket=<state-bucket-name>" \
    -backend-config="region=us-east-1"
```