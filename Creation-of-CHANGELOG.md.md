# Creation of CHANGELOG.md
Using [GitHub Changelog Generator](https://skywinder.github.io/github-changelog-generator/)

## Installation
Run in Vagrant VM:
```shell
sudo gem install github_changelog_generator
```
Create a [GITHUB_TOKEN](https://github.com/settings/tokens/new?description=GitHub%20Changelog%20Generator%20token) (accept default options)

## Usage:
```shell
cd /vagrant && github_changelog_generator -t <GITHUB_TOKEN>
```
This will create `CHANGELOG.md` in the current directory
