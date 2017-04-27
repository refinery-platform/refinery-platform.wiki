# EBS and RDS snapshots

(state of play 2017-04-27)

Backups are divided into two areas: RDS (database) and EBS (attached storage).

Both are backed up as _snapshots_.
Snapshots (an EBS snapshot and an RDS snapshot) can be used when creating a stack to restore a previous state.

## EBS

Regular EBS snapshots are not taken automatically.
But, the EC2 instances are tagged according to the (default) scheme in the [EBS Snapshot Scheduler](https://aws.amazon.com/answers/infrastructure-management/ebs-snapshot-scheduler/).

If you wish to have backups then run an EBS Snapshot Scheduler stack. You only need one per AWS account, it will snapshot all tagged EC2 instances, regardless of which stack they are running in (also, free range EC2 instances not running in a stack).

You can run an EBS Snapshot Scheduler either by following their documentation, or by running a script in the `refinery` source tree:

    python deployment/bin/snapshotscheduler.py

Once the EBS Snapshot Scheduler is running, instances that have a `scheduler:ebs-snapshot` tag will have their volumes backed up.
You can manually add or remove this tag from instances to control whether their volumes are backed up.

As per the default policy of the EBS Snapshot Scheduler, backups are rotated away and deleted after 15 days.

## RDS

RDS snapshots are created from a cron job running on the EC2 instance and using the AWS API.
This is going to change soon (so that the RDS automatic backup mechanism is used).