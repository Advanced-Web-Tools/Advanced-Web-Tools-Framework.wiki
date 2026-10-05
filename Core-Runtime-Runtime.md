# `runtime\Runtime`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Holds one package’s execution state: installed metadata, component flags, wait requirements, dispatcher, and shared/passable registries.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/Runtime.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/Runtime.php) (declaration near line 10).

```php
class Runtime implements IRuntime
```

Related contracts and collaborators (including the parent reference where available):

- [`event\EventDispatcher`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-EventDispatcher)
- [`package\model\InstalledPackage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-InstalledPackage)
- [`runtime\enums\ERuntimeStatus`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeStatus)
- [`runtime\interface\IRuntime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntime)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$rootPath`

```php
public string $rootPath = '';
```

Declared default: `''`.

Used by `__construct()`, `getRootPath()`. These operations describe how the state is initialized, read, or changed.

### `$waitFor`

```php
public array $waitFor = [];
```

Declared default: `[]`.

Used by `setWaitFor()`, `getWaitFor()`. These operations describe how the state is initialized, read, or changed.

### `$flags`

```php
public array $flags = [];
```

Declared default: `[]`.

Used by `setFlags()`, `getFlags()`. These operations describe how the state is initialized, read, or changed.

### `$shared`

```php
public array $shared = [];
```

Declared default: `[]`.

Used by `setSharedRegistry()`, `getSharedRegistry()`. These operations describe how the state is initialized, read, or changed.

### `$passables`

```php
public array $passables = [];
```

Declared default: `[]`.

Used by `setPassable()`, `getPassable()`. These operations describe how the state is initialized, read, or changed.

### `$eventDispatcher`

```php
public ?EventDispatcher $eventDispatcher = null;
```

Declared default: `null`.

Used by `setEventDispatcher()`, `getEventDispatcher()`. These operations describe how the state is initialized, read, or changed.

### `$status`

```php
public ERuntimeStatus $status = ERuntimeStatus::NOT_STARTED;
```

Declared default: `ERuntimeStatus::NOT_STARTED`.

Used by `setRuntimeStatus()`, `getRuntimeStatus()`. These operations describe how the state is initialized, read, or changed.

### `$package`

```php
private readonly ?InstalledPackage $package = null;
```

Declared default: `null`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `getPackage()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(private readonly ?InstalledPackage $package = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly ?InstalledPackage $package = null` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($package !== null) {
            $this->rootPath = PACKAGES . str_replace(' ', '', $package->getName()) . DIRECTORY_SEPARATOR;
        }
```

</details>

### `create()`

Returns `new self($package)`.

```php
public static function create(?InstalledPackage $package = null): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?InstalledPackage $package = null` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return new self($package);
```

</details>

### `setEventDispatcher()`

Runs the setEventDispatcher operation. Updates `$this->eventDispatcher`.

```php
public function setEventDispatcher(EventDispatcher $dispatcher): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `EventDispatcher $dispatcher` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->eventDispatcher = $dispatcher;
```

</details>

### `getEventDispatcher()`

Returns `$this->eventDispatcher ?? throw new \LogicException('Runtime event dispatcher has not been initialized.')`.

```php
public function getEventDispatcher(): EventDispatcher
```

Return contract: `EventDispatcher`.

Direct exception construction: `\LogicException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->eventDispatcher ?? throw new \LogicException('Runtime event dispatcher has not been initialized.');
```

</details>

### `setRuntimeStatus()`

Runs the setRuntimeStatus operation. Updates `$this->status`.

```php
public function setRuntimeStatus(ERuntimeStatus $status): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ERuntimeStatus $status` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->status = $status;
```

</details>

### `getRuntimeStatus()`

Returns `$this->status`.

```php
public function getRuntimeStatus(): ERuntimeStatus
```

Return contract: `ERuntimeStatus`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->status;
```

</details>

### `getPackage()`

Returns `$this->package ?? throw new \LogicException('Runtime has no installed package.')`.

```php
public function getPackage(): InstalledPackage
```

Return contract: `InstalledPackage`.

Direct exception construction: `\LogicException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->package ?? throw new \LogicException('Runtime has no installed package.');
```

</details>

### `getRuntimeId()`

Returns `$this->getPackage()->getId()`.

```php
public function getRuntimeId(): int
```

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->getPackage()->getId();
```

</details>

### `getRuntimeName()`

Returns `$this->getPackage()->getName()`.

```php
public function getRuntimeName(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->getPackage()->getName();
```

</details>

### `getRootPath()`

Returns `$this->rootPath`.

```php
public function getRootPath(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->rootPath;
```

</details>

### `setFlags()`

Runs the setFlags operation. Updates `$this->flags`.

```php
public function setFlags(array $flags): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $flags` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->flags = $flags;
```

</details>

### `getFlags()`

Returns `$this->flags`.

```php
public function getFlags(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->flags;
```

</details>

### `setWaitFor()`

Runs the setWaitFor operation. Updates `$this->waitFor`.

```php
public function setWaitFor(array $packages): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $packages` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->waitFor = $packages;
```

</details>

### `getWaitFor()`

Returns `$this->waitFor`.

```php
public function getWaitFor(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->waitFor;
```

</details>

### `setPassable()`

Runs the setPassable operation. Updates `$this->passables`.

```php
public function setPassable(array $passables): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $passables` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->passables = $passables;
```

</details>

### `getPassable()`

Returns `$this->passables[$name] ?? []`.

```php
public function getPassable(string $name): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->passables[$name] ?? [];
```

</details>

### `setSharedRegistry()`

Runs the setSharedRegistry operation. Updates `$this->shared`.

```php
public function setSharedRegistry(array $shared): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $shared` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->shared = $shared;
```

</details>

### `getSharedRegistry()`

Returns `$this->shared`.

```php
public function getSharedRegistry(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->shared;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime;

use event\EventDispatcher;
use package\model\InstalledPackage;
use runtime\enums\ERuntimeStatus;
use runtime\interface\IRuntime;

// The caller supplies an initialized Runtime implementation/instance.
function inspectRuntime(\runtime\Runtime $component): mixed
{
    return $component->getEventDispatcher();
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
