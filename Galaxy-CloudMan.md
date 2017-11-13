Galaxy release 16.01 (AMI 16.03)

## Deployment

### Creating a new cluster
1. Open http://cloudman.aws.stemcellcommons.org/launch in your browser
1. Fill out the following fields:
  * Access key
  * Secret key
  * Cluster name - _Specify a new name_ (will be used to name EC2 instances used by the cluster)
  * Password (for access to CloudMan Admin Console)
  * Cluster type - _Do not set cluster type now_
  * Show advanced startup options:
    * EBS-optimized: _select_
    * Key pair - _click to fetch_ (select your SSH key pair)
    * Shared cluster string: `cm-656633c6a81b5f6e5d1d9e79233e680a/shared/2017-11-03--18-35`
1. Click _Create a cluster_ button
1. On the next screen click the IP address to access the cluster when it becomes available
1. Add cluster name to the newly created Galaxy EBS volume using AWS console (this makes it a lot easier to identify them later)
1. In the new window or tab, log in with the username `ubuntu` and the password you have selected previously
1. ~~~It will take a few minutes for all the applications to get setup and once that is done, a message popup will inform you that the cluster is ready for use~~~ Currently [these workaround steps](https://github.com/refinery-platform/refinery-platform/wiki/Galaxy-CloudMan#cloudman-workaround) need to be applied.

### Cloudman Workaround
> NOTE: The following steps are temporarily required due to a [problem starting CloudMan process](https://github.com/galaxyproject/cloudman/issues/74):

- SSH into the master node and perform the following additional steps:
```
sudo su -
. /opt/cloudman/boot/.venv/bin/activate
pip install -U pip setuptools
pip install -r /mnt/cm/requirements.txt
sh /mnt/cm/run.sh --daemon --log-file=/var/log/cloudman/cloudman.log
```
- Shut down the cluster
- Replace `cm.tar.gz` with https://cloudman.s3.amazonaws.com/cm16.tar.gz in the cluster bucket
- Re-launch the cluster by follow instructions below

### Launching an existing cluster
1. Open http://cloudman.aws.stemcellcommons.org/launch in your browser
1. Fill out the following fields:
  * Access key
  * Secret key
  * Cluster name - _Choose a saved cluster_ (select the name of a cluster you've created previously)
  * Password (for access to CloudMan Admin Console)
  * Show advanced startup options:
    * EBS-optimized: _select_
    * Key pair - _click to fetch_ (select your SSH key pair)
1. Click _Create a cluster_ button

## Configuration
Configure autoscaling:
  In CloudMan console click on `Add worker nodes` then set:
- Number of nodes to start: 1
- Type of underlying instance(s) - Custom instance type
- Enter a desired instance type: m4.2xlarge
- Click Start Additional Nodes
- When the worker node finishes boot process perform additional steps as described [here](https://github.com/refinery-platform/refinery-platform/wiki/Galaxy-CloudMan#cloudman-workaround)

Get the hostname of the master node from the AWS console and use it to [Configure Refinery for Your Galaxy Instance](https://github.com/parklab/refinery-platform/wiki/setting-up-newer-galaxy#configure-refinery-for-your-galaxy-instance) on AWS to avoid data egress charges (AWS DNS will resolve that CNAME to a private IP address for requests from within the AWS cloud).

_Note that the Galaxy instance runs on port 80, i.e. no port information needs to be added when creating a Galaxy Instance in Refinery._ Use the Galaxy API key associated with the `refinery'at'stemcellcommons.org` account when setting up the Galaxy Instance in the Refinery administrator panel.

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
