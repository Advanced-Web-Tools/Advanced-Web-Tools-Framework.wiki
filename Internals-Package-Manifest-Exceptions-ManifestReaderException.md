# package\manifest\exceptions\ManifestReaderException

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/manifest/exceptions/ManifestReaderException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/exceptions/ManifestReaderException.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## Imports and dependencies

```php
use exception\ExceptionBase;
```


## ManifestReaderException

### Declaration and architectural role

```php
class ManifestReaderException extends ExceptionBase
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
|  | `";` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| Constructor-promoted | `public readonly string $name` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `public readonly string $path` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( public readonly string $name, public readonly string $path )` |
| [buildMessage](#method-buildmessage) | `public function buildMessage(): string` |

<a id="method-__construct"></a>

### `__construct`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/exceptions/ManifestReaderException.php#L10)

```php
public function __construct(
        public readonly string $name,
        public readonly string $path
    )
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `public readonly string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$path` | `public readonly string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(
        public readonly string $name,
        public readonly string $path
    )
    {
        parent::__construct();
    }
```


</details>

<a id="method-buildmessage"></a>

### `buildMessage`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/manifest/exceptions/ManifestReaderException.php#L18)

```php
public function buildMessage(): string
```


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function buildMessage(): string
    {
        return "Manifest Reader Exception: There was an error reading the manifest file. {$this->name} at {$this->path}}
```


</details>

## Related types

- [exception\ExceptionBase](Internals-Exception-ExceptionBase)
