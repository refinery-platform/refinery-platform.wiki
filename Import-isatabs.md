> This guide describes how to import multiple isatab archives at once.

# Command
```bash
vagrant ssh
workon refinery-platform
./manage.py process_isatab <username> <isatab directory or file>
```
where `username` is the owner of the data sets and `isatab directory or file` is an absolute path

For all available options see `./manage.py process_isatab -h`.
