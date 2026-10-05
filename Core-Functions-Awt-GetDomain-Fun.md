# awt_getDomain.fun.php

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference)

## Purpose and loading

Standalone framework functions from [awt_src/functions/awt_getDomain.fun.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/functions/awt_getDomain.fun.php). Loading ErrorHandler.fun.php also registers an exception handler and a fatal-error shutdown callback. getDomainName() requires initialized settings and HTTP_HOST; its result includes the configured hostname path.

## Functions

### `getDomainName()`

Function getDomainName

```php
function getDomainName(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$scheme = (!empty($_SERVER['HTTPS']) && $_SERVER['HTTPS'] !== 'off') ? 'https' : 'http';

    $host = $_SERVER['HTTP_HOST'];
    return $scheme . "://" . $host . Config::getConfig("AWT", "hostname path")->getValue();
```

</details>

## Example

```php
// After web bootstrap with AWT hostname path setting initialized.
$baseUrl = getDomainName();
```
