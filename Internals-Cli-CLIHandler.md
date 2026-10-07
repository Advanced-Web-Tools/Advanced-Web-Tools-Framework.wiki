# cli\CLIHandler

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-CLI) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [awt_src/classes/cli/CLIHandler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/CLIHandler.php) · Snapshot `8411f4287706`.

The CLI registers command objects and executes one command, then returns to a readline loop. Help and clear have special handling in the loop.

## Imports and dependencies

```php
use cli\interfaces\CLICommand;
```


## CLIHandler

### Declaration and architectural role

```php
class CLIHandler
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $commands | `private array $commands = [];` | Stores commands in format: "command" => CLICommand  @var CLICommand[] |

### Method index

| Method | Signature |
| --- | --- |
| [parseInput](#method-parseinput) | `public function parseInput(string $input): array` |
| [addCommand](#method-addcommand) | `public function addCommand(CLICommand $command): void` |
| [getCommands](#method-getcommands) | `public function getCommands(): array` |
| [execute](#method-execute) | `public function execute(string $command, array $args = []): void` |
| [help](#method-help) | `public function help(?string $command = null): void` |
| [getGlobalHelp](#method-getglobalhelp) | `private function getGlobalHelp(): string` |

<a id="method-parseinput"></a>

### `parseInput`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/CLIHandler.php#L12)

```php
public function parseInput(string $input): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$input` | `string $input` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Parse interactive input without expanding variables or executing shell syntax.

Return expressions (including local callbacks): `$parts`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Parse interactive input without expanding variables or executing shell syntax. */
    public function parseInput(string $input): array
    {
        $parts = [];
        $value = '';
        $quote = null;
        $started = false;
        $length = strlen($input);

        for ($i = 0; $i < $length; ++$i) {
            $char = $input[$i];
            if ($char === '\\' && $quote !== "'") {
                if ($i + 1 === $length) {
                    throw new \InvalidArgumentException('Incomplete escape at end of command.');
                }
                $next = $input[$i + 1];
                if ($quote === '"' && $next !== '"' && $next !== '\\') {
                    $value .= $char;
                } else {
                    $value .= $input[++$i];
                }
                $started = true;
            } elseif ($quote !== null) {
                if ($char === $quote) {
                    $quote = null;
                } else {
                    $value .= $char;
                }
            } elseif ($char === '"' || $char === "'") {
                $quote = $char;
                $started = true;
            } elseif (ctype_space($char)) {
                if ($started) {
                    $parts[] = $value;
                    $value = '';
                    $started = false;
                }
            } else {
                $value .= $char;
                $started = true;
            }
        }

        if ($quote !== null) {
            throw new \InvalidArgumentException('Unclosed quote in command.');
        }
        if ($started) {
            $parts[] = $value;
        }
        return $parts;
    }
```


</details>

<a id="method-addcommand"></a>

### `addCommand`

[Source line 71](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/CLIHandler.php#L71)

```php
public function addCommand(CLICommand $command): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$command` | `CLICommand $command` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->commands[$command->getCommand()]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function addCommand(CLICommand $command): void
    {
        $this->commands[$command->getCommand()] = $command;
    }
```


</details>

<a id="method-getcommands"></a>

### `getCommands`

[Source line 82](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/CLIHandler.php#L82)

```php
public function getCommands(): array
```


Returns list of registered command names

@return string[]

Return expressions (including local callbacks): `array_keys($this->commands)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Returns list of registered command names
     *
     * @return string[]
     */
    public function getCommands(): array
    {
        return array_keys($this->commands);
    }
```


</details>

<a id="method-execute"></a>

### `execute`

[Source line 95](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/CLIHandler.php#L95)

```php
public function execute(string $command, array $args = []): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$command` | `string $command` | * @param array $args |
| `$args` | `array $args = []` | Ordered arguments passed to the command or method. |


Execute a registered command

@param string $command
@param array $args
@return void

Delegates to `getGlobalHelp()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Execute a registered command
     *
     * @param string $command
     * @param array $args
     * @return void
     */
    public function execute(string $command, array $args = []): void
    {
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
    }
```


</details>

<a id="method-help"></a>

### `help`

[Source line 120](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/CLIHandler.php#L120)

```php
public function help(?string $command = null): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$command` | `?string $command = null` | * @return void |


Print help for a specific command or all commands

@param string|null $command
@return void

Delegates to `getGlobalHelp()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Print help for a specific command or all commands
     *
     * @param string|null $command
     * @return void
     */
    public function help(?string $command = null): void
    {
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
    }
```


</details>

<a id="method-getglobalhelp"></a>

### `getGlobalHelp`

[Source line 145](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/CLIHandler.php#L145)

```php
private function getGlobalHelp(): string
```


Return expressions (including local callbacks): `implode(PHP_EOL, $lines) . PHP_EOL`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function getGlobalHelp(): string
    {
        $lines = ['Available commands:'];
        foreach ($this->commands as $name => $cmd) {
            $lines[] = sprintf(" %-15s %s", $name, strtok($cmd->getHelp(), "\n"));
        }


        $lines[] = "\nRun: php awt <command> [args...]";
        $lines[] = "Use 'help <command>' for full command help.";


        return implode(PHP_EOL, $lines) . PHP_EOL;
    }
```


</details>

## Related types

- [cli\interfaces\CLICommand](Internals-Cli-Interfaces-CLICommand)
