# installer\events\PackageInstalledEvent

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/events/PackageInstalledEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/events/PackageInstalledEvent.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use event\interfaces\IEvent;
use package\model\Package;
```


## PackageInstalledEvent

### Declaration and architectural role

```php
class PackageInstalledEvent implements IEvent
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $manifest | `private array $manifest;` | Used by `setManifest()`, `bundle()`. |
| $id | `private ?int $id = null;` | Used by `setId()`, `bundle()`. |

### Method index

| Method | Signature |
| --- | --- |
| [setManifest](#method-setmanifest) | `public function setManifest(array $manifest)` |
| [setId](#method-setid) | `public function setId(int $id)` |
| [getName](#method-getname) | `public function getName(): string` |
| [bundle](#method-bundle) | `public function bundle(): array` |

<a id="method-setmanifest"></a>

### `setManifest`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/events/PackageInstalledEvent.php#L28)

```php
public function setManifest(array $manifest)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$manifest` | `array $manifest` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->manifest`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setManifest(array $manifest)
    {
        $this->manifest = $manifest;
    }
```


</details>

<a id="method-setid"></a>

### `setId`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/events/PackageInstalledEvent.php#L33)

```php
public function setId(int $id)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


State writes: `$this->id`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setId(int $id)
    {
        $this->id = $id;
    }
```


</details>

<a id="method-getname"></a>

### `getName`

[Source line 41](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/events/PackageInstalledEvent.php#L41)

```php
public function getName(): string
```


Return expressions (including local callbacks): `"package.installed"`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function getName(): string
    {
        return "package.installed";
    }
```


</details>

<a id="method-bundle"></a>

### `bundle`

[Source line 49](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/events/PackageInstalledEvent.php#L49)

```php
public function bundle(): array
```


Return expressions (including local callbacks): `[ "manifest" => $this->manifest, "id" => $this->id ]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function bundle(): array
    {
        return [
            "manifest" => $this->manifest,
            "id" => $this->id
        ];
    }
```


</details>

## Related types

- [event\interfaces\IEvent](Internals-Event-Interfaces-IEvent)

- [package\model\Package](Internals-Package-Model-Package)
