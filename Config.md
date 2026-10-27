# UPDATED for dev branch

# config.ini options
Example file:
```ini
[DEFAULT]
fastAPIdocs=True
ShortKeys=False
Validation=True
Websocket=True
statusNotification=ALL
scopeWarning=True

[SITE]
Public=True
Dashboard=True
Note=DEV

[ERROR_LOGGING]
STATUS=True
Write=True

[DATABASE]
TYPE=DICT
SQL_type=
HOST=localhost
PORT=3306
USER=test
PASSWORD=1234
NAME=api
DEBUG=False
Purge=True
ALWAYS_REFRESH=False
```

***
# default
If some of the options are not set in the config file, they will be set to the default values set in code.

# DEFAULT

## Validation
Toggles checking whether the value is correct for that attribute.

## Websocket
Toggles WebSockets.

## statusNotification
I recommend leaving it set to `ALL` for now.

It can disable sending data from the internal API through WebSockets (not recommended while using the dashboard).

## fastAPIdocs
Toggles the auto-generated documentation.

## ShortKeys
Changes the lenght of generated keys

## scopeWarning
Toggles the warning about scopes not being fully implemented in Oauth2 flow.

***

# SITE

## Public
Activates the landing page.

## Dashboard
Disables all dashboard pages.

## Note
A note that will be displayed on the dashboard.
***

# ERROR_LOGGING

## STATUS
Toggles the error logger completely.

## Write
Activates writing logs to a file.

# DATABASE

## TYPE
The type of database to use. Options are:
- `SQL` for SQL databases
- anything else for a dictionary-based database (default)

## SQL_TYPE
The type of SQL database to use. Options are:
- `mysql` for MySQL
- `sqlite` for SQLite

## HOST
The host of the SQL database.

## PORT
The port of the SQL database.

## USER
The username for the SQL database.

## PASSWORD
The password for the SQL database.

## NAME
The name of the SQL database.

## DEBUG
Toggles debug information for the database.

## Purge
Toggles purging the database on startup.

## ALWAYS_REFRESH
Toggles refreshing the database on every request.


# environment variables
All of these can be set as environment variables instead of in the config file.

