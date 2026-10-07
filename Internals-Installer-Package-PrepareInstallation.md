# installer\package\PrepareInstallation

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/package/PrepareInstallation.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PrepareInstallation.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use installer\interfaces\package\IPrepareInstallation;
use installer\interfaces\package\IVerifyManifest;
use installer\interfaces\package\IVerifyStructure;
```


## PrepareInstallation

### Declaration and architectural role

```php
readonly class PrepareInstallation implements IPrepareInstallation
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private IVerifyManifest $manifestVerifier` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private IVerifyStructure $structureVerifier` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private IVerifyManifest $manifestVerifier, private IVerifyStructure $structureVerifier, )` |
| [prepare](#method-prepare) | `public function prepare(): IPrepareInstallation` |
| [verify](#method-verify) | `public function verify(): bool` |

<a id="method-__construct"></a>

### `__construct`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PrepareInstallation.php#L12)

```php
public function __construct(
        private IVerifyManifest $manifestVerifier,
        private IVerifyStructure $structureVerifier,
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$manifestVerifier` | `private IVerifyManifest $manifestVerifier` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$structureVerifier` | `private IVerifyStructure $structureVerifier` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-prepare"></a>

### `prepare`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PrepareInstallation.php#L20)

```php
public function prepare(): IPrepareInstallation
```


Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function prepare(): IPrepareInstallation
    {
        $this->manifestVerifier
            ->addKey("name")
            ->addKey("version")
            ->addKey("type")
            ->addKey("minimum_awt_version");

        $this->structureVerifier
            ->addFile("main.php");

        return $this;
    }
```


</details>

<a id="method-verify"></a>

### `verify`

[Source line 37](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PrepareInstallation.php#L37)

```php
public function verify(): bool
```


Return expressions (including local callbacks): `false`; `$this->manifestVerifier->verify()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function verify(): bool
    {
        $res = $this->structureVerifier->verify();
        if (!$res) {
            return false;
        }
        return $this->manifestVerifier->verify();
    }
```


</details>

## Related types

- [installer\interfaces\package\IPrepareInstallation](Internals-Installer-Interfaces-Package-IPrepareInstallation)

- [installer\interfaces\package\IVerifyManifest](Internals-Installer-Interfaces-Package-IVerifyManifest)

- [installer\interfaces\package\IVerifyStructure](Internals-Installer-Interfaces-Package-IVerifyStructure)
