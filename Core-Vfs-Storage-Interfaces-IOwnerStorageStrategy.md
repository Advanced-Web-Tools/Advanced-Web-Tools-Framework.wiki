# `vfs\storage\interfaces\IOwnerStorageStrategy`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Defines the IOwnerStorageStrategy contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/interfaces/IOwnerStorageStrategy.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/interfaces/IOwnerStorageStrategy.php) (declaration near line 18).

```php
interface IOwnerStorageStrategy
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\storage\StorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageEntry)
- [`vfs\storage\enums\EOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Enums-EOwnerType)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `supports()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function supports(): EOwnerType
```

Return contract: `EOwnerType`.

### `register()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function register(StorageEntry $entry, string $ownerName): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |
| `string $ownerName` | See signature for accepted type and optional default. |

Return contract: `bool`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage\interfaces;

use vfs\storage\StorageEntry;
use vfs\storage\enums\EOwnerType;

// Integration helper: caller supplies the initialized component and inputs.
function useIOwnerStorageStrategy(\vfs\storage\interfaces\IOwnerStorageStrategy $component): void
{
    $component->supports();
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
