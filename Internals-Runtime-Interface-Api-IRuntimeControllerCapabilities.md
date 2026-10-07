# runtime\interface\api\IRuntimeControllerCapabilities

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/interface/api/IRuntimeControllerCapabilities.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeControllerCapabilities.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## IRuntimeControllerCapabilities

### Declaration and architectural role

```php
interface IRuntimeControllerCapabilities extends IRuntimeBaseCapabilities
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [getController](#method-getcontroller) | `public function getController(string $name): \object\ObjectFactory\|\controller\Controller` |

<a id="method-getcontroller"></a>

### `getController`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/api/IRuntimeControllerCapabilities.php#L20)

```php
public function getController(string $name): \object\ObjectFactory|\controller\Controller;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [controller\Controller](Internals-Controller-Controller)

- [object\ObjectFactory](Internals-Object-ObjectFactory)

- [runtime\interface\api\IRuntimeBaseCapabilities](Internals-Runtime-Interface-Api-IRuntimeBaseCapabilities)
