# `package\model\InstalledPackage`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Models installed package metadata and hydrates its dependency collection for runtime scheduling.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/model/InstalledPackage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/model/InstalledPackage.php) (declaration near line 7).

```php
class InstalledPackage extends Package
```

Related contracts and collaborators (including the parent reference where available):

- [`package\model\Package`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Package)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$id`

```php
public int $id;
```

Used by `getId()`, `setId()`. These operations describe how the state is initialized, read, or changed.

### `$status`

```php
public bool $status;
```

Used by `getStatus()`, `setStatus()`. These operations describe how the state is initialized, read, or changed.

### `$installation_date`

```php
public string $installation_date;
```

Used by `getInstallationDate()`, `setInstallationDate()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getId()`

Returns `$this->id`.

```php
public function getId(): int
```

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->id;
```

</details>

### `getStatus()`

Returns `$this->status`.

```php
public function getStatus(): bool
```

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->status;
```

</details>

### `getInstallationDate()`

Returns `$this->installation_date`.

```php
public function getInstallationDate(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->installation_date;
```

</details>

### `setId()`

Runs the setId operation. Updates `$this->id`.

```php
public function setId(int $id): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->id = $id;
```

</details>

### `setStatus()`

Runs the setStatus operation. Updates `$this->status`.

```php
public function setStatus(bool $status): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `bool $status` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->status = $status;
```

</details>

### `setInstallationDate()`

Runs the setInstallationDate operation. Updates `$this->installation_date`.

```php
public function setInstallationDate(string $installation_date): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $installation_date` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->installation_date = $installation_date;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\model;

use package\model\Package;

// The caller supplies an initialized InstalledPackage implementation/instance.
function inspectInstalledPackage(\package\model\InstalledPackage $component): mixed
{
    return $component->getId();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
