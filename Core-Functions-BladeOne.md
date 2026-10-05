# BladeOne.php

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference)

## Purpose and loading

Standalone framework functions from [awt_src/classes/render/TemplateEngine/BladeOne.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/render/TemplateEngine/BladeOne.php). Loading ErrorHandler.fun.php also registers an exception handler and a fatal-error shutdown callback. getDomainName() requires initialized settings and HTTP_HOST; its result includes the configured hostname path.

## Functions

### `array_key_last()`

Runs the array_key_last operation.

```php
function array_key_last($array)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$array` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!is_array($array) || empty($array)) {
            return NULL;
        }
        return array_keys($array)[count($array) - 1];
```

</details>

## Example

```php
// The registered handler normally receives uncaught exceptions.
try {
    throw new \RuntimeException("Example failure");
} catch (\Throwable $error) {
    handle_exception($error); // CLI prints to STDERR and exits with status 1
}
```
