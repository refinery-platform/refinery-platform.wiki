This page describes how to create a release/hotfix for the Refinery Platform and to deploy it in production.

## Steps for creating a standard release
1. Merge all features that are targeted for the release-to-be-built in to develop (from feature branches)
1. [Create a release branch](http://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch), for example:

   ```shell
   git checkout -b release-1.3.0 develop
   ```
1. Bump up version number in `version.txt` and [create a changelog](Creation-of-CHANGELOG.md)
1. Commit the changes and push the release branch to Github, for example:

   ```shell
   git commit -a -m "Bump version to 1.3.0"
   git push --set-upstream origin release-1.3.0
   ```
1. Create snapshots of the EBS data volume and the RDS instance from the production stack
1. [Spin up a testing stack on AWS](https://github.com/parklab/refinery-platform/wiki/AWS-deployment) using the new release branch, as well as EBS data volume and RDS snapshots from the production stack

    > NOTE: A reference to the production Galaxy Cluster is most likely encapsulated within these snapshots. Please follow the instructions [here](https://github.com/refinery-platform/refinery-platform/wiki/Galaxy-CloudMan) to bring up another Cloudman Cluster If the stack you are bringing up is to be used for testing. Don't forget to [configure](https://github.com/refinery-platform/refinery-platform/wiki/Galaxy-CloudMan#configuration) said cluster to work with your Refinery instance once your test stack is up.

    > Optional: copy the contents of an existing S3 user data bucket using AWS CLI, for example: aws s3 sync s3://prod-scc-media s3://test-scc-media; it should take 10 - 15 minutes per terabyte (in ~/.aws/config set max_concurrent_requests = 200 and max_queue_size = 10000 to improve performance)

1. SSH into the app server EC2 instance as user ubuntu and run:
    - Manual deployment steps for the current Refinery release (if any)
    - Django database migrations in interactive mode to make sure stale ContentType instances are deleted: workon refinery-platform followed by manage.py migrate
    - Solr index update (manage.py update_index) if the name of the S3 user data bucket has been changed (otherwise, all file URLs will point to the old bucket)
1. Change site name and site domain in the Django admin to match the testing stack configuration and to avoid confusion with the production site
1. [Run tests](Testing-Requirements-before-Release) on AWS testing stack (*apply bug fixes in this branch rather than on the develop branch but adding new features here is strictly prohibited*)
1. [Finish release branch](http://nvie.com/posts/a-successful-git-branching-model/#finishing-a-release-branch):

   ```shell
   git checkout master
   git merge --no-ff release-1.3.0
   git tag -a v1.3.0 -m "Release version 1.3.0"
   git push && git push --tags
   ```
1. Publish the new release on Github based on the new [tag](https://github.com/parklab/refinery-platform/tags) by adding release title (for example: "Version 1.3.0") and summary of changes from the relevant portion of `CHANGELOG.md`. **Make sure to include any custom steps necessary for deployment of this release** (e.g., update the Solr index, etc.)
1. Merge bug fixes from the release branch back into develop and push to Github, for example:

   ```shell
   git checkout develop
   git merge --no-ff release-1.3.0
   git push
   ```
1. Delete release branch locally (for example: `git branch -d release-1.3.0`) and on Github
1. Delete the test stack along with its EBS and RDS snapshots (including automatic backups if any)
1. Delete production stack snapshots that were used to create the test stack
1. Close corresponding Release Milestone if it hasn't already been closed.

## Steps for creating a hotfix release
1. [Create a hotfix branch](http://nvie.com/posts/a-successful-git-branching-model/#creating-the-hotfix-branch), for example:

   ```shell
   git checkout -b hotfix-1.3.1 master
   ```
1. Make required changes
1. Bump up version number in `version.txt` and [create a changelog](Creation-of-CHANGELOG.md)
1. Commit the changes and push the hotfix branch to Github, for example:

   ```shell
   git commit -a -m "Bump version to 1.3.1"
   git push --set-upstream origin hotfix-1.3.1
   ```
1. [Spin up a testing stack on AWS](https://github.com/parklab/refinery-platform/wiki/AWS-deployment) using the new hotfix branch, as well as EBS data volume and RDS snapshots from the production stack
1. Change site name and site domain in the Django admin to match the testing stack configuration and to avoid confusion with the production site
1. [Run tests](Testing-Requirements-before-Release) on AWS testing stack (*apply bug fixes in this branch rather than on the develop branch but adding new features here is strictly prohibited*)
1. Finish hotfix branch:

   ```shell
   git checkout master
   git merge --no-ff hotfix-1.3.1
   git tag -a v1.3.1 -m "Hotfix version 1.3.1"
   git push && git push --tags
   ```
1. Publish the new release on Github based on the new [tag](https://github.com/parklab/refinery-platform/tags) by adding hotfix title (for example: "Version 1.3.1") and summarize changes from the relevant portion of `CHANGELOG.md`
1. Merge bug fixes from the hotfix branch back into develop, for example:

   ```shell
   git checkout develop
   git merge --no-ff hotfix-1.3.1
   ```
1. Delete hotfix branch locally (for example: `git branch -d hotfix-1.3.1`) and on Github
1. Delete test stack along with its EBS and RDS snapshots
1. Delete production stack snapshots that were used to create the test stack

## Notes
Use `v` for versions and tag numbers (e.g., `v1.2.0`) but not for release branch names

### Manual steps required for production deployment
Based on beta.stemcellcommons.org.

#### CloudMan
1. Follow [CloudMan deployment instructions](https://github.com/parklab/refinery-platform/wiki/Galaxy-CloudMan)
1. Create Refinery user and API key then disable account registrations
1. Set system timezone to Eastern Time
1. Create or update the CNAME record for `galaxy-prod.aws.stemcellcommons.org` using the hostname of master node

#### Refinery
1. [Spin up Refinery stack on AWS](https://github.com/parklab/refinery-platform/wiki/AWS-deployment)
1. [Import data sets](https://github.com/parklab/refinery-platform/wiki/import-isatabs) (if necessary)
1. [Import ontologies for exploration tools](https://github.com/parklab/refinery-platform/wiki/Importing-ontologies-and-annotations-from-a-pre-imported-Neo4J-database) (if necessary)
1. Apply branding: logo and About page (`/admin/flatblocks/flatblock/`)
1. Set up connect to `galaxy-prod.aws.stemcellcommons.org`
