The DatabaseMigrator is a simple command line tool to apply updates to the database.

***
## Updating the database to the latest version

Updating the database to the latest version is really simple. Just run the following command and your database will be updated to the latest version:

`DatabaseMigrator.exe migrate --host YOUR_DATABASE_HOST --user YOUR_DATABASE_USER --password YOUR_DATABASE_PASSWORD --database YOUR_DATABASE_NAME DATABASE_TYPE`

***
Make sure to replace `YOUR_DATABASE_HOST` with your database host(`localhost` or `127.0.0.1` for example), `YOUR_DATABASE_USER` with your database user, `YOUR_DATABASE_PASSWORD` with the database user password, `YOUR_DATABASE_NAME` with the database name and `DATABASE_TYPE` with `auth` or `game` depending on which database you want to update.

## Migrating to a specific version

Add the `--version TARGET_VERSION` parameter to the command line to migrate to a specific version. This can be useful to downgrade the database.

You can also add `--current-version VERSION` to pretend the database is on the specified version.