# `vfs\storage\interfaces\IStorageRepository`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Defines the IStorageRepository contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/interfaces/IStorageRepository.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/interfaces/IStorageRepository.php) (declaration near line 15).

```php
interface IStorageRepository
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\storage\StorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageEntry)
- [`vfs\storage\enums\EOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Enums-EOwnerType)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `fetchAll()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function fetchAll(): array
```

Return contract: `array`.

### `fetchById()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function fetchById(int $id): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: `StorageEntry`.

### `fetchByOwner()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function fetchByOwner(int $ownerId): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $ownerId` | See signature for accepted type and optional default. |

Return contract: `array`.

### `fetchByName()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function fetchByName(string $name): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `array`.

### `fetchByOwnerType()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function fetchByOwnerType(EOwnerType $ownerType): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `EOwnerType $ownerType` | See signature for accepted type and optional default. |

Return contract: `array`.

### `fetchByOwnerTypeAndOwner()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function fetchByOwnerTypeAndOwner(EOwnerType $ownerType, int $ownerId): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `EOwnerType $ownerType` | See signature for accepted type and optional default. |
| `int $ownerId` | See signature for accepted type and optional default. |

Return contract: `array`.

### `fetchByOwnerAndName()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function fetchByOwnerAndName(int $ownerId, string $name): ?StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $ownerId` | See signature for accepted type and optional default. |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?StorageEntry`.

### `create()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function create(StorageEntry $entry): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |

Return contract: `StorageEntry`.

### `update()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function update(StorageEntry $entry): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |

Return contract: `bool`.

### `delete()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function delete(StorageEntry $entry): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |

Return contract: `bool`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage\interfaces;

use vfs\storage\StorageEntry;
use vfs\storage\enums\EOwnerType;

// Integration helper: caller supplies the initialized component and inputs.
function useIStorageRepository(\vfs\storage\interfaces\IStorageRepository $component): void
{
    $component->fetchAll();
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
