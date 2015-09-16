# Preparations

1. Install and configure a Postgresql server.
1. Install and configure Mercurial (`hg` command).

# Install and Configure Galaxy

## Prepare Postgresql Database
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
1. Locate `host`, uncomment the line and set `host = 0.0.0.0`.
1. Call `./run.sh` in the root directory of the `galaxy-central-hbc` repository.

1. Go to `http://127.0.0.1:8080` and create a new Galaxy user account using `admin@example.com` as email address and `test123` as password.
1. Go back to `universe_wsgi.ini`, locate `admin_users`, uncomment the line and set `admin_users = admin@example.com`.
1. Restart Galaxy.
1. Log into your Galaxy instance with your admin user account and create an API Key in the _User_ menu. 

1. Log into the Refinery Admin interface and create a new `Instance` in the `galaxy_connector` app:
```
Base URL: http://192.168.50.1:8080
Data url: datasets
Api url: api
Api key: <APIKEY>
Description: admin account
```
Check _Local Download_ and use the API key generated in the Galaxy instance for <APIKEY>.
1. 