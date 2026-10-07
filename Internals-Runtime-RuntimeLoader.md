# runtime\RuntimeLoader

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/RuntimeLoader.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeLoader.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use package\model\service\interface\IPackageService;
use runtime\interface\IRuntimeCreator;
use runtime\interface\IRuntimeLoader;
```


## RuntimeLoader

### Declaration and architectural role

```php
class RuntimeLoader implements IRuntimeLoader
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $runtimes | `public array $runtimes = [];` | Used by `load()`, `getLoaded()`. |
| Constructor-promoted | `public function __construct(private IPackageService $packageService` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private IRuntimeCreator $runtimeCreator)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(private IPackageService $packageService, private IRuntimeCreator $runtimeCreator)` |
| [load](#method-load) | `public function load(): void` |
| [getLoaded](#method-getloaded) | `public function getLoaded(): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeLoader.php#L9)

```php
public function __construct(private IPackageService $packageService, private IRuntimeCreator $runtimeCreator);
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packageService` | `private IPackageService $packageService` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$runtimeCreator` | `private IRuntimeCreator $runtimeCreator` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-load"></a>

### `load`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeLoader.php#L10)

```php
public function load(): void
```


State writes: `$this->runtimes`, `$this->runtimes[]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function load(): void
    {
        $this->runtimes = [];
        foreach ($this->packageService->getActive() as $package) {
            if ($package->getType() !== 0) $this->runtimes[] = $this->runtimeCreator->create($package);
        }
    }
```


</details>

<a id="method-getloaded"></a>

### `getLoaded`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeLoader.php#L17)

```php
public function getLoaded(): array
```


Return expressions (including local callbacks): `$this->runtimes`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getLoaded(): array { return $this->runtimes; }
```


</details>

## Related types

- [package\model\service\interface\IPackageService](Internals-Package-Model-Service-Interface-IPackageService)

- [runtime\interface\IRuntime](Internals-Runtime-Interface-IRuntime)

- [runtime\interface\IRuntimeCreator](Internals-Runtime-Interface-IRuntimeCreator)

- [runtime\interface\IRuntimeLoader](Internals-Runtime-Interface-IRuntimeLoader)
