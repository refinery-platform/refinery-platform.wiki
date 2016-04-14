## Deployment
1. Open http://cloudman.aws.stemcellcommons.org/launch in your browser
1. Fill out the following fields:
 * Access key
 * Secret key
 * Cluster name - Specify a new name (will be used to name EC2 instances used by the cluster)
 * Password (for access to CloudMan Admin Console)
 * Cluster type - _Do not set cluster type now_
 * Show advanced startup options: Key pair - click to fetch (for SSH)
1. Click "Create a cluster" button
1. On the next screen click on the link to launch Galaxy when the master node becomes ready
1. In the new window, after the initial cluster configuration box shows up, under the Additional startup options, paste the shared cluster share string and click the button at the bottom of the form. It will take a few minutes for all the applications to get setup and once that is done, a message popup will inform you that the cluster is ready for use.

## Reference
[Cloning a shared cluster](https://wiki.galaxyproject.org/CloudMan/Sharing#Cloning_a_shared_cluster)
