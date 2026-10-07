# installer\package\VerifyManifest

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/package/VerifyManifest.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyManifest.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use installer\interfaces\package\IVerifyManifest;
use RuntimeException;
```


## VerifyManifest

### Declaration and architectural role

```php
class VerifyManifest implements IVerifyManifest
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $manifest | `private array $manifest;` | Used by `__construct()`, `verify()`. |
| $verificationList | `private array $verificationList = [];` | Used by `addKey()`, `addKeyWithType()`, `verify()`. |
| Constructor-promoted | `public function __construct(array $manifest)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(array $manifest)` |
| [addKey](#method-addkey) | `public function addKey(string $key): IVerifyManifest` |
| [addKeyWithType](#method-addkeywithtype) | `public function addKeyWithType(string $key, string $type): IVerifyManifest` |
| [verify](#method-verify) | `public function verify(): bool` |

<a id="method-__construct"></a>

### `__construct`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyManifest.php#L14)

```php
public function __construct(array $manifest)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$manifest` | `array $manifest` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->manifest`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(array $manifest)
    {
        $this->manifest = $manifest;
    }
```


</details>

<a id="method-addkey"></a>

### `addKey`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyManifest.php#L23)

```php
public function addKey(string $key): IVerifyManifest
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$key` | `string $key` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->verificationList[$key]`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function addKey(string $key): IVerifyManifest
    {
        $this->verificationList[$key] = "*";
        return $this;
    }
```


</details>

<a id="method-addkeywithtype"></a>

### `addKeyWithType`

[Source line 32](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyManifest.php#L32)

```php
public function addKeyWithType(string $key, string $type): IVerifyManifest
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$key` | `string $key` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$type` | `string $type` | Expected class/type or enum selection according to the signature. |


State writes: `$this->verificationList[$key]`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function addKeyWithType(string $key, string $type): IVerifyManifest
    {
        $this->verificationList[$key] = $type;
        return $this;
    }
```


</details>

<a id="method-verify"></a>

### `verify`

[Source line 41](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyManifest.php#L41)

```php
public function verify(): bool
```


Return expressions (including local callbacks): `true`.

Explicit exceptions: `RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function verify(): bool
    {
        foreach ($this->verificationList as $key => $type) {
            if (!array_key_exists($key, $this->manifest)) {
                throw new RuntimeException("Manifest key not found: {$key}");
            }
            if ($type === '*') {
                continue;
            }
            $normalized = match ($type) {
                'bool'  => 'boolean',
                'int'   => 'integer',
                'float' => 'double',
                default => $type,
            };
            if (gettype($this->manifest[$key]) !== $normalized) {
                throw new RuntimeException("Manifest key type mismatch: {$key} expected {$type}, got " . gettype($this->manifest[$key]));
            }
        }
        return true;
    }
```


</details>

## Related types

- [installer\interfaces\package\IVerifyManifest](Internals-Installer-Interfaces-Package-IVerifyManifest)
