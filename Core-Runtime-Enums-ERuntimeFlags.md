# `runtime\enums\ERuntimeFlags`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the named choices used by package execution. Case declarations below show the backing values, if any.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/enums/ERuntimeFlags.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/enums/ERuntimeFlags.php) (declaration near line 18).

```php
enum ERuntimeFlags
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `CreatePassable`

```php
case CreatePassable;
```

The runtime will not be destroyed after execution, and will be made accessible to other runtimes within same package.
This flag can be within any runtime inside your package.

### `AccessOtherInstances`

```php
case AccessOtherInstances;
```

Access other runtimes within the same package.
These runtimes must be executed before the runtime with this flag.
They must have `CreatePassable` flag set.
This flag can be within any runtime inside your package.

### `WaitForPackage`

```php
case WaitForPackage;
```

Marks a runtime that waits for another package. The scheduler resolves
environment waits before setup and setup waits before main, detecting
missing targets and cycles instead of relying on a retry limit.

### `EventDispatcher`

```php
case EventDispatcher;
```

Use it to get global event dispatcher.
This flag can be within any runtime inside your package.

### `UseShared`

```php
case UseShared;
```

Use it to get global shared data.
Shared data is accessible with `$this->shared[Package][data]` or `$this->getShared(package, data)`.
This flag can be within any runtime inside your package.

### `CommandProvider`

```php
case CommandProvider;
```

Tells RuntimeExecutor that this package provides CLI commands.
This flag can be within any runtime inside your package.

### `Controller`

```php
case Controller;
```

Tells RuntimeHandler that this package provides controllers or controller factories.
If you are not using the official ` RuntimeControllerAPI ` base class, you must implement `IRuntimeControllerCapabilities` interface.

### `Router`

```php
case Router;
```

Tells RuntimeExecutor that this package provides routers.
If you are not using the official ` RuntimeRouterAPI ` base class, you must implement `IRuntimeRouterCapabilities` interface.

### `RuntimeLinker`

```php
case RuntimeLinker;
```

Tells RuntimeExecutor that this runtime is providing other runtimes.
If you are not using the official ` RuntimeLinkerAPI ` base class, you must implement `IRuntimeLinkerCapabilities` interface.
The best practice is to call '$this->createLink()' inside your runtimes `main()` method.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

No methods are declared directly.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\enums;

$choice = \runtime\enums\ERuntimeFlags::CreatePassable;
$name = $choice->name;
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
