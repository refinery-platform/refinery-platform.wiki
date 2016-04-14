## Deployment
1. Open http://cloudman.aws.stemcellcommons.org/launch in your browser
1. Fill out the following fields:
 * Access key
 * Secret key
 * Cluster name - _Specify a new name_ (will be used to name EC2 instances used by the cluster)
 * Password (for access to CloudMan Admin Console)
 * Cluster type - _Do not set cluster type now_
 * Show advanced startup options: Key pair - _click to fetch_ (for SSH)
1. Click _Create a cluster_ button
1. On the next screen click the address to access the cluster when the cluster is ready
1. In the new window or tab, log in with the username `ubuntu` and the password you have selected previously
1. After the initial cluster configuration box shows up, under the Additional startup options, paste the shared cluster share string (currently `cm-c6d42a39947226f4727ed6a9c1c1d1fc/shared/2016-04-14--20-12`) and click the button at the bottom of the form
1. It will take a few minutes for all the applications to get setup and once that is done, a message popup will inform you that the cluster is ready for use

## Configuration
1. Add worker nodes (Number of nodes to start: `1`, Type of underlying instance(s): `Compute optimized 8xLarge`) or configure autoscaling (Minimum number of nodes to maintain: `1`, Maximum number of nodes to maintain: `1`, Type of Nodes(s): `Compute optimized 8xLarge`)
1. Get the private IP address of the master node from the AWS console and use it to [Configure Refinery for Your Galaxy Instance](https://github.com/parklab/refinery-platform/wiki/setting-up-newer-galaxy#configure-refinery-for-your-galaxy-instance) on AWS to avoid data egress charges.

## Termination
In the CloudMan Console: click on _Shut down..._ then click on _Yes, shut down_ to confirm.

## Reference
1. [Cloning a shared cluster](https://wiki.galaxyproject.org/CloudMan/Sharing#Cloning_a_shared_cluster)
1. [Start your cluster](https://wiki.galaxyproject.org/CloudMan/GettingStarted#Step_1:_Start_your_cluster)
