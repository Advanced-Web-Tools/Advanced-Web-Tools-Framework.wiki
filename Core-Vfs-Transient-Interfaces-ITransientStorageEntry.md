# `vfs\transient\interfaces\ITransientStorageEntry`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Defines the ITransientStorageEntry contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/transient/interfaces/ITransientStorageEntry.php) (declaration near line 7).

```php
interface ITransientStorageEntry
```

Related contracts and collaborators (including the parent reference where available):

- [`vfs\transient\enums\ETransientType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-Enums-ETransientType)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `refresh()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function refresh(): self
```

Return contract: `self`.

### `loadContent()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function loadContent(): self
```

Return contract: `self`.

### `write()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function write(string|array $content): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string&#124;array $content` | See signature for accepted type and optional default. |

Return contract: `self`.

### `delete()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function delete(): bool
```

Return contract: `bool`.

### `getName()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getName(): string
```

Return contract: `string`.

### `getPath()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getPath(): string
```

Return contract: `string`.

### `getLastModified()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getLastModified(): int
```

Return contract: `int`.

### `__toString()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function __toString(): string
```

Return contract: `string`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\transient\interfaces;

use vfs\transient\enums\ETransientType;

// The caller supplies an initialized ITransientStorageEntry implementation/instance.
function inspectITransientStorageEntry(\vfs\transient\interfaces\ITransientStorageEntry $component): mixed
{
    return $component->getName();
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
