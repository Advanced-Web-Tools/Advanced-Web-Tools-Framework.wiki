# exception\AWTException

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Errors) · [Developer guide](Developer-Guide-Responses-and-Errors)

Source: [awt_src/classes/exception/AWTException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/exception/AWTException.php) · Snapshot `8411f4287706`.

Framework exception wrappers retain the previous Throwable and attach the current context when available. Installed boot registers CLI/web renderers.

## AWTException

### Declaration and architectural role

```php
class AWTException extends ExceptionBase
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [buildMessage](#method-buildmessage) | `public function buildMessage(): string` |

<a id="method-buildmessage"></a>

### `buildMessage`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/exception/AWTException.php#L8)

```php
public function buildMessage(): string
```


Return expressions (including local callbacks): `"AWT has encountered an error. While executing within the {$this->context->contextName}."`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function buildMessage(): string
    {
        return "AWT has encountered an error. While executing within the {$this->context->contextName}.";
    }
```


</details>

## Related types

- [exception\ExceptionBase](Internals-Exception-ExceptionBase)
