# cli\interfaces\CLICommand

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-CLI) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [awt_src/classes/cli/interfaces/CLICommand.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/interfaces/CLICommand.php) · Snapshot `8411f4287706`.

The CLI registers command objects and executes one command, then returns to a readline loop. Help and clear have special handling in the loop.

## CLICommand

### Declaration and architectural role

```php
interface CLICommand
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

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

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/interfaces/CLICommand.php#L7)

```php
public function getCommand(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-gethelp"></a>

### `getHelp`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/interfaces/CLICommand.php#L8)

```php
public function getHelp(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getarguments"></a>

### `getArguments`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/interfaces/CLICommand.php#L9)

```php
public function getArguments(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-execute"></a>

### `execute`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/interfaces/CLICommand.php#L10)

```php
public function execute(string $command, array $args = []): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$command` | `string $command` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$args` | `array $args = []` | Ordered arguments passed to the command or method. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-result"></a>

### `result`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/interfaces/CLICommand.php#L17)

```php
public function result(): string;
```


Result should be in the format:

@return string

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
