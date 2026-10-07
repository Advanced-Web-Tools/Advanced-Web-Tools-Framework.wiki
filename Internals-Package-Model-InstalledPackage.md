# package\model\InstalledPackage

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/model/InstalledPackage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/InstalledPackage.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## Imports and dependencies

```php
use package\model\Package;
```


## InstalledPackage

### Declaration and architectural role

```php
class InstalledPackage extends Package
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $id | `public int $id;` | Used by `getInfo()`, `getId()`, `setId()`. |
| $status | `public bool $status = false;` | Used by `getInfo()`, `getStatus()`, `setStatus()`. |

### Method index

| Method | Signature |
| --- | --- |
| [getInfo](#method-getinfo) | `public function getInfo(): array` |
| [getId](#method-getid) | `public function getId(): int` |
| [getStatus](#method-getstatus) | `public function getStatus(): bool` |
| [setId](#method-setid) | `public function setId(int $id): void` |
| [setStatus](#method-setstatus) | `public function setStatus(bool $status): void` |

<a id="method-getinfo"></a>

### `getInfo`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/InstalledPackage.php#L12)

```php
public function getInfo(): array
```


Return expressions (including local callbacks): `array_merge(parent::getInfo(), [ 'id' => $this->id, 'status' => $this->status ? 'Active' : 'Disabled', ])`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getInfo(): array
    {
        return array_merge(parent::getInfo(), [
            'id' => $this->id,
            'status' => $this->status ? 'Active' : 'Disabled',
        ]);
    }
```


</details>

<a id="method-getid"></a>

### `getId`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/InstalledPackage.php#L20)

```php
public function getId(): int
```


Return expressions (including local callbacks): `$this->id`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getId(): int
    {
        return $this->id;
    }
```


</details>

<a id="method-getstatus"></a>

### `getStatus`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/InstalledPackage.php#L25)

```php
public function getStatus(): bool
```


Return expressions (including local callbacks): `$this->status`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getStatus(): bool
    {
        return $this->status;
    }
```


</details>

<a id="method-setid"></a>

### `setId`

[Source line 30](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/InstalledPackage.php#L30)

```php
public function setId(int $id): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


State writes: `$this->id`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setId(int $id): void
    {
        $this->id = $id;
    }
```


</details>

<a id="method-setstatus"></a>

### `setStatus`

[Source line 35](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/InstalledPackage.php#L35)

```php
public function setStatus(bool $status): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$status` | `bool $status` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->status`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setStatus(bool $status): void
    {
        $this->status = $status;
    }
```


</details>

## Related types

- [package\model\Package](Internals-Package-Model-Package)
