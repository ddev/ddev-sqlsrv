[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/ddev/ddev-sqlsrv/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/ddev/ddev-sqlsrv/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/ddev/ddev-sqlsrv)](https://github.com/ddev/ddev-sqlsrv/commits)
[![release](https://img.shields.io/github/v/release/ddev/ddev-sqlsrv)](https://github.com/ddev/ddev-sqlsrv/releases/latest)

# DDEV SQLSRV

## Overview

This add-on quickly installs the MS SQL server into a DDEV project.
It is based on the [mcr.microsoft.com/mssql/server](https://hub.docker.com/_/microsoft-mssql-server) image.

Warning: the [mssql-docker](https://github.com/microsoft/mssql-docker) image does not natively work on Apple Silicon (arm64).
However, this version of the add-on is able to use the Microsoft amd64 images where [Rosetta 2](https://support.apple.com/en-us/102527) is installed, enabled, and configured in your Docker provider.

## Installation

On ARM64/Apple Silicon machines, make sure to use a Docker provider with Rosetta 2 support enabled.

```bash
ddev add-on get ddev/ddev-sqlsrv
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

The `sqlsrv` and `pdo_sqlsrv` PHP extensions are installed for PHP 7.0 and higher. PHP 7.0-8.3 get the last [release](https://github.com/microsoft/msphpsql/releases) that supports that PHP version (via PECL for PHP 7.0-8.2, and via [PIE](https://github.com/php/pie) for PHP 8.3), and PHP 8.4+ gets the latest release (via PIE).

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev sqlcmd` | For Transact-SQL statements, system procedures, and script files.<br>See examples for T-SQL statements in `ddev help sqlcmd` |
| `ddev drupal-regex` | For compatibility with Drupal version 9 or higher |
| `ddev describe` | Describe the SQL Server container and its configuration |
| `ddev logs -s sqlsrv` | View the SQL Server container logs |

### Drupal Notice

Drupal CMS needs the database function installed that is mimicking the Regex function as Drupal requires. As a one-time setup for Drupal, install the database function by running the following command from your project's directory:

```bash
ddev drupal-regex
```

This script also changes the setting for the following database variables:

* `show advanced options` will be set to 1
* `clr strict security` will be set to 0
* `clr enable` will be set to 1

Drupal also required the [`sqlsrv` module](https://www.drupal.org/project/sqlsrv) to be installed as it is provides the database driver for SQL Server. The module can be installed with composer with the following command:

```bash
ddev composer require drupal/sqlsrv
```

## Disabling MySQL/MariaDB

If you don't want the default database engine to run, add `omit_containers[db]` to your `.ddev/config.yaml`.

See [Config Options](https://ddev.readthedocs.io/en/stable/users/configuration/config/) for additional notes.

## Advanced Customization

You can the Sqlsrv server to host port for use by host-side applications. This is not useful for PHP applications that operate inside the container, and it means you can only run one project using `ddev-sqlsrv` at a time.

Add a `docker-compose.sqlsrv_extra.yaml` with:

```yaml
services:
  sqlsrv:
    ports:
      - "${MSSQL_EXTERNAL_PORT:-1433}:1433"
```

and set an alternate bind port like 1499 instead of 1433:

```bash
ddev dotenv set .ddev/.env.sqlsrv --mssql-external-port=1499
ddev add-on get ddev/ddev-sqlsrv
ddev restart
```

Commit the `.ddev/.env.sqlsrv` and `docker-compose.sqlsrv_extra.yaml` files to version control.

To change the password, change it in SQL Server first. SQL Server uses `MSSQL_SA_PASSWORD` only when it creates a new database volume, so skip the first command if you haven't started the project with this add-on yet:

```bash
ddev sqlcmd -Q "ALTER LOGIN SA WITH PASSWORD = 'myNewPassword1'"
ddev dotenv set .ddev/.env.sqlsrv --mssql-sa-password='myNewPassword1'
ddev add-on get ddev/ddev-sqlsrv
ddev restart
```

The password has to meet the [password policy](https://docs.microsoft.com/en-us/sql/relational-databases/security/password-policy).

If `MSSQL_SA_PASSWORD` doesn't match the password in SQL Server, `ddev start` waits for the `sqlsrv` container until it times out. Set the old password again, or delete the volume and all its data to start with the new one:

```bash
ddev stop
docker volume rm ddev-<project>_sqlsystem
ddev start
```

Make sure to commit the `.ddev/.env.sqlsrv` file to version control.

All customization options (use with caution):

| Variable | Flag | Default |
| -------- | ---- | ------- |
| `MSSQL_DOCKER_IMAGE` | `--mssql-docker-image` | `mcr.microsoft.com/mssql/server:2022-CU27-ubuntu-22.04` |
| `MSSQL_EXTERNAL_PORT` | `--mssql-external-port` | `1433` |
| `MSSQL_SA_PASSWORD` | `--mssql-sa-password` | `Password12!` |
| `MSSQL_PID` | `--mssql-pid` | `Developer` |
| `MSSQL_DB_NAME` | `--mssql-db-name` | `master` |
| `MSSQL_HOST` | `--mssql-host` | `sqlsrv` |
| `MSSQL_COLLATION` | `--mssql-collation` | `LATIN1_GENERAL_100_CI_AS_SC_UTF8` |

## Links with useful information

* [SQL Server docker hub](https://hub.docker.com/_/microsoft-mssql-server)
* [Installing the ODBC driver for SQL Server](https://docs.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server)
* [Installing the ODBC driver for SQL Server Tutorial](https://docs.microsoft.com/en-us/sql/connect/php/installation-tutorial-linux-mac)
* [Installation tutorial for MS drivers for PHP](https://docs.microsoft.com/en-us/sql/connect/php/installation-tutorial-linux-mac)
* [The SQLCMD utility](https://docs.microsoft.com/en-us/sql/tools/sqlcmd-utility)
* [The SQL Server on Linux](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-overview)
* [The password policy](https://docs.microsoft.com/en-us/sql/relational-databases/security/password-policy)
* [The SQL Server environment variables](https://docs.microsoft.com/en-us/sql/linux/sql-server-linux-configure-environment-variables)
* [Beakerboy's Drupal Regex database function](https://github.com/Beakerboy/drupal-sqlsrv-regex)
* [Drupal's module for the SQL Server](https://www.drupal.org/project/sqlsrv)
* [Github MS drivers for PHP](https://github.com/microsoft/msphpsql)

Note that more advanced techniques are discussed in [DDEV docs](https://ddev.readthedocs.io/en/stable/users/extend/additional-services/).

## Credits

**Contributed and maintained by [@robertoperuzzo](https://github.com/robertoperuzzo) based on the original [ddev-contrib recipe](https://github.com/ddev/ddev-contrib/tree/master/docker-compose-services/sqlsrv) by [drupal-daffie](https://github.com/drupal-daffie)**
