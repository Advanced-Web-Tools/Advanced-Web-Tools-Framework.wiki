# `packages\installer\interface\IPackageInstall`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IPackageInstall contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/installer/interface/IPackageInstall.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/installer/interface/IPackageInstall.php) (declaration near line 5).

```php
interface IPackageInstall
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `postInstall()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function postInstall(int $packageID, string $packageName): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $packageID` | See signature for accepted type and optional default. |
| `string $packageName` | See signature for accepted type and optional default. |

Return contract: `bool`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\installer\interface;

// Integration helper: caller supplies the initialized component and inputs.
function useIPackageInstall(\packages\installer\interface\IPackageInstall $component, int $packageID, string $packageName): void
{
    $component->postInstall($packageID, $packageName);
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
