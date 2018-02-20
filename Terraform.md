[Terraform Documentation](https://www.terraform.io/docs/)

Tested with Terraform version v0.11.3 and AWS provider v1.9.0

Install Terraform using Homebrew (on OS X):

```shell
$ brew install terraform
```

Create S3 bucket to store Terraform infrastructure states and enable versioning on it (once per AWS account):

```shell
$ aws s3 mb s3://<state-bucket-name> --region <state-bucket-region>
```
example:
```shell
$ aws s3 mb s3://refinery-platform --region us-east-1
```

Note: all commands below should be executed from `deployment/terraform/live` directory.

Initialize Terraform (once per repo clone):

```shell
$ terraform init -backend-config="bucket=<state-bucket-name>" -backend-config="region=<state-bucket-region>"
```

Initialize site infrastructure configuration:

```shell
$ terraform workspace new <workspace-name>
```
Note: <workspace-name> will be used as a prefix for naming infrastructure resources like S3 buckets, so should match 
`S3_BUCKET_NAME_BASE` in `config.yaml`

Create site infrastructure resources on AWS (or update if exists):

create `terraform.tfvars` using `terraform.tfvars.template` (make sure that values match the current workspace)
```shell
$ terraform apply
```
* check that proposed actions are correct before typing `yes` to confirm
* copy `identity_pool_id` from Terraform output to `config.yaml` then follow the [instructions to create the main stack](https://github.com/refinery-platform/refinery-platform/wiki/AWS-deployment) (until main stack is converted to Terraform)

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

#### To upgrade modules (after editing):

```shell
$ terraform init -upgrade -backend-config="bucket=<state-bucket-name>" -backend-config="region=<state-bucket-region>"
```
