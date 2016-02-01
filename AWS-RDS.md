# The AWS RDS instance/cluster

There are sections here on [creating an RDS](#creating-an-aws-rds), and [debugging RDS](#debugging-RDS).

## Creating an AWS RDS

What sort of AWS RDS you need and how it is configured will depend on the eventual use case. RDS provides many features (clustering, multiple availability zones, backups, scheduled window for upgrades) that are extremely useful in an enterprise production environment, but are just distracting in a test rig.

However, the basics are: PostgreSQL DB engine; version 9.3 (or 9.4); superuser account called `root`;

A walkthrough of how to create a suitable Using the AWS web console:

Go to RDS Dashboard

Select "Launch DB Instance" button.

_Screen change_

Select "PostgreSQL"

_Screen change_

Select Dev/Test

_Screen change_

This is a complicated screen with lots of dropdowns.

DB Engine Version is preselect to 9.4.5 and that seems to be
okay for testing.

DB Instance Class: select "db.t2.micro" for testing.

Multi-AZ Deployment: select "No" for testing.

Storage: The preselected values of "General Purpose SSD" and
"5GB" should be okay for testing.

DB Instance identifier: "rds-refinery" is the default used by
the scripts, but you can use another if you want to.

Master Username: "root" (the scripts assume this at the moment)

Master Password: "mypassword" (this is the default assumed by
the scripts, but you can use anything (alphanumeric).

_Screen change_

Complicated Screen: Configure Advanced Settings
http://www.amazon.co.uk/product-reviews/0262510871/ie=UTF8&filterByStar=one_star/ref=cm_cr_pr_hist_1?filterByStar=one_star&pageNumber=1
It's important here that you change the `Publicly Accessible` setting to `No` (it will be placed in the same VPC and security group as the web instance, so be reachable from those instances).

VPC: The "Default VPC" is okay for testing.

Subnet Group: "default"

Publicly Accessible: "No". IMPORTANT. Make sure this is changed.

Availability Zone: "No Preference"

VPC Security Group: select "default (VPC)", at least for testing.

(Do no create a database)

Backup: Set to 0 days (no backups), for testing.
Otherwise you will pay for daily snapshots
(see the EC2 snapshots panel).

The Maintenance defaults are probably OK.

## Debugging RDS

If you've created an RDS that isn't publicly accessible (as recommended above), then you must connect to it from an EC2 instance inside the (default) security group of your AWS account. For now (2016-01) you can SSH into the web-refinery EC2 instance and connect to the RDS from there, using the `psql` tool. (or, create a dedicated "bastion" host that you can use to SSH tunnel to the RDS: not discussed here).

On the web-refinery EC2 instance, if the CloudInit scripts are successful, there should be a file `/home/ubuntu/rds` containing the connection details for the RDS instance in JSON format. Here's an example:

```
{
  "Port": 5432,
  "Address": "rds-refinery.cxbxs51vavna.us-east-1.rds.amazonaws.com"
}
```

This JSON file is created by the `deployment/bin/aws-rds-endpoint` script in the `refinery-platform` repo, so it can be found at `/srv/refinery-platform/deployment/bin/aws-rds-endpoint`. If this file is empty then the script couldn't find the RDS (it could be that the RDS has the wrong name, or that the EC2 instance does not have the role permissions to access the RDS API).



