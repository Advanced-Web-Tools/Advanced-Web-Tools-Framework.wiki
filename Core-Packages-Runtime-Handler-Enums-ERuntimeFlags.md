# `packages\runtime\handler\enums\ERuntimeFlags`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the named choices used by legacy packages. Case declarations below show the backing values, if any.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/runtime/handler/enums/ERuntimeFlags.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/runtime/handler/enums/ERuntimeFlags.php) (declaration near line 11).

```php
enum ERuntimeFlags
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `AccessOtherInstances`

```php
case AccessOtherInstances;
```

Flag to allow access to other RuntimeAPI instances

### `CreatePassableObject`

```php
case CreatePassableObject;
```

Flag for creating passable object of current RuntimeAPI instance.

### `RuntimeLinker`

```php
case RuntimeLinker;
```

Flag for linking RuntimeAPI files.

### `Controller`

```php
case Controller;
```

Flag for providing controllers.

### `Router`

```php
case Router;
```

Flag for providing routers.

### `EventDispatcher`

```php
case EventDispatcher;
```

Flag for EventDispatcher usage.

### `WaitForPackage`

```php
case WaitForPackage;
```

Prevents runtime execution until certain package is loaded.
Number of tried executions is marked with `PLUGIN_MAX_LOAD_TRY` constant. (Default 5.)

### `CommandProvider`

```php
case CommandProvider;
```

Tells RuntimeHandler that this package provides CLI commands.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

No methods are declared directly.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\runtime\handler\enums;

$choice = \packages\runtime\handler\enums\ERuntimeFlags::AccessOtherInstances;
$name = $choice->name;
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
