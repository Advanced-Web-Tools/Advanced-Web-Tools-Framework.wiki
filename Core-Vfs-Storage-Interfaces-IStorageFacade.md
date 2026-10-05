# `vfs\storage\interfaces\IStorageFacade`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Defines the IStorageFacade contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/interfaces/IStorageFacade.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/interfaces/IStorageFacade.php) (declaration near line 15).

```php
interface IStorageFacade
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\storage\StorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageEntry)
- [`vfs\storage\enums\EOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Enums-EOwnerType)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `upload()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function upload(
        array      $file,
        EOwnerType $ownerType,
        ?int       $ownerId   = null,
        ?string    $ownerName = null,
        ?string    $middleware = null
    ): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $file` | A single entry from $_FILES (e.g. $_FILES['avatar']). |
| `EOwnerType $ownerType` | The owner type to register the file under. |
| `?int $ownerId = null` | Optional owner ID to associate with the entry. |
| `?string $ownerName = null` | Optional owner name used to resolve the storage path. |
| `?string $middleware = null` | Optional middleware identifier stored on the entry. |

Return contract: `StorageEntry`.

Source PHPDoc declares: `\InvalidArgumentException`, `\RuntimeException`. Refer to the implementation below for the actual branches.

### `uploadMultiple()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function uploadMultiple(
        array      $files,
        EOwnerType $ownerType,
        ?int       $ownerId   = null,
        ?string    $ownerName = null,
        ?string    $middleware = null
    ): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $files` | Array of individual file arrays. |
| `EOwnerType $ownerType` | The owner type to register each file under. |
| `?int $ownerId = null` | Optional owner ID shared across all entries. |
| `?string $ownerName = null` | Optional owner name shared across all entries. |
| `?string $middleware = null` | Optional middleware identifier stored on each entry. |

Return contract: `array`.

Source PHPDoc declares: `\InvalidArgumentException`, `\RuntimeException`. Refer to the implementation below for the actual branches.

### `download()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function download(int $id, string $disposition = 'attachment'): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | The StorageEntry ID to download. |
| `string $disposition = 'attachment'` | 'attachment' (force download) or 'inline' (browser preview). |

Return contract: `void`.

Source PHPDoc declares: `\RuntimeException`. Refer to the implementation below for the actual branches.

### `normaliseMultiFileArray()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function normaliseMultiFileArray(array $filesEntry): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $filesEntry` | A raw $_FILES entry for a multi-file input. |

Return contract: `array`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage\interfaces;

use vfs\storage\StorageEntry;
use vfs\storage\enums\EOwnerType;

// Integration helper: caller supplies the initialized component and inputs.
function useIStorageFacade(\vfs\storage\interfaces\IStorageFacade $component, array      $file, EOwnerType $ownerType, ?int       $ownerId   = null, ?string    $ownerName = null, ?string    $middleware = null): void
{
    $component->upload($file, $ownerType, $ownerId, $ownerName, $middleware);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
