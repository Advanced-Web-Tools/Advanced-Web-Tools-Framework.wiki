# bootstrap/settings/settings.php

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Bootstrap) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [bootstrap/settings/settings.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/bootstrap/settings/settings.php) · Snapshot `8411f4287706`.

Bootstrap scripts wire globals, constants and collaborators in a defined order. These files are executable entry points rather than a reusable class API.

## Imports and dependencies

```php
use setting\Settings;
use setting\Config;
```


## Execution and global state

The script below is executed by its caller. Constants, registered callbacks, global assignments, guards, included files and their order are preserved here. Unlike class methods, entry-point execution can start the CLI loop, route a request, emit output, or terminate the process.

```php
<?php
use setting\Settings;
use setting\Config;
$settings = new Settings();

$settings->fetchSettings()->initSettings();

if (defined("SETT_AWT_WEBSITE_NAME")) {
    $val = Config::getConfig("AWT", "website name")->getValue();
    define("WEB_NAME", $val);
} else {
    define("WEB_NAME", "AWT");
}

return $settings;
```


## Related types

- [setting\Config](Internals-Setting-Config)

- [setting\Settings](Internals-Setting-Settings)
