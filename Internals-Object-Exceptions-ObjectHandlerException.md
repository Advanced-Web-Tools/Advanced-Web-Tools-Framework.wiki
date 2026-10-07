# object\exceptions\ObjectHandlerException

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Objects) · [Developer guide](Developer-Guide-Events-and-Objects)

Source: [awt_src/classes/object/exceptions/ObjectHandlerException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/object/exceptions/ObjectHandlerException.php) · Snapshot `8411f4287706`.

ObjectFactory configures lazy instances by file/class, constructor arguments, properties and ordered method calls. ObjectHandler chooses a concrete class declared by a file.

## Imports and dependencies

```php
use exception\ExceptionBase;
```


## ObjectHandlerException

### Declaration and architectural role

```php
class ObjectHandlerException extends ExceptionBase
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [buildMessage](#method-buildmessage) | `public function buildMessage(): string` |

<a id="method-buildmessage"></a>

### `buildMessage`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/object/exceptions/ObjectHandlerException.php#L9)

```php
public function buildMessage(): string
```


Return expressions (including local callbacks): `"Object Handler Exception: There was an error creating the object. Within {$this->context->contextName}."`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function buildMessage(): string
    {
        return "Object Handler Exception: There was an error creating the object. Within {$this->context->contextName}.";
    }
```


</details>

## Related types

- [exception\ExceptionBase](Internals-Exception-ExceptionBase)
