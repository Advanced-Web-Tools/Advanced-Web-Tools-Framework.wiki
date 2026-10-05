# `vfs\storage\interfaces\IFileSystemService`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Defines the IFileSystemService contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/interfaces/IFileSystemService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/interfaces/IFileSystemService.php) (declaration near line 11).

```php
interface IFileSystemService
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `move()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function move(string $sourcePath, string $destinationPath): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sourcePath` | See signature for accepted type and optional default. |
| `string $destinationPath` | See signature for accepted type and optional default. |

Return contract: `bool`.

### `copy()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function copy(string $sourcePath, string $destinationPath): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sourcePath` | See signature for accepted type and optional default. |
| `string $destinationPath` | See signature for accepted type and optional default. |

Return contract: `bool`.

### `delete()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function delete(string $path): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `bool`.

### `rename()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function rename(string $sourcePath, string $destinationPath): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sourcePath` | See signature for accepted type and optional default. |
| `string $destinationPath` | See signature for accepted type and optional default. |

Return contract: `bool`.

### `fileSize()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function fileSize(string $path): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `int`.

### `lastModified()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function lastModified(string $path): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `int`.

### `exists()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function exists(string $path): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `bool`.

### `makeDirectory()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function makeDirectory(string $path, int $permissions = 0755, bool $recursive = true): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |
| `int $permissions = 0755` | See signature for accepted type and optional default. |
| `bool $recursive = true` | See signature for accepted type and optional default. |

Return contract: `bool`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage\interfaces;

// Integration helper: caller supplies the initialized component and inputs.
function useIFileSystemService(\vfs\storage\interfaces\IFileSystemService $component, string $sourcePath, string $destinationPath): void
{
    $component->move($sourcePath, $destinationPath);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
