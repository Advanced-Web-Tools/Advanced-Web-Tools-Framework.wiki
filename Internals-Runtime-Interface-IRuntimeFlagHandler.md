# runtime\interface\IRuntimeFlagHandler

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/interface/IRuntimeFlagHandler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeFlagHandler.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## IRuntimeFlagHandler

### Declaration and architectural role

```php
interface IRuntimeFlagHandler
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [normalize](#method-normalize) | `public function normalize(array $flags): array` |

<a id="method-normalize"></a>

### `normalize`

[Source line 5](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeFlagHandler.php#L5)

```php
public function normalize(array $flags): array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$flags` | `array $flags` | List of runtime flag cases; invalid non-enum entries fail normalization. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
