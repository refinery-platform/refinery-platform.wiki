Galaxy release 16.01 (AMI 16.03)

## Deployment

- Follow the instructions here: https://github.com/stemcellcommons/stemcellcommons/wiki#galaxy-cloudman

### Notes
* **Do not launch a second instance of a cluster** if it is already running (might lead to unpredictable results)
* **Do not start analyses** until at least one worker node becomes available (otherwise jobs will fail)
* Setting the minimum number of workers to `0` results in failed jobs due to a [bug in CloudMan](https://github.com/galaxyproject/cloudman/issues/49)
* If you are cloning an existing shared cluster, the storage blocks on the Galaxy FS volume are restored from a snapshot and must be [initialized](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-initialize.html) (pulled down from Amazon S3 and written to the volume). This can cause a significant IO performance drop when you start using the cluster for the first time. You can use the `dd` utility to read from all of the blocks on a volume: `sudo dd if=/dev/xvdf of=/dev/null bs=1M` where `/dev/xvdf` should be the Galaxy FS volume. This process could take a few hours to complete.
* Do not restart clusters using "Reboot the cluster" option in the Admin console. This results in strange behavior. Shut down the cluster and then bring it up using Cloud Launch instead.

## Termination
In the CloudMan Console:

1. Click on _Shut down..._
1. Click on _Yes, shut down_ to confirm

The EC2 instances will be terminated but data will remain to allow relaunching (unless you select the option to delete the cluster).

## Reference
1. [Cloning a shared cluster](https://wiki.galaxyproject.org/CloudMan/Sharing#Cloning_a_shared_cluster)
1. [Start your cluster](https://wiki.galaxyproject.org/CloudMan/GettingStarted#Step_1:_Start_your_cluster)
