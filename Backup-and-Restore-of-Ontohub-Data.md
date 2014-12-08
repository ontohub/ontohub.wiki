We have a backup script in `script/backup` that backs up all the data of the Ontohub instance or restores a backup.

# Backing up
To create a backup, simply run `script/backup create`.

What happens is:
* It enables the maintenance mode, which deactivates the Ontohub instance (by creating the file `data/maintenance.txt`). This way, the data gets frozen and the backup will have a consistent state.
* It creates a folder like `2014-12-06_20-06-37` in `/home/ontohub/ontohub_data_backup` on a production machine or in `ontohub/tmp/backup` on a development machine.
* In that folder, there is a `ontohub_repositories.tar.gz` created with the repository data inside.
* Also, a `ontohub_sql_dump.postgresql` file is created, which is a compressed PostgreSQL dump.
* The maintenance mode is deactivated (by deleting the `data/maintenance.txt`).

# Restoring
To restore a previously created backup, run `script/backup restore 2014-12-06_20-06-37` (use your own backup name - it is a folder from the abovementioned backup directory)

What happens is:
* It enables the maintenance mode.
* The PostgreSQL dump `ontohub_sql_dump.postgresql` is restored.
* The current (pre-restore) repositories are moved to a temporary directory (it will be printed to stdout). This is done because the admin can do something with the repositories if restore fails.
* The repository archive `ontohub_repositories.tar.gz` is extracted to the Ontohub instance. This is first tried with `sudo` because the permissions/file mode are only restored if executed with super user rights. If canceled (Crtl+C) or the wrong password is entered, it is extracted without `sudo`.
* The repositories which were moved to a temporary directory are deleted.
* The maintenance mode is deactivated.