# Launch RDS

Using the AWS web console:

RDS Dashboard

Select "Launch DB Instance" button

Screen change

Select "PostgreSQL"

Screen change

Select Dev/Test

Screen change

Complicated screen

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

Screem change

Complicated Screen: Configure Advanced Settings

VPC: The "Default VPC" is okay for testing.

Subnet Group: "default"

Publicly Accessible: "No". IMPORTANT. Makdrj@mus:~/prj/refinery-platform$ e sure this is changed.

Availability Zone: "No Preference"

VPC Security Group: select "default (VPC)", at least for
testing.

(Do no create a database)

Backup: Set to 0 days (no backups), for testing. Otherwise you
will pay for daily snapshots (see the EC2 snapshots panel).

The Maintenance defaults are probably OK.
