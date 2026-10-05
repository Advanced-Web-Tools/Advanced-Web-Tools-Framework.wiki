# `vfs\transient\interfaces\ITransientStorage`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Defines the ITransientStorage contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/transient/interfaces/ITransientStorage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/transient/interfaces/ITransientStorage.php) (declaration near line 7).

```php
interface ITransientStorage
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\transient\enums\ETransientType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Enums-ETransientType)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `setPool()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setPool(string $pool): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $pool` | See signature for accepted type and optional default. |

Return contract: `self`.

### `setSubPool()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setSubPool(string $subPool): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $subPool` | See signature for accepted type and optional default. |

Return contract: `self`.

### `getFile()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getFile(string $name): ?ITransientStorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?ITransientStorageEntry`.

### `createFile()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function createFile(
        string $name,
        ETransientType $type,
        string|array $content
    ): ITransientStorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `ETransientType $type` | See signature for accepted type and optional default. |
| `string&#124;array $content` | See signature for accepted type and optional default. |

Return contract: `ITransientStorageEntry`.

### `deleteFile()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function deleteFile(ITransientStorageEntry $file): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorageEntry $file` | See signature for accepted type and optional default. |

Return contract: `bool`.

### `renameFile()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function renameFile(
        ITransientStorageEntry $file,
        string $newName
    ): ITransientStorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorageEntry $file` | See signature for accepted type and optional default. |
| `string $newName` | See signature for accepted type and optional default. |

Return contract: `ITransientStorageEntry`.

### `moveFile()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function moveFile(
        ITransientStorageEntry $file,
        string $newPool
    ): ITransientStorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorageEntry $file` | See signature for accepted type and optional default. |
| `string $newPool` | See signature for accepted type and optional default. |

Return contract: `ITransientStorageEntry`.

### `copyFile()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function copyFile(
        ITransientStorageEntry $file,
        string $newName
    ): ITransientStorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ITransientStorageEntry $file` | See signature for accepted type and optional default. |
| `string $newName` | See signature for accepted type and optional default. |

Return contract: `ITransientStorageEntry`.

### `getFiles()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getFiles(): array
```

Return contract: `array`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\transient\interfaces;

use vfs\transient\enums\ETransientType;

// The caller supplies an initialized ITransientStorage implementation/instance.
function inspectITransientStorage(\vfs\transient\interfaces\ITransientStorage $component): mixed
{
    return $component->getFiles();
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
