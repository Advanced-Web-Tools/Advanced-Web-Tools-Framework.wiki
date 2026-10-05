# `cli\commands\PackageManager\Manage`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Package-management helper; consult its declared methods for the currently implemented operations.

## How it works

The CLI uses the same package bootstrap as web requests but skips request routing. Packages can register commands before dispatch. The handler calls execute(command,args), then prints result(). The interactive loop continues until EOF.

## Declaration and source

Source: [awt_src/classes/cli/commands/PackageManager/Manage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/cli/commands/PackageManager/Manage.php) (declaration near line 7).

```php
readonly class Manage
```

Related contracts and collaborators (including the parent reference where available):

- [`package\model\repository\interfaces\IPackageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Repository-Interfaces-IPackageRepository)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$packageRepository`

```php
private IPackageRepository $packageRepository;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$packageId`

```php
private int $packageId;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        private IPackageRepository $packageRepository,
        private int $packageId
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private IPackageRepository $packageRepository` | See signature for accepted type and optional default. |
| `private int $packageId` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace cli\commands\PackageManager;

use package\model\repository\interfaces\IPackageRepository;

// Build the value/component from explicit caller-provided inputs.
function createManage(IPackageRepository $packageRepository, int $packageId): \cli\commands\PackageManager\Manage
{
    return new \cli\commands\PackageManager\Manage($packageRepository, $packageId);
}
```

For a complete feature workflow, see [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
