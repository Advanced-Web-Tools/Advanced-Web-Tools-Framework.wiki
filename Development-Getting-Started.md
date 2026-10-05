# Getting started

AWT needs its PHP runtime, database schema/settings, writable storage, and an installed enabled package before a normal application request can complete. Copying a package folder alone does not register it for execution.

## Prepare the environment

Use PHP 8.2 or later for the current source: the repository declares readonly classes. Enable DOM, PDO and the production database driver, ZIP for package installation, and readline for the interactive CLI. The independent regression checks use PDO SQLite. Optional legacy URL-download code also references cURL; the active install command should be given a local ZIP path.

Configure the web server document root as `public/` and forward application paths to `public/index.php`. The root .htaccess assumes a different root/rewrite arrangement and excludes several asset paths; review it against the actual document root instead of assuming it enforces PublicResource rules. Package asset requests should reach the framework’s built-in resource controller, and PHP/configuration/storage internals should not be mapped directly as public files.

For a fresh database, inspect and import `awt_data/config/awt_db.sql` into a database created for the application. For an existing installation, apply the relevant SQL migrations under `migrations/` once; the dependency migration adds package dependency metadata, and the storage migration supplies awt_storage when absent. The wiki does not execute migrations.

Provide DB_HOSTNAME, DB_USERNAME, DB_PASSWORD, DB_NAME, and DB_TYPE through the environment or the local database configuration. DB_TYPE is the PDO driver name. PHP configuration lives in awt_config.php; directory constants come from awt_dirMap.php. Database-backed settings initialize Config lookups during bootstrap.

Ensure the PHP process can create/update framework cache/temp/compiled directories, public upload/package storage, and package installation destinations. The directory map creates directories but cannot fix permissions on an unwritable parent.

## Install an application package

Create the manifest and main.php described in [modules](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules). Put manifest.json at the archive’s package root. Use a local ZIP, run installation, then list installed packages to obtain the assigned ID. New packages default to disabled; enable the intended package explicitly.

The command loop continues after a command, so redirect stdin from /dev/null when running a single command in a script. CLI uses the same database-backed bootstrap and package initialization as the web entry point.

## Verify the environment

The independent checks described in [contributing](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Contributing) are safe starting points for framework verification. A successful version command additionally verifies real configured bootstrap, but it will execute enabled application package startup.

## Example: install and enable

From the repository root, after configuring the database and preparing Hello.zip:

```sh
php awt version < /dev/null
php awt pm install /absolute/path/Hello.zip < /dev/null
php awt pm list < /dev/null
# Replace 12 with the ID actually returned by the package list.
php awt pm enable 12 < /dev/null
php awt routes < /dev/null
```

Then request `/hello/Ada` using the web server configured above. The complete native package example is in [routing and controllers](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers).
