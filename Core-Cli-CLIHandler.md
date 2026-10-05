# `cli\CLIHandler`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Registers named command objects, executes them, and prints their result/help text.

## How it works

The CLI uses the same package bootstrap as web requests but skips request routing. Packages can register commands before dispatch. The handler calls execute(command,args), then prints result(). The interactive loop continues until EOF.

## Declaration and source

Source: [awt_src/classes/cli/CLIHandler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/cli/CLIHandler.php) (declaration near line 9).

```php
class CLIHandler
```

Related contracts and collaborators (including the parent reference where available):

- [`cli\interfaces\CLICommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Interfaces-CLICommand)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$commands`

```php
private array $commands = [];
```

Declared default: `[]`.

Stores commands in format: "command" => CLICommand

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `addCommand()`

Runs the addCommand operation. Updates `$this->commands[$command->getCommand()]`.

```php
public function addCommand(CLICommand $command): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `CLICommand $command` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->commands[$command->getCommand()] = $command;
```

</details>

### `getCommands()`

Returns `array_keys($this->commands)`.

```php
public function getCommands(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return array_keys($this->commands);
```

</details>

### `execute()`

Execute a registered command Uses `getGlobalHelp()`.

```php
public function execute(string $command, array $args = []): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $command` | * @param array $args |
| `array $args = []` | * @return void |

Return contract: `void`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!isset($this->commands[$command])) {
            echo "Unknown command: {$command}\n";
            echo $this->getGlobalHelp();
            return;
        }


        $cmd = $this->commands[$command];
        $cmd->execute($command, $args);
        $output = $cmd->result();

        if ($output !== '') {
            echo $output . PHP_EOL;
        }
```

</details>

### `help()`

Print help for a specific command or all commands Uses `getGlobalHelp()`.

```php
public function help(?string $command = null): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $command = null` | * @return void |

Return contract: `void`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($command === null) {
            echo $this->getGlobalHelp();
            return;
        }


        if (!isset($this->commands[$command])) {
            echo "No such command: {$command}\n";
            return;
        }


        $args = "";

        foreach ($this->commands[$command]->getArguments() as $arg => $value) {
            $args .= "\n{$arg}: {$value}";
        }


        echo $this->commands[$command]->getHelp() . PHP_EOL . "Arguments: {$args} ". PHP_EOL;
```

</details>

### `getGlobalHelp()`

Runs the getGlobalHelp operation.

```php
private function getGlobalHelp(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$lines = ['Available commands:'];
        foreach ($this->commands as $name => $cmd) {
            $lines[] = sprintf(" %-15s %s", $name, strtok($cmd->getHelp(), "\n"));
        }


        $lines[] = "\nRun: php awt <command> [args...]";
        $lines[] = "Use 'help <command>' for full command help.";


        return implode(PHP_EOL, $lines) . PHP_EOL;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace cli;

use cli\interfaces\CLICommand;

$handler = new \cli\CLIHandler();
$handler->addCommand(new \cli\commands\VersionCommand());
$handler->execute('version');
```

For a complete feature workflow, see [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
