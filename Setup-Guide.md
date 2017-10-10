[Home](https://github.com/Fluent-networks/floranet/wiki) > [Setup Guide](https://github.com/Fluent-networks/floranet/wiki/Setup-Guide)

## Supported Operating Systems
Floranet is supported on MacOS High Sierra and Ubuntu Linux 16.04. Other operating systems can be supported, provided the prerequisite software is available and configured.

## Prerequisites
Floranet requires the following prerequisties:
* Postgres 9.3+
* Python 2.7
* Libpq-dev


### MacOS

On MacOS, install the following software components.

**Postgres**

Review the [Postgres MacOS packages](https://www.postgresql.org/download/macosx/) and choose an installation method or project as outlined.
Once installed, create a user and a database for Floranet using the psql command line tool. 

First we will create a user 'floranet' with password 'florapass'.
```
> psql postgres
# CREATE ROLE floranet WITH LOGIN PASSWORD 'florapass';
```

Now create a database 'floranet' and grant the user created above full access.
```
# CREATE DATABASE floranet;
# GRANT ALL PRIVILEGES ON DATABASE floranet TO floranet;
```

**Python 2.7**

Python 2.7.10 is installed as default on MacOS.

**Libpq-dev**

Libpq-dev is a requirement for the psycopg2 Postgres driver used by Floranet. It provides development header files for the officcal Postgres libpq client library. Libpq-dev can be installed on MacOS using [https://brew.sh/](Homebrew):
```
> brew install libpq-dev
```




