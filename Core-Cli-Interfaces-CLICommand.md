# `cli\interfaces\CLICommand`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Defines the CLICommand contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

The CLI uses the same package bootstrap as web requests but skips request routing. Packages can register commands before dispatch. The handler calls execute(command,args), then prints result(). The interactive loop continues until EOF.

## Declaration and source

Source: [awt_src/classes/cli/interfaces/CLICommand.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/cli/interfaces/CLICommand.php) (declaration near line 5).

```php
interface CLICommand
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getCommand()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getCommand(): string
```

Return contract: `string`.

### `getHelp()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getHelp(): string
```

Return contract: `string`.

### `getArguments()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getArguments(): array
```

Return contract: `array`.

### `execute()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function execute(string $command, array $args = []): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $command` | See signature for accepted type and optional default. |
| `array $args = []` | See signature for accepted type and optional default. |

Return contract: `void`.

### `result()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function result(): string
```

Return contract: `string`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace cli\interfaces;

// The caller supplies an initialized CLICommand implementation/instance.
function inspectCLICommand(\cli\interfaces\CLICommand $component): mixed
{
    return $component->getCommand();
}
```

For a complete feature workflow, see [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
