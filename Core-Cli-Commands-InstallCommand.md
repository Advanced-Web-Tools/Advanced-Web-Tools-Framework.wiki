# `cli\commands\InstallCommand`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Implements the CLICommand contract for the install command: command name/help, execution, and buffered result.

## How it works

The CLI uses the same package bootstrap as web requests but skips request routing. Packages can register commands before dispatch. The handler calls execute(command,args), then prints result(). The interactive loop continues until EOF.

## Declaration and source

Source: [awt_src/classes/cli/commands/InstallCommand.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/cli/commands/InstallCommand.php) (declaration near line 7).

```php
class InstallCommand implements CLICommand
```

Related contracts and collaborators (including the parent reference where available):

- [`cli\interfaces\CLICommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Interfaces-CLICommand)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getCommand()`

Returns `'install'`.

```php
public function getCommand(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return 'install';
```

</details>

### `getHelp()`

Returns `"Installs a framework only works when awt_db.php is empty. To install arguments must be ran in the following order."`.

```php
public function getHelp(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "Installs a framework only works when awt_db.php is empty. To install arguments must be ran in the following order.";
```

</details>

### `getArguments()`

Returns `[ "<database>" => "Database type", "<host>" => "Database host", "<username>" => "Database username", "<password>" => "Database password", ]`.

```php
public function getArguments(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return [
            "<database>" => "Database type",
            "<host>" => "Database host",
            "<username>" => "Database username",
            "<password>" => "Database password",
        ];
```

</details>

### `execute()`

Runs the execute operation.

```php
public function execute(string $command, array $args = []): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $command` | See signature for accepted type and optional default. |
| `array $args = []` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// TODO: Implement execute() method.
```

</details>

### `result()`

Runs the result operation.

```php
public function result(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// TODO: Implement result() method.
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace cli\commands;

use cli\interfaces\CLICommand;

// The caller supplies an initialized InstallCommand implementation/instance.
function inspectInstallCommand(\cli\commands\InstallCommand $component): mixed
{
    return $component->getCommand();
}
```

For a complete feature workflow, see [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
