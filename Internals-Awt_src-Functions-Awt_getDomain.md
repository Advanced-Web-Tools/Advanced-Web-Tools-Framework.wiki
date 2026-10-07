# awt_src/functions/awt_getDomain.fun.php

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Bootstrap) · [Developer guide](Developer-Guide-Responses-and-Errors)

Source: [awt_src/functions/awt_getDomain.fun.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/functions/awt_getDomain.fun.php) · Snapshot `8411f4287706`.

Global helpers register autoloading and exception handlers or construct the application base URL from the request and settings.

## Imports and dependencies

```php
use setting\Config;
```


## getDomainName

```php
function getDomainName(): ?string
```


Return expressions (including local callbacks): `$scheme . "://" . $host . Config::getConfig("AWT", "hostname path")->getValue()`.

<details>

<summary>Function implementation</summary>



```php
function getDomainName(): ?string
{
    $scheme = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off') ? 'https' : 'http';

    $host = $_SERVER['HTTP_HOST'];
    return $scheme . "://" . $host . Config::getConfig("AWT", "hostname path")->getValue();

}
```


</details>

## Execution and global state

The script below is executed by its caller. Constants, registered callbacks, global assignments, guards, included files and their order are preserved here. Unlike class methods, entry-point execution can start the CLI loop, route a request, emit output, or terminate the process.

```php
<?php

use setting\Config;

/**
 * Function getDomainName
 * @return string|null Returns a base domain name without requested URI.
 */
function getDomainName(): ?string
{
    $scheme = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off') ? 'https' : 'http';

    $host = $_SERVER['HTTP_HOST'];
    return $scheme . "://" . $host . Config::getConfig("AWT", "hostname path")->getValue();

}
```


## Related types

- [setting\Config](Internals-Setting-Config)
