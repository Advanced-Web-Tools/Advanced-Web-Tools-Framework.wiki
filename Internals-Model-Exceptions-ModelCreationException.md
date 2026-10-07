# model\exceptions\ModelCreationException

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Models) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/model/exceptions/ModelCreationException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/exceptions/ModelCreationException.php) · Snapshot `8411f4287706`.

Models add hydration, persistence, relations, casts and attribute controls to DatabaseManager. Collections hydrate already fetched rows and provide iteration/counting.

## Imports and dependencies

```php
use exception\ExceptionBase;
```


## ModelCreationException

### Declaration and architectural role

```php
class ModelCreationException extends ExceptionBase
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [buildMessage](#method-buildmessage) | `public function buildMessage(): string` |

<a id="method-buildmessage"></a>

### `buildMessage`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/exceptions/ModelCreationException.php#L10)

```php
public function buildMessage(): string
```


Return expressions (including local callbacks): `"Model Exception: There was an error creating the model. Within {$this->context->contextName}."`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function buildMessage(): string
    {
        return "Model Exception: There was an error creating the model. Within {$this->context->contextName}.";
    }
```


</details>

## Related types

- [exception\ExceptionBase](Internals-Exception-ExceptionBase)
