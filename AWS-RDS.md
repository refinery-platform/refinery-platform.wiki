# The AWS RDS instance/cluster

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
