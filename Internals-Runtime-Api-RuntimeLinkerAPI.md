# runtime\api\RuntimeLinkerAPI

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/api/RuntimeLinkerAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeLinkerAPI.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use runtime\enums\ERuntimeFlags;
use runtime\interface\api\IRuntimeLinkerCapabilities;
```


## RuntimeLinkerAPI

### Declaration and architectural role

```php
abstract class RuntimeLinkerAPI extends RuntimeAPI implements IRuntimeLinkerCapabilities
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $links | `public array $links = [];` | Used by `getLinks()`, `createLink()`. |

### Method index

| Method | Signature |
| --- | --- |
| [environmentSetup](#method-environmentsetup) | `public function environmentSetup(): void` |
| [getLinks](#method-getlinks) | `public function getLinks(): array` |
| [createLink](#method-createlink) | `public function createLink(string $name, string $path): void` |

<a id="method-environmentsetup"></a>

### `environmentSetup`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeLinkerAPI.php#L8)

```php
public function environmentSetup(): void
```


Delegates to `setRuntimeFlag()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function environmentSetup(): void
    {
        parent::environmentSetup();
        $this->setRuntimeFlag(ERuntimeFlags::RuntimeLinker);
        $this->setRuntimeFlag(ERuntimeFlags::CreatePassable);
    }
```


</details>

<a id="method-getlinks"></a>

### `getLinks`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeLinkerAPI.php#L14)

```php
public function getLinks(): array
```


Return expressions (including local callbacks): `$this->links`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getLinks(): array { return $this->links; }
```


</details>

<a id="method-createlink"></a>

### `createLink`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeLinkerAPI.php#L15)

```php
public function createLink(string $name, string $path): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


State writes: `$this->links[$name]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function createLink(string $name, string $path): void
    {
        $this->links[$name] = $this->rootPath . '/' . ltrim($path, '/');
    }
```


</details>

## Related types

- [runtime\api\RuntimeAPI](Internals-Runtime-Api-RuntimeAPI)

- [runtime\enums\ERuntimeFlags](Internals-Runtime-Enums-ERuntimeFlags)

- [runtime\interface\api\IRuntimeLinkerCapabilities](Internals-Runtime-Interface-Api-IRuntimeLinkerCapabilities)
