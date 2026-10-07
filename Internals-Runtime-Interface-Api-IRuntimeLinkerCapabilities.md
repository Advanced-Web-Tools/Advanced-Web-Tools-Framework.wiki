# runtime\interface\api\IRuntimeLinkerCapabilities

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/interface/api/IRuntimeLinkerCapabilities.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeLinkerCapabilities.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## IRuntimeLinkerCapabilities

### Declaration and architectural role

```php
interface IRuntimeLinkerCapabilities extends IRuntimeBaseCapabilities
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [getLinks](#method-getlinks) | `public function getLinks(): array` |
| [createLink](#method-createlink) | `public function createLink(string $name, string $path): void` |

<a id="method-getlinks"></a>

### `getLinks`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeLinkerCapabilities.php#L20)

```php
public function getLinks(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-createlink"></a>

### `createLink`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeLinkerCapabilities.php#L22)

```php
public function createLink(string $name, string $path): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [runtime\interface\api\IRuntimeBaseCapabilities](Internals-Runtime-Interface-Api-IRuntimeBaseCapabilities)
