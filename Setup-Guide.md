[Home](https://github.com/Fluent-networks/floranet/wiki) > [Setup Guide](https://github.com/Fluent-networks/floranet/wiki/Setup-Guide)

Floranet is supported on MacOS 10.13 and Ubuntu Linux 16.04. Other operating systems can be supported, provided the prerequisite software is available and configured.


## Prerequisites
Floranet requires the following prerequisties:
* PostgreSQL 9.3+
* Python 2.7
* Libpq-dev

### MacOS

Install the following software components.

**PostgreSQL**

Review the PostgreSQL [MacOS packages](https://www.postgresql.org/download/macosx/) and choose an installation method or project as outlined. Once installed, create a user and a database for Floranet using the psql command line tool. 

Create a user 'floranet' with password 'florapass'.
```
$ psql postgres
# CREATE ROLE floranet WITH LOGIN PASSWORD 'florapass';
```

Then create a database 'floranet' and grant the user created above full access.
```
# CREATE DATABASE floranet;
# GRANT ALL PRIVILEGES ON DATABASE floranet TO floranet;
```

**Python 2.7**

Python 2.7.10 is installed as default on MacOS.

**Libpq-dev**

Libpq-dev is a requirement for the psycopg2 Postgres driver used by Floranet. It provides development header files for the offical Postgres libpq client library. The package can be installed using [Homebrew](https://brew.sh):
```
$ brew install libpq-dev
```

### Ubuntu

Install the following software components.

**Postgres**

To install PostgreSQL:
```
$ sudo apt install postgresql
```
Once installed, create a user and a database for Floranet using the psql command line tool. 

Create a user 'floranet' with password 'florapass'.
```
$ sudo -u postgres psql template1
# CREATE ROLE floranet WITH LOGIN PASSWORD 'florapass';
```

Then create a database 'floranet' and grant the user created above full access.
```
# CREATE DATABASE floranet;
# GRANT ALL PRIVILEGES ON DATABASE floranet TO floranet;
```

**Python**
Ubuntu 16.04 comes by default with Python 3.5.1 installed. Python 2 can be installed using:
```
$ sudo apt install python
```

**Libpq-dev**

Libpq-dev is a requirement for the psycopg2 Postgres driver used by Floranet. It provides development header files for the offical Postgres libpq client library. The package can be installed using:
```
$ sudo apt install libpq-dev
```

## Installation

Clone the repository:

```
$ git clone https://github.com/Fluent-networks/floranet.git
```

Run setup.py to install to the system or your virtual environment:


```
$ sudo python setup.py install
```

### Database Migration

To create the database tables, first edit the file ```config/database.cfg```. This file is read by the alembic migration tool to define the PostgreSQL host, database, username and password parameters. The file below shows an example with the parameters provided in the Prerequities section above.

```
# Database connection parameters
[database]
host = localhost
user = postgres
password = florapass
database = floranet
```

To run the migration, change to the ```floranet/data``` directory and run the migration.

```
$ cd floranet/data
$ alembic upgrade head
```

### Starting the Server

The command line for starting floranet is:

```
$ floranet -c [config] -f -l [logfile] -d
```

The parameters are:
* ``-c [config]``: Use database configuration file _config_. If omitted the default ```database.cfg``` will be used.
* ```-f```: Log in foregound to stdout. If this is set, the log file parameter is ignored.
* ```-l [logfile]```: Log to _logfile_. By default, floranet will log to ```/tmp/floranet.log```.
* ```-d```: Enable debug mode. The floranet log will include detailed debug information.

The first time that floranet is started, it will create a factory default configuration. The defaults used are described in the configuration section below. The example log output below shows this process.

```
$ floranet -c database.cfg -f
2017-10-14T15:27:12+1000 [Floranet#info] Starting up
2017-10-14T15:27:12+1000 [Floranet#info] Reading database configuration from ../config/database.cfg
**2017-10-14T15:27:12+1000 [Floranet#info] No system configuration found. Loading factory defaults**
2017-10-14T15:27:12+1000 [Floranet#info] Initialising the server
2017-10-14T15:27:12+1000 [Floranet#info] Starting the server
2017-10-14T15:27:12+1000 [Floranet#info] Starting the web server
2017-10-14T15:27:12+1000 [-] Site starting on 8000
2017-10-14T15:27:12+1000 [twisted.web.server.Site#info] Starting factory <twisted.web.server.Site instance at 0x109deb200>
2017-10-14T15:27:12+1000 [Floranet#info] Starting the LoRaWAN interface
2017-10-14T15:27:12+1000 [-] LoraWAN starting on 1700
2017-10-14T15:27:12+1000 [-] Starting protocol <floranet.lora.wan.LoraWAN instance at 0x109dee248>
```

## Configuration

### Overview

Floranet provides you with the ability to configure the logical representations of associated LoRa IoT solution elements, including devices, gateways, applications and application interfaces. Fore more information about LoRa technology, refer to the [LoRa Overview](https://github.com/Fluent-networks/floranet/wiki/Lora-Overview).

Floranet is configured using a command-line tool called **floracmd**. floracmd allows you to configure all aspects of the server, the connected LoRa networks, and application server interfaces. floracmd uses a set of CLI commands to communicate a Floranet server via the server's REST management interface.

### Starting floracmd

To start floracmd:

```
$ floracmd -s [server:port] -t [token] [command]
```

The parameters are:
* ``-s [server]``: Connect to the floranet server listening at __server__:__port__. If omitted the default ``localhost:8000`` will be used.
* ``-t [token]``: Set the security token for connection to the server.
* ``[command]``: Command to be issued to the server. 

Note:
* The server parameter can be specified using the environment variable FLORANET_SERVER. This will be used if the ``-s`` option is not specified.
* The token parameter can be specified using the environment variable FLORANET_TOKEN.This will be used if the ``-t`` option is not specified.
* If a command is not specified on the command line, floracmd will drop into an interactive shell, allowing multiple commands to be issued.

For example, to start the floracmd interactive shell, connecting to a server running at localhost:8000 and using the server default token, issue the following commands.

```
$ export FLORANET_TOKEN="IMxHj@wfNkym@*+V85Rs^G<QXMD~p[eaX3S=_D8f7{z0q{GN"
$ floracmd 
Using floranet server localhost:8000
floranet> 
```

For the remainder of this guide, we will assume configuration commands are issued from the interactive shell, as indicated by the ``floranet>`` prompt.







