# `cli\commands\PackageManager\PackageList`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Placeholder for package-list functionality; this declaration currently has no own members.

## How it works

The CLI uses the same package bootstrap as web requests but skips request routing. Packages can register commands before dispatch. The handler calls execute(command,args), then prints result(). The interactive loop continues until EOF.

## Declaration and source

Source: [awt_src/classes/cli/commands/PackageManager/PackageList.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/cli/commands/PackageManager/PackageList.php) (declaration near line 5).

```php
class PackageList
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

No methods are declared directly.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace cli\commands\PackageManager;

// Placeholder declaration; no operations are currently implemented.
$placeholder = new \cli\commands\PackageManager\PackageList();
```

For a complete feature workflow, see [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
