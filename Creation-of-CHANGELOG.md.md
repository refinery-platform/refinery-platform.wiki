Using [GitHub Changelog Generator](https://skywinder.github.io/github-changelog-generator/).

## Installation
Run in Vagrant VM:
```shell
sudo gem install github_changelog_generator
```
Create a [github_token](https://github.com/settings/tokens/new?description=GitHub%20Changelog%20Generator%20token) (accept default options).

## Usage:
```shell
cd /vagrant && github_changelog_generator --future-release <version> -t <github_token>
```
where `<version>` is the tag to be used for the next release (for example: `v1.2.0`).

This will create `CHANGELOG.md` in the current directory containing all the closed issues and pull requests on Github *as of today*. If you are creating a release from a commit that's not current, you may have to edit the changelog file to remove the items created after the release commit date.
