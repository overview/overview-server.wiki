## Getting a database shell

1. `overview-manage ssh production database` to log in to the `database` instance
1. `sudo -u postgres psql overview`

## Creating a `.psql` database backup

This works even while the database is being modified. The backed-up database will have the exact same state as the database had when the backup started.

If you're backing up a database from a remote Postgres server:

1. Find the host, username, database and password of the database to back up.
1. `pg_dump -v -Fc -f backup.psql --host HOST --user USERNAME DATABASE` and enter the password.

But if you're logged into the `database` instance, it's easier (as long as you're in a directory with the right permissions):

1. `sudo -u postgres pg_dump -v -Fc -f backup.psql`

## Restoring a `.psql` database backup

1. Run `DROP SCHEMA public CASCADE; CREATE SCHEMA public;` in a database shell.
1. Run `sudo -v -u postgres psql -f BACKUP-FILENAME DATABASE`