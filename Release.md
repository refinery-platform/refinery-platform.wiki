This page describes how to create a release of the Refinery Platform and to deploy in production.

1. Merge all features that are targeted for the release-to-be-built in to develop (from feature branches)
1. [Create a release branch](http://nvie.com/posts/a-successful-git-branching-model/#creating-a-release-branch) (for example: `git checkout -b release-1.3.0 develop`)
1. Bump up version number in `version.txt`, [create a changelog](Creation-of-CHANGELOG.md) and commit the changes
1. Push release branch to Github (for example: `git push --set-upstream origin release-1.3.0`)
1. Deploy release branch to AWS testing stack (use EBS and RDS snapshots from the production stack)
1. [Run tests](Testing-Requirements-before-Release) on AWS testing stack (*apply bug fixes in this branch rather than on the develop branch but adding large new features here is strictly prohibited*)
1. [Finish release branch](http://nvie.com/posts/a-successful-git-branching-model/#finishing-a-release-branch)
1. Create a new Github release based on the new [tag](https://github.com/parklab/refinery-platform/tags) by adding release title and notes (summarize changes from the relevant portion of `CHANGELOG.md`); for example: `git pull`, `git checkout master`, `git merge --no-ff release-1.3.0`, `git tag -a v1.3.0 -m "Release version 1.3.0"`, `git push --tags`
1. [Deploy new master commit into production on AWS](https://github.com/parklab/refinery-platform/wiki/AWS-installation#updating-the-stack) (spin up a mirror of the current production stack using data volume and database snapshots to test deployment)
1. Merge bug fixes from the release branch back into develop: `git checkout develop`, `git merge --no-ff release-1.3.0`
1. Delete release branch: `git branch -d release-1.3.0` (and on Github)
1. Delete test stack along with its EBS and RDS snapshots

## Notes
* Use `v` for versions and tag numbers (e.g., `v1.2.0`)
* To share tags created locally: `git push --tags`

### Manual steps required for production deployment
Based on beta.stemcellcommons.org.

#### CloudMan
1. Follow [CloudMan deployment instructions](https://github.com/parklab/refinery-platform/wiki/Galaxy-CloudMan)
1. Create Refinery user and API key then disable account registrations
1. Set system timezone to Eastern Time
1. Associate Elastic IP for `galaxy-prod.aws.stemcellcommons.org` with the master node

#### Refinery
1. [Spin up Refinery stack on AWS](https://github.com/parklab/refinery-platform/wiki/AWS-installation)
1. Configure HTTPS:
 * Set up Apache to redirect from HTTP to HTTPS
 * Set up ELB with the TLS certificate and add Refinery EC2 instance to it
1. [Import data sets](https://github.com/parklab/refinery-platform/wiki/import-isatabs) (if necessary)
1. [Import ontologies for exploration tools](https://github.com/parklab/refinery-platform/wiki/Importing-ontologies-and-annotations-from-a-pre-imported-Neo4J-database) (if necessary)
1. Apply branding: logo and About page (`/admin/flatblocks/flatblock/`)
1. Connect to `galaxy-prod.aws.stemcellcommons.org`
