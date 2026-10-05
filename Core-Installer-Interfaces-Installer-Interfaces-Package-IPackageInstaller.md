# `installer\interfaces\package\IPackageInstaller`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IPackageInstaller contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

**Historical duplicate:** this file declares the same namespace/name as a canonical installer file. The framework autoloader maps that name to the canonical path, not this nested tree. This page records the historical file separately; do not include both definitions in one process.

## Declaration and source

Source: [awt_src/classes/installer/interfaces/installer/interfaces/package/IPackageInstaller.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/interfaces/installer/interfaces/package/IPackageInstaller.php) (declaration near line 7).

```php
interface IPackageInstaller
```

Related contracts and collaborators (including the parent reference where available):

- [`packages\exceptions\RuntimeException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Exceptions-RuntimeException)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `install()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function install(): bool
```

Return contract: `bool`.

### `execute()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function execute(): bool
```

Return contract: `bool`.

Source PHPDoc declares: `RuntimeException`. Refer to the implementation below for the actual branches.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\interfaces\package;

use packages\exceptions\RuntimeException;

// Integration helper: caller supplies the initialized component and inputs.
function useIPackageInstaller(\installer\interfaces\package\IPackageInstaller $component): void
{
    $component->install();
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
