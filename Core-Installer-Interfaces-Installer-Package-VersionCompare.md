# `installer\package\VersionCompare`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Compares version strings for installer compatibility checks.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

**Historical duplicate:** this file declares the same namespace/name as a canonical installer file. The framework autoloader maps that name to the canonical path, not this nested tree. This page records the historical file separately; do not include both definitions in one process.

## Declaration and source

Source: [awt_src/classes/installer/interfaces/installer/package/VersionCompare.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/interfaces/installer/package/VersionCompare.php) (declaration near line 7).

```php
class VersionCompare implements IVersionCompare
```

Related contracts and collaborators (including the parent reference where available):

- [`installer\interfaces\package\IVersionCompare`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IVersionCompare)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `compare()`

Returns `version_compare($old, $new)`.

```php
public function compare(string $old, string $new): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $old` | See signature for accepted type and optional default. |
| `string $new` | See signature for accepted type and optional default. |

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return version_compare($old, $new);
```

</details>

### `compareCompatibility()`

Returns `version_compare(AWT_VERSION, $min, '>=') && (!$max &#124;&#124; version_compare(AWT_VERSION, $max, '<='))`.

```php
public function compareCompatibility(string $min, ?string $max = null): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $min` | See signature for accepted type and optional default. |
| `?string $max = null` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return version_compare(AWT_VERSION, $min, '>=') && (!$max || version_compare(AWT_VERSION, $max, '<='));
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\package;

use installer\interfaces\package\IVersionCompare;

// Integration helper: caller supplies the initialized component and inputs.
function useVersionCompare(\installer\package\VersionCompare $component, string $old, string $new): void
{
    $component->compare($old, $new);
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
