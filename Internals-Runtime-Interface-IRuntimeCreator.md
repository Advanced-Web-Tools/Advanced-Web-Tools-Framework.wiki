# runtime\interface\IRuntimeCreator

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/interface/IRuntimeCreator.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeCreator.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use package\model\InstalledPackage;
```


## IRuntimeCreator

### Declaration and architectural role

```php
interface IRuntimeCreator
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [create](#method-create) | `public function create(InstalledPackage $packages): IRuntime` |

<a id="method-create"></a>

### `create`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntimeCreator.php#L22)

```php
public function create(InstalledPackage $packages): IRuntime;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packages` | `InstalledPackage $packages` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [package\model\InstalledPackage](Internals-Package-Model-InstalledPackage)
