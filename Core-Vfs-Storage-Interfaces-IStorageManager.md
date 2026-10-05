# `vfs\storage\interfaces\IStorageManager`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Defines the IStorageManager contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/interfaces/IStorageManager.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/interfaces/IStorageManager.php) (declaration near line 13).

```php
interface IStorageManager
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\storage\StorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageEntry)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `get()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function get(int $id): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: `StorageEntry`.

### `move()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function move(int $id, string $location): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |
| `string $location` | See signature for accepted type and optional default. |

Return contract: `bool`.

### `delete()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function delete(int $id): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: `bool`.

### `rename()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function rename(int $id, string $name): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `bool`.

### `copy()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function copy(int $id): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: `StorageEntry`.

### `registerLocal()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function registerLocal(StorageEntry $entry, string $ownerName): bool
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

// Integration helper: caller supplies the initialized component and inputs.
function useIStorageManager(\vfs\storage\interfaces\IStorageManager $component, int $id): void
{
    $component->get($id);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
