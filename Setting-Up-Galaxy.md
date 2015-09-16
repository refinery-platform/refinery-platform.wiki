# Preparations

1. Install and configure a Postgresql server.
1. Install and configure Mercurial (`hg` command).

# Install and Configure Galaxy

1. Clone the `galaxy-central-hbc` repository from https://bitbucket.org/hbc/galaxy-central-hbc using Mercurial: `hg clone https://bitbucket.org/hbc/galaxy-central-hbc`.
1. Create a Postgresql database for use with Galaxy: `createdb galaxy-hbc`
1. Create a user account for the `galaxy-hbc` database: 
```bash
$ psql galaxy-hbc
galaxy-hbc=# CREATE USER galaxy WITH PASSWORD 'galaxy';
galaxy-hbc=# GRANT ALL PRIVILEGES ON DATABASE "galaxy-hbc" to galaxy;
galaxy-hbc=# \q
```
1. Create a directory named `tool-dependencies` in the root directory of your `galaxy-central-hbc` repository.
1. Copy `universe_wsgi.ini.sample` into `universe_wsgi.ini`.
1. Open `universe_wsgi.ini` in a text editor.
1. Locate `database_connection`, uncomment the line and set `database_connection = postgres://galaxy:galaxy@localhost:5432/galaxy-hbc`.
1. Locate `tool_dependency_dir`, uncomment the line and set `tool_dependency_dir = <BASEPATH>/galaxy-central-hbc/tool-dependencies`, where `<BASEPATH>` is the absolute path to your `galaxy-central-hbc` directory.
1. Located `host`, uncomment the line and set `host = 0.0.0.0`.
1. 