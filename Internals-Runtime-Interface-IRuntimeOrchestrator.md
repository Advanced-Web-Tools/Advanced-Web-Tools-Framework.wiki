# runtime\interface\IRuntimeOrchestrator

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/interface/IRuntimeOrchestrator.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeOrchestrator.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## IRuntimeOrchestrator

### Declaration and architectural role

```php
interface IRuntimeOrchestrator
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [getRuntimes](#method-getruntimes) | `public function getRuntimes(): array` |
| [run](#method-run) | `public function run(): array` |

<a id="method-getruntimes"></a>

### `getRuntimes`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeOrchestrator.php#L20)

```php
public function getRuntimes(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-run"></a>

### `run`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeOrchestrator.php#L21)

```php
public function run(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
