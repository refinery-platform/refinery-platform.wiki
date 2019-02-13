- [Deployment](#deployment)
  - [Creating a new cluster](#creating-a-new-cluster-using-cloud-launch-v02)
  - [Launching an existing cluster](#launching-an-existing-cluster-using-cloud-launch-v02)
  - [Notes](#notes)
  - [Termination](#termination)
- [Upgrading](#upgrading-a-cluster)
- [Troubleshooting](#troubleshooting)
- [Reference](#reference)

---

## Deployment

- [Galaxy CloudMan release 17.05](https://github.com/galaxyproject/cloudman/releases/tag/17.05) with [Galaxy release 17.05](https://github.com/galaxyproject/galaxy/releases/tag/v17.05)

### Creating a new cluster using `Cloud Launch v0.2`:
1. Login to be able to use the new Cloud Launch UI: https://launch.usegalaxy.org/login (You'll have to register for an account if you haven't already)
1. Navigate to: https://launch.usegalaxy.org/catalog/appliance/galaxy-cloud
1. `Which version of this appliance would you like to launch?`: `17.05`
1. `On which cloud would you like to launch your appliance?`: `Amazon US East 1 - N. Virginia`
1. `What type of credentials do you want to use?`: `Temporary Credentials`
    * Input your Refinery-Platform AWS Account Access Key & Secret Access Key
1. Click `Next >`
1. Underneath `Provide a name for your deployment` specify a new name (This will be used to name EC2 instances used by the cluster)
1. Provide a password to be able to access the CloudMan web interface and the cluster via ssh underneath: `What Password would you like to use for this CloudMan instance?`
1. `How Large should the Storage Volume be?`: `600` 
1. Click the toggle to show `Advanced CloudMan options`
1. Change the default: `SLURM cluster with Galaxy` to `Do not set cluster type now`
1. `Shared Cluster String`: `cm-28d680029604c47e24c3a123ca3164aa/shared/2019-01-15--17-54`
1. `What type of virtual hardware would you like to use?`: `c4.xlarge`
1. Click the toggle to show `Advanced cloud launch options`
1. `Which keypair would you like to use for this Virtual Machine?`: Choose your desired keypair
1. In which placement zone would you like to launch this appliance? Select the availability zone of the Refinery EC2 instance
1. Click the checkbox for `EBS Optimized`
1. Click `Launch`
1. [On the next screen wait until the `Status` column shows: `RUNNING` and click the URL underneath the `Access address` column to access your cluster](https://user-images.githubusercontent.com/5629547/35585493-0d1d2f46-05c6-11e8-8570-e32f8c9fff4b.gif)
1. In the new window or tab, log in with the username: `ubuntu` and the password you have chosen previously (step 8)
1. Add your cluster name (from step 7) to the newly created Galaxy EBS volume via Volumes on the AWS EC2 Dashboard (this makes it a lot easier to identify them later)
1. It will take a few minutes for all the applications to get setup and once that is done, a message popup will inform you that the cluster is ready for use
1. Configure Auto-Scaling:
    * In the CloudMan console you should see `Autoscaling is off. Turn on?` Click on the link from the "on" in "Turn on"
    * `Minimum number of worker nodes to maintain`: `0`
    * `Maximum number of worker nodes to maintain` `2`
    * `Type of Nodes(s)` `Custom Instance Type`
    * `Enter a desired instance type`: `m4.2xlarge`
    * Click `Turn autoscaling on`
1. Navigate to the CloudMan admin console for your cluster (`<cluster IP>/cloud/admin`) and underneath `System controls` click `Switch master to not run jobs`. This will stop the master Node from being an execution host, and will allow for a worker node to be spun up automatically when a job is received.
1. Update Route 53 CNAME record of the Galaxy instance (`galaxy-{dev,test,prod}.aws.stemcellcommons.org`) with the hostname of the CloudMan master node (via AWS Route 53 Dashboard)
1. Update refinery instance to communicate to this cluster. 

### Launching an existing cluster using `Cloud Launch v0.2`:
* Follow steps 1-6 from [Creating a new cluster using `Cloud Launch v0.2`](#creating-a-new-cluster-using-cloud-launch-v02)
* Click on: `Fetch saved clusters` and select your saved cluster to use
* Continue with the remaining steps **while omitting Steps 9, 11, and 12 from [Creating a new cluster using `Cloud Launch v0.2`](#creating-a-new-cluster-using-cloud-launch-v02)**

### Notes
* **Do not launch a second instance of a cluster** if it is already running (might lead to unpredictable results)
* If you are cloning an existing shared cluster, the storage blocks on the Galaxy FS volume are restored from a snapshot and must be [initialized](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-initialize.html) (pulled down from Amazon S3 and written to the volume). This can cause a significant IO performance drop when you start using the cluster for the first time. You can use the `dd` utility to read from all of the blocks on a volume: `sudo dd if=/dev/xvdf of=/dev/null bs=1M` where `/dev/xvdf` should be the Galaxy FS volume. This process could take a few hours to complete.
* Do not restart clusters using "Reboot the cluster" option in the Admin console. This results in strange behavior. Shut down the cluster and then bring it up using Cloud Launch instead.

## Termination
In the CloudLaunch V2 interface:
1. Click on the trash can icon next to your instance
1. Click on `Delete Permanently and Archive`

The EC2 instances will be terminated but data will remain to allow relaunching (unless you select the option to delete the cluster).

## Upgrading a cluster:
- When introducing new Galaxy Tools/Workflows, editing existing ones a cluster upgrade is warranted and a new shared cluster string will have to be created.
- Please refer to the [CloudMan Upgrade notes here](https://docs.google.com/document/d/1Nt4fcNx6alvCvECIto7PUf-3H5ckuwOZnWL4meodDuI/edit?usp=sharing)

## Troubleshooting:
- It may be necessary to use an `instance type` for the master node with at least 4 CPUs for toolshed installations to work properly.

## Reference
1. [Cloning a shared cluster](https://wiki.galaxyproject.org/CloudMan/Sharing#Cloning_a_shared_cluster)
1. [Start your cluster](https://wiki.galaxyproject.org/CloudMan/GettingStarted#Step_1:_Start_your_cluster)
1. [Scott's 17.05 cluster Notes](https://docs.google.com/document/d/1Nt4fcNx6alvCvECIto7PUf-3H5ckuwOZnWL4meodDuI/edit?usp=sharing)

