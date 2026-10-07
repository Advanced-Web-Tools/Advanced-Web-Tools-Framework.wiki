# cli\commands\HelloCommand

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-CLI) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [awt_src/classes/cli/commands/HelloCommand.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/HelloCommand.php) · Snapshot `8411f4287706`.

The CLI registers command objects and executes one command, then returns to a readline loop. Help and clear have special handling in the loop.

## Imports and dependencies

```php
use cli\interfaces\CLICommand;
```


## HelloCommand

### Declaration and architectural role

```php
class HelloCommand implements CLICommand
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $lastResult | `private string $lastResult = '';` | Used by `execute()`, `result()`. |

### Method index

| Method | Signature |
| --- | --- |
| [getCommand](#method-getcommand) | `public function getCommand(): string` |
| [getHelp](#method-gethelp) | `public function getHelp(): string` |
| [getArguments](#method-getarguments) | `public function getArguments(): array` |
| [execute](#method-execute) | `public function execute(string $command, array $args = []): void` |
| [result](#method-result) | `public function result(): string` |

<a id="method-getcommand"></a>

### `getCommand`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/HelloCommand.php#L15)

```php
public function getCommand(): string
```


Return expressions (including local callbacks): `'hello'`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getCommand(): string
    {
        return 'hello';
    }
```


</details>

<a id="method-gethelp"></a>

### `getHelp`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/HelloCommand.php#L21)

```php
public function getHelp(): string
```


Return expressions (including local callbacks): `"hello [name]\nPrints 'Hello <name>' or 'Hello World' if name not given."`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getHelp(): string
    {
        return "hello [name]\nPrints 'Hello <name>' or 'Hello World' if name not given.";
    }
```


</details>

<a id="method-getarguments"></a>

### `getArguments`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/HelloCommand.php#L27)

```php
public function getArguments(): array
```


Return expressions (including local callbacks): `['name' => 'optional name to greet']`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getArguments(): array
    {
        return ['name' => 'optional name to greet'];
    }
```


</details>

<a id="method-execute"></a>

### `execute`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/HelloCommand.php#L33)

```php
public function execute(string $command, array $args = []): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$command` | `string $command` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$args` | `array $args = []` | Ordered arguments passed to the command or method. |


State writes: `$this->lastResult`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function execute(string $command, array $args = []): void
    {
        $name = $args[0] ?? 'World';
        $this->lastResult = "Hello {$name}!";
    }
```


</details>

<a id="method-result"></a>

### `result`

[Source line 40](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/HelloCommand.php#L40)

```php
public function result(): string
```


Return expressions (including local callbacks): `$this->lastResult`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function result(): string
    {
        return $this->lastResult;
    }
```


</details>

## Related types

- [cli\interfaces\CLICommand](Internals-Cli-Interfaces-CLICommand)
