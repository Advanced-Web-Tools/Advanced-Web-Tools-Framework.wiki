# runtime\Runtime

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/Runtime.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use event\EventDispatcher;
use package\model\InstalledPackage;
use runtime\enums\ERuntimeStatus;
use runtime\interface\IRuntime;
```


## Runtime

### Declaration and architectural role

```php
class Runtime implements IRuntime
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Execution state for one installed package, independent of its package API.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $rootPath | `public string $rootPath = '';` | Used by `__construct()`, `getRootPath()`. |
| $waitFor | `public array $waitFor = [];` | Used by `setWaitFor()`, `getWaitFor()`. |
| $flags | `public array $flags = [];` | Used by `setFlags()`, `getFlags()`. |
| $shared | `public array $shared = [];` | Used by `setSharedRegistry()`, `getSharedRegistry()`. |
| $passables | `public array $passables = [];` | Used by `setPassable()`, `getPassable()`. |
| $eventDispatcher | `public ?EventDispatcher $eventDispatcher = null;` | Used by `setEventDispatcher()`, `getEventDispatcher()`. |
| $status | `public ERuntimeStatus $status = ERuntimeStatus::NOT_STARTED;` | Used by `setRuntimeStatus()`, `getRuntimeStatus()`. |
| Constructor-promoted | `public function __construct(private readonly ?InstalledPackage $package = null)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(private readonly ?InstalledPackage $package = null)` |
| [create](#method-create) | `public static function create(?InstalledPackage $package = null): self` |
| [setEventDispatcher](#method-seteventdispatcher) | `public function setEventDispatcher(EventDispatcher $dispatcher): void` |
| [getEventDispatcher](#method-geteventdispatcher) | `public function getEventDispatcher(): EventDispatcher` |
| [setRuntimeStatus](#method-setruntimestatus) | `public function setRuntimeStatus(ERuntimeStatus $status): void` |
| [getRuntimeStatus](#method-getruntimestatus) | `public function getRuntimeStatus(): ERuntimeStatus` |
| [getPackage](#method-getpackage) | `public function getPackage(): InstalledPackage` |
| [getRuntimeId](#method-getruntimeid) | `public function getRuntimeId(): int` |
| [getRuntimeName](#method-getruntimename) | `public function getRuntimeName(): string` |
| [getRootPath](#method-getrootpath) | `public function getRootPath(): string` |
| [setFlags](#method-setflags) | `public function setFlags(array $flags): void` |
| [getFlags](#method-getflags) | `public function getFlags(): array` |
| [setWaitFor](#method-setwaitfor) | `public function setWaitFor(array $packages): void` |
| [getWaitFor](#method-getwaitfor) | `public function getWaitFor(): array` |
| [setPassable](#method-setpassable) | `public function setPassable(array $passables): void` |
| [getPassable](#method-getpassable) | `public function getPassable(string $name): array` |
| [setSharedRegistry](#method-setsharedregistry) | `public function setSharedRegistry(array $shared): void` |
| [getSharedRegistry](#method-getsharedregistry) | `public function getSharedRegistry(): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L20)

```php
public function __construct(private readonly ?InstalledPackage $package = null)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$package` | `private readonly ?InstalledPackage $package = null` | Package identifier or InstalledPackage metadata as indicated by the declared type. |


State writes: `$this->rootPath`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(private readonly ?InstalledPackage $package = null)
    {
        if ($package !== null) {
            $this->rootPath = $package->getPackagePath() . DIRECTORY_SEPARATOR;
        }
    }
```


</details>

<a id="method-create"></a>

### `create`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L27)

```php
public static function create(?InstalledPackage $package = null): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$package` | `?InstalledPackage $package = null` | Package identifier or InstalledPackage metadata as indicated by the declared type. |


Return expressions (including local callbacks): `new self($package)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public static function create(?InstalledPackage $package = null): self { return new self($package); }
```


</details>

<a id="method-seteventdispatcher"></a>

### `setEventDispatcher`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L28)

```php
public function setEventDispatcher(EventDispatcher $dispatcher): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$dispatcher` | `EventDispatcher $dispatcher` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->eventDispatcher`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setEventDispatcher(EventDispatcher $dispatcher): void { $this->eventDispatcher = $dispatcher; }
```


</details>

<a id="method-geteventdispatcher"></a>

### `getEventDispatcher`

[Source line 29](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L29)

```php
public function getEventDispatcher(): EventDispatcher
```


Return expressions (including local callbacks): `$this->eventDispatcher ?? throw new \LogicException('Runtime event dispatcher has not been initialized.')`.

Explicit exceptions: `\LogicException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getEventDispatcher(): EventDispatcher
    {
        return $this->eventDispatcher ?? throw new \LogicException('Runtime event dispatcher has not been initialized.');
    }
```


</details>

<a id="method-setruntimestatus"></a>

### `setRuntimeStatus`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L33)

```php
public function setRuntimeStatus(ERuntimeStatus $status): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$status` | `ERuntimeStatus $status` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->status`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setRuntimeStatus(ERuntimeStatus $status): void { $this->status = $status; }
```


</details>

<a id="method-getruntimestatus"></a>

### `getRuntimeStatus`

[Source line 34](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L34)

```php
public function getRuntimeStatus(): ERuntimeStatus
```


Return expressions (including local callbacks): `$this->status`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRuntimeStatus(): ERuntimeStatus { return $this->status; }
```


</details>

<a id="method-getpackage"></a>

### `getPackage`

[Source line 35](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L35)

```php
public function getPackage(): InstalledPackage
```


Return expressions (including local callbacks): `$this->package ?? throw new \LogicException('Runtime has no installed package.')`.

Explicit exceptions: `\LogicException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPackage(): InstalledPackage
    {
        return $this->package ?? throw new \LogicException('Runtime has no installed package.');
    }
```


</details>

<a id="method-getruntimeid"></a>

### `getRuntimeId`

[Source line 39](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L39)

```php
public function getRuntimeId(): int
```


Return expressions (including local callbacks): `$this->getPackage()->getId()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRuntimeId(): int { return $this->getPackage()->getId(); }
```


</details>

<a id="method-getruntimename"></a>

### `getRuntimeName`

[Source line 40](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L40)

```php
public function getRuntimeName(): string
```


Return expressions (including local callbacks): `$this->getPackage()->getName()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRuntimeName(): string { return $this->getPackage()->getName(); }
```


</details>

<a id="method-getrootpath"></a>

### `getRootPath`

[Source line 41](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L41)

```php
public function getRootPath(): string
```


Return expressions (including local callbacks): `$this->rootPath`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRootPath(): string { return $this->rootPath; }
```


</details>

<a id="method-setflags"></a>

### `setFlags`

[Source line 42](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L42)

```php
public function setFlags(array $flags): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$flags` | `array $flags` | List of runtime flag cases; invalid non-enum entries fail normalization. |


State writes: `$this->flags`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setFlags(array $flags): void { $this->flags = $flags; }
```


</details>

<a id="method-getflags"></a>

### `getFlags`

[Source line 43](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L43)

```php
public function getFlags(): array
```


Return expressions (including local callbacks): `$this->flags`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getFlags(): array { return $this->flags; }
```


</details>

<a id="method-setwaitfor"></a>

### `setWaitFor`

[Source line 44](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L44)

```php
public function setWaitFor(array $packages): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packages` | `array $packages` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->waitFor`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setWaitFor(array $packages): void { $this->waitFor = $packages; }
```


</details>

<a id="method-getwaitfor"></a>

### `getWaitFor`

[Source line 45](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L45)

```php
public function getWaitFor(): array
```


Return expressions (including local callbacks): `$this->waitFor`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getWaitFor(): array { return $this->waitFor; }
```


</details>

<a id="method-setpassable"></a>

### `setPassable`

[Source line 46](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L46)

```php
public function setPassable(array $passables): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$passables` | `array $passables` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->passables`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setPassable(array $passables): void { $this->passables = $passables; }
```


</details>

<a id="method-getpassable"></a>

### `getPassable`

[Source line 47](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L47)

```php
public function getPassable(string $name): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `$this->passables[$name] ?? []`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPassable(string $name): array { return $this->passables[$name] ?? []; }
```


</details>

<a id="method-setsharedregistry"></a>

### `setSharedRegistry`

[Source line 48](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L48)

```php
public function setSharedRegistry(array $shared): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$shared` | `array $shared` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->shared`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setSharedRegistry(array $shared): void { $this->shared = $shared; }
```


</details>

<a id="method-getsharedregistry"></a>

### `getSharedRegistry`

[Source line 49](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/Runtime.php#L49)

```php
public function getSharedRegistry(): array
```


Return expressions (including local callbacks): `$this->shared`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getSharedRegistry(): array { return $this->shared; }
```


</details>

## Related types

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [package\model\InstalledPackage](Internals-Package-Model-InstalledPackage)

- [runtime\enums\ERuntimeStatus](Internals-Runtime-Enums-ERuntimeStatus)

- [runtime\interface\IRuntime](Internals-Runtime-Interface-IRuntime)
