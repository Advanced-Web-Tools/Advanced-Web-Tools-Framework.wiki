# `cli\commands\ClearCommand`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Implements the CLICommand contract for the clear command: command name/help, execution, and buffered result.

## How it works

The CLI uses the same package bootstrap as web requests but skips request routing. Packages can register commands before dispatch. The handler calls execute(command,args), then prints result(). The interactive loop continues until EOF.

## Declaration and source

Source: [awt_src/classes/cli/commands/ClearCommand.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/cli/commands/ClearCommand.php) (declaration near line 10).

```php
class ClearCommand implements CLICommand
```

Related contracts and collaborators (including the parent reference where available):

- [`cli\interfaces\CLICommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Interfaces-CLICommand)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$lastResult`

```php
private string $lastResult = '';
```

Declared default: `''`.

Used by `execute()`, `result()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getCommand()`

Returns `'clear'`.

```php
public function getCommand(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return 'clear';
```

</details>

### `getHelp()`

Returns `"Clears the console screen\n"`.

```php
public function getHelp(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "Clears the console screen\n";
```

</details>

### `getArguments()`

Returns `[]`.

```php
public function getArguments(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return [];
```

</details>

### `execute()`

Runs the execute operation. Updates `$this->lastResult`.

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
$this->lastResult = "\033[2J\033[;H";
```

</details>

### `result()`

Returns `$this->lastResult`.

```php
public function result(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->lastResult;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace cli\commands;

use cli\interfaces\CLICommand;

// The caller supplies an initialized ClearCommand implementation/instance.
function inspectClearCommand(\cli\commands\ClearCommand $component): mixed
{
    return $component->getCommand();
}
```

For a complete feature workflow, see [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
