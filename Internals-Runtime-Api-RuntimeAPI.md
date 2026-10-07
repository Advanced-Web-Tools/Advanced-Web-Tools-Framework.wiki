# runtime\api\RuntimeAPI

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/api/RuntimeAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use cli\CLIHandler;
use cli\interfaces\CLICommand;
use event\EventDispatcher;
use object\ObjectHandler;
use package\model\InstalledPackage;
use runtime\enums\ERuntimeFlags;
use runtime\interface\api\IRuntimeAPI;
use runtime\interface\api\IRuntimeBaseCapabilities;
use runtime\interface\IRuntime;
```


## RuntimeAPI

### Declaration and architectural role

```php
abstract class RuntimeAPI implements IRuntimeAPI, IRuntimeBaseCapabilities
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $id | `protected int $id;` | Used by `setInfo()`, `getId()`. |
| $name | `protected string $name;` | Used by `setInfo()`, `setShared()`, `getPassable()`, `getName()`. |
| $rootPath | `protected string $rootPath;` | Used by `setInfo()`, `getLocalObject()`. |
| $runtimePath | `protected string $runtimePath;` | Used by `setInfo()`. |
| $package | `protected InstalledPackage $package;` | Used by `setInfo()`, `getPackage()`, `getInfo()`. |
| $runtime | `protected IRuntime $runtime;` | Used by `setInfo()`, `getRuntime()`, `setRuntimeFlag()`, `waitForPackage()`, `setShared()`, `getShared()`, `hasFlags()`, `setSharable()`, `getPassable()`. |
| $eventDispatcher | `public EventDispatcher $eventDispatcher;` | Used by `setInfo()`. |
| $CLIHandler | `public CLIHandler $CLIHandler;` | Used by `addCommand()`. |

### Method index

| Method | Signature |
| --- | --- |
| [setInfo](#method-setinfo) | `public function setInfo(IRuntime $runtime): void` |
| [getRuntime](#method-getruntime) | `public function getRuntime(): IRuntime` |
| [environmentSetup](#method-environmentsetup) | `public function environmentSetup(): void` |
| [setup](#method-setup) | `public function setup(): void` |
| [main](#method-main) | `abstract public function main(): void` |
| [setRuntimeFlag](#method-setruntimeflag) | `public function setRuntimeFlag(ERuntimeFlags $flag): void` |
| [waitForPackage](#method-waitforpackage) | `public function waitForPackage(string $package): void` |
| [waitForRuntime](#method-waitforruntime) | `public function waitForRuntime(string $package): void` |
| [setShared](#method-setshared) | `public function setShared(string $name, mixed $share): void` |
| [getShared](#method-getshared) | `public function getShared(string $name, string $shared, ?string $expectedType = null): mixed` |
| [hasFlags](#method-hasflags) | `public function hasFlags(bool $hasFlags = false): bool` |
| [addShared](#method-addshared) | `public function addShared(string $name, object $instance): void` |
| [setSharable](#method-setsharable) | `public function setSharable(array $shared): void` |
| [getPassable](#method-getpassable) | `public function getPassable(string $runtimeName, ?string $className = null, ?string $type = null): ?object` |
| [getPackage](#method-getpackage) | `public function getPackage(): InstalledPackage` |
| [getId](#method-getid) | `public function getId(): int` |
| [getName](#method-getname) | `public function getName(): string` |
| [getInfo](#method-getinfo) | `public function getInfo(): array` |
| [getLocalObject](#method-getlocalobject) | `public function getLocalObject(string $pathFromRoot): ?object` |
| [addCommand](#method-addcommand) | `public function addCommand(CLICommand $command): void` |

<a id="method-setinfo"></a>

### `setInfo`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L25)

```php
public function setInfo(IRuntime $runtime): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runtime` | `IRuntime $runtime` | Runtime state carrying package metadata, flags and request registries. |


State writes: `$this->runtime`, `$this->package`, `$this->id`, `$this->name`, `$this->rootPath`, `$this->runtimePath`, `$this->eventDispatcher`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setInfo(IRuntime $runtime): void
    {
        $this->runtime = $runtime;
        $this->package = $runtime->getPackage();
        $this->id = $runtime->getRuntimeId();
        $this->name = $runtime->getRuntimeName();
        $this->rootPath = rtrim($runtime->getRootPath(), DIRECTORY_SEPARATOR);
        $this->runtimePath = $this->rootPath;
        $this->eventDispatcher = $runtime->getEventDispatcher();
    }
```


</details>

<a id="method-getruntime"></a>

### `getRuntime`

[Source line 35](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L35)

```php
public function getRuntime(): IRuntime
```


Return expressions (including local callbacks): `$this->runtime`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRuntime(): IRuntime { return $this->runtime; }
```


</details>

<a id="method-environmentsetup"></a>

### `environmentSetup`

[Source line 36](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L36)

```php
public function environmentSetup(): void;
```


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-setup"></a>

### `setup`

[Source line 37](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L37)

```php
public function setup(): void;
```


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-main"></a>

### `main`

[Source line 38](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L38)

```php
abstract public function main(): void;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setruntimeflag"></a>

### `setRuntimeFlag`

[Source line 39](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L39)

```php
public function setRuntimeFlag(ERuntimeFlags $flag): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$flag` | `ERuntimeFlags $flag` | Native ERuntimeFlags case; normalized/deduplicated before execution. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setRuntimeFlag(ERuntimeFlags $flag): void { $this->runtime->setFlags([...$this->runtime->getFlags(), $flag]); }
```


</details>

<a id="method-waitforpackage"></a>

### `waitForPackage`

[Source line 40](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L40)

```php
public function waitForPackage(string $package): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$package` | `string $package` | Package identifier or InstalledPackage metadata as indicated by the declared type. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function waitForPackage(string $package): void { $this->runtime->setWaitFor([...$this->runtime->getWaitFor(), $package]); }
```


</details>

<a id="method-waitforruntime"></a>

### `waitForRuntime`

[Source line 41](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L41)

```php
public function waitForRuntime(string $package): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$package` | `string $package` | Package identifier or InstalledPackage metadata as indicated by the declared type. |


Delegates to `waitForPackage()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function waitForRuntime(string $package): void { $this->waitForPackage($package); }
```


</details>

<a id="method-setshared"></a>

### `setShared`

[Source line 42](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L42)

```php
public function setShared(string $name, mixed $share): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$share` | `mixed $share` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setShared(string $name, mixed $share): void
    {
        $shared = $this->runtime->getSharedRegistry();
        $shared[$this->name][$name] = $share;
        $this->runtime->setSharedRegistry($shared);
    }
```


</details>

<a id="method-getshared"></a>

### `getShared`

[Source line 48](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L48)

```php
public function getShared(string $name, string $shared, ?string $expectedType = null): mixed
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$shared` | `string $shared` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$expectedType` | `?string $expectedType = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$value`.

Explicit exceptions: `\runtime\exceptions\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getShared(string $name, string $shared, ?string $expectedType = null): mixed
    {
        $value = $this->runtime->getSharedRegistry()[$name][$shared] ?? null;
        if ($value !== null && $expectedType !== null && !$value instanceof $expectedType) {
            throw new \runtime\exceptions\RuntimeException('Unexpected shared type ' . get_debug_type($value) . "; expected {$expectedType}.");
        }
        return $value;
    }
```


</details>

<a id="method-hasflags"></a>

### `hasFlags`

[Source line 56](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L56)

```php
public function hasFlags(bool $hasFlags = false): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$hasFlags` | `bool $hasFlags = false` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$this->runtime->getFlags() !== []`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function hasFlags(bool $hasFlags = false): bool { return $this->runtime->getFlags() !== []; }
```


</details>

<a id="method-addshared"></a>

### `addShared`

[Source line 57](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L57)

```php
public function addShared(string $name, object $instance): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$instance` | `object $instance` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Delegates to `setShared()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function addShared(string $name, object $instance): void { $this->setShared($name, $instance); }
```


</details>

<a id="method-setsharable"></a>

### `setSharable`

[Source line 58](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L58)

```php
public function setSharable(array $shared): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$shared` | `array $shared` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setSharable(array $shared): void { $this->runtime->setSharedRegistry($shared); }
```


</details>

<a id="method-getpassable"></a>

### `getPassable`

[Source line 61](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L61)

```php
public function getPassable(string $runtimeName, ?string $className = null, ?string $type = null): ?object
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runtimeName` | `string $runtimeName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$className` | `?string $className = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$type` | `?string $type = null` | Expected class/type or enum selection according to the signature. |


One argument looks within this package; two arguments select another package.

Return expressions (including local callbacks): `$instance !== null && ($type === null || $instance instanceof $type) ? $instance : null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** One argument looks within this package; two arguments select another package. */
    public function getPassable(string $runtimeName, ?string $className = null, ?string $type = null): ?object
    {
        $instance = $className === null
            ? ($this->runtime->getPassable($this->name)[$runtimeName] ?? null)
            : ($this->runtime->getPassable($runtimeName)[$className] ?? null);
        return $instance !== null && ($type === null || $instance instanceof $type) ? $instance : null;
    }
```


</details>

<a id="method-getpackage"></a>

### `getPackage`

[Source line 69](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L69)

```php
public function getPackage(): InstalledPackage
```


Return expressions (including local callbacks): `$this->package`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPackage(): InstalledPackage { return $this->package; }
```


</details>

<a id="method-getid"></a>

### `getId`

[Source line 70](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L70)

```php
public function getId(): int
```


Return expressions (including local callbacks): `$this->id`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getId(): int { return $this->id; }
```


</details>

<a id="method-getname"></a>

### `getName`

[Source line 71](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L71)

```php
public function getName(): string
```


Return expressions (including local callbacks): `$this->name`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getName(): string { return $this->name; }
```


</details>

<a id="method-getinfo"></a>

### `getInfo`

[Source line 72](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L72)

```php
public function getInfo(): array
```


Return expressions (including local callbacks): `$this->package->getInfo()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getInfo(): array { return $this->package->getInfo(); }
```


</details>

<a id="method-getlocalobject"></a>

### `getLocalObject`

[Source line 73](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L73)

```php
public function getLocalObject(string $pathFromRoot): ?object
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$pathFromRoot` | `string $pathFromRoot` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `ObjectHandler::createObjectFromFile($this->rootPath . '/' . ltrim($pathFromRoot, '/'))`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getLocalObject(string $pathFromRoot): ?object
    {
        return ObjectHandler::createObjectFromFile($this->rootPath . '/' . ltrim($pathFromRoot, '/'));
    }
```


</details>

<a id="method-addcommand"></a>

### `addCommand`

[Source line 77](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/api/RuntimeAPI.php#L77)

```php
public function addCommand(CLICommand $command): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$command` | `CLICommand $command` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Explicit exceptions: `\LogicException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function addCommand(CLICommand $command): void
    {
        if (PHP_SAPI === 'cli') {
            if (!isset($this->CLIHandler)) throw new \LogicException('CLI handler is unavailable.');
            $this->CLIHandler->addCommand($command);
        }
    }
```


</details>

## Related types

- [cli\CLIHandler](Internals-Cli-CLIHandler)

- [cli\interfaces\CLICommand](Internals-Cli-Interfaces-CLICommand)

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [object\ObjectHandler](Internals-Object-ObjectHandler)

- [package\model\InstalledPackage](Internals-Package-Model-InstalledPackage)

- [runtime\enums\ERuntimeFlags](Internals-Runtime-Enums-ERuntimeFlags)

- [runtime\exceptions\RuntimeException](Internals-Runtime-Exceptions-RuntimeException)

- [runtime\interface\IRuntime](Internals-Runtime-Interface-IRuntime)

- [runtime\interface\api\IRuntimeAPI](Internals-Runtime-Interface-Api-IRuntimeAPI)

- [runtime\interface\api\IRuntimeBaseCapabilities](Internals-Runtime-Interface-Api-IRuntimeBaseCapabilities)
