# `packages\runtime\api\RuntimeAPI`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Base extension point for package startup. Override main() and optionally environmentSetup() and setup().

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/runtime/api/RuntimeAPI.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/runtime/api/RuntimeAPI.php) (declaration near line 25).

```php
abstract class RuntimeAPI extends Runtime implements IRuntime
```

Related contracts and collaborators (including the parent reference where available):

- [`cli\CLIHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-CLIHandler)
- [`cli\interfaces\CLICommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Interfaces-CLICommand)
- [`event\EventDispatcher`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-EventDispatcher)
- [`packages\runtime\Runtime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Runtime)
- [`packages\runtime\handler\enums\ERuntimeFlags`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Handler-Enums-ERuntimeFlags)
- [`packages\runtime\interface\IRuntime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Runtime-Interface-IRuntime)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$passable`

```php
public array $passable = [];
```

Declared default: `[]`.

Used by `getPassable()`. These operations describe how the state is initialized, read, or changed.

### `$configurationFlags`

```php
public array $configurationFlags = [];
```

Declared default: `[]`.

Used by `hasFlags()`, `setRuntimeFlag()`. These operations describe how the state is initialized, read, or changed.

### `$shared`

```php
public array $shared = [];
```

Declared default: `[]`.

Used by `addShared()`, `setSharable()`, `getShared()`. These operations describe how the state is initialized, read, or changed.

### `$waitList`

```php
public array $waitList = [];
```

Declared default: `[]`.

Used by `waitForRuntime()`. These operations describe how the state is initialized, read, or changed.

### `$runtimePath`

```php
protected string $runtimePath;
```

Used by `setInfo()`, `getLocalObject()`. These operations describe how the state is initialized, read, or changed.

### `$eventDispatcher`

```php
public EventDispatcher $eventDispatcher;
```

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$CLIHandler`

```php
public CLIHandler $CLIHandler;
```

Used by `addCommand()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
parent::__construct();
```

</details>

### `setInfo()`

Sets information from the provided plugin into the current runtime instance. Updates `$this->runtimePath`.

```php
final public function setInfo(Runtime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Runtime $runtime` | The runtime plugin to extract information from. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach (get_object_vars($runtime) as $property => $value) {
            if ($value instanceof UnitEnum) {
                $this->$property = $value;
            } elseif (is_object($value)) {
                try {
                    $this->$property = clone $value;
                } catch (Error $e) {
                    $this->$property = $value;
                }
            } else {
                $this->$property = $value;
            }
        }

        $this->runtimePath = PACKAGES . str_replace(" ", "", $this->name);
```

</details>

### `hasFlags()`

Returns `!empty($this->configurationFlags)`.

```php
final public function hasFlags(bool $hasFlags = false): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `bool $hasFlags = false` | (Optional) Flag indicating the check mode. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return !empty($this->configurationFlags);
```

</details>

### `setRuntimeFlag()`

Sets a configuration flag for the runtime. Updates `$this->configurationFlags[]`.

```php
final public function setRuntimeFlag(ERuntimeFlags $flag): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ERuntimeFlags $flag` | The flag to set. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->configurationFlags[] = $flag;
```

</details>

### `getPassable()`

Retrieves a passable instance by runtime name and class name.

```php
final protected function getPassable(string $runtimeName, string $className, $type = null): ?object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $runtimeName` | The name of the runtime. |
| `string $className` | The name of the class to retrieve. |
| `$type = null` | (Optional) The expected type of the instance. |

Return contract: `?object`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!array_key_exists($runtimeName, $this->passable))
            return null;

        if (!array_key_exists($className, $this->passable[$runtimeName]))
            return null;

        if ($type === null)
            return $this->passable[$runtimeName][$className];

        if ($this->passable[$runtimeName][$className] instanceof $type)
            return $this->passable[$runtimeName][$className];

        return null;
```

</details>

### `getLocalObject()`

Returns `\object\ObjectHandler::createObjectFromFile($this->runtimePath . $pathFromRoot)`.

```php
final protected function getLocalObject(string $pathFromRoot): ?object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $pathFromRoot` | The relative path to load the object from. |

Return contract: `?object`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return \object\ObjectHandler::createObjectFromFile($this->runtimePath . $pathFromRoot);
```

</details>

### `waitForRuntime()`

Adds a runtime name to the wait list, indicating it is awaited. Updates `$this->waitList[]`.

```php
final protected function waitForRuntime(string $name): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The name of the runtime to wait for. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->waitList[] = $name;
```

</details>

### `waitForPackage()`

Runs the waitForPackage operation. Uses `waitForRuntime()`.

```php
final protected function waitForPackage(string $name): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->waitForRuntime($name);
```

</details>

### `addShared()`

Runs the addShared operation. Updates `$this->shared[$this->name][$name]`.

```php
final protected function addShared(string $name, object $instance): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `object $instance` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->shared[$this->name][$name] = $instance;
```

</details>

### `setSharable()`

Runs the setSharable operation. Updates `$this->shared`.

```php
final public function setSharable(array $shared): void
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

### `getShared()`

Runs the getShared operation.

```php
final public function getShared(string $runtime, string $name, string $expectedClass = null): object|null
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $runtime` | See signature for accepted type and optional default. |
| `string $name` | See signature for accepted type and optional default. |
| `string $expectedClass = null` | See signature for accepted type and optional default. |

Return contract: `object&#124;null`.

Direct exception construction: `RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$instance = $this->shared[$runtime][$name] ?? null;

        if ($instance !== null && $expectedClass !== null) {
            if (!($instance instanceof $expectedClass)) {
                $gotType = is_object($instance) ? get_class($instance) : gettype($instance);
                throw new RuntimeException("Unexpected instance got $gotType, expected $expectedClass");
            }
        }

        return $instance;
```

</details>

### `addCommand()`

Runs the addCommand operation.

```php
final public function addCommand(CLICommand $command): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `CLICommand $command` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if(PHP_SAPI === "cli") {
            $this->CLIHandler->addCommand($command);
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\runtime\api;

use cli\CLIHandler;
use cli\interfaces\CLICommand;
use Error;
use event\EventDispatcher;
use packages\runtime\handler\enums\ERuntimeFlags;
use packages\runtime\interface\IRuntime;
use packages\runtime\Runtime;
use ReflectionClass;
use ReflectionException;
use RuntimeException;
use UnitEnum;

// Integration helper: caller supplies the initialized component and inputs.
function useRuntimeAPI(\packages\runtime\api\RuntimeAPI $component, Runtime $runtime): void
{
    $component->setInfo($runtime);
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
