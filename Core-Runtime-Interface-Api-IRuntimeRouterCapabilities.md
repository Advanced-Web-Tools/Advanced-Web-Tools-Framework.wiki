# `runtime\interface\api\IRuntimeRouterCapabilities`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IRuntimeRouterCapabilities contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/interface/api/IRuntimeRouterCapabilities.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/interface/api/IRuntimeRouterCapabilities.php) (declaration near line 18).

```php
interface IRuntimeRouterCapabilities extends IRuntimeBaseCapabilities
```

Related contracts and collaborators (including the parent reference where available):

- [`runtime\interface\api\IRuntimeBaseCapabilities`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-Api-IRuntimeBaseCapabilities)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `addRouter()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function addRouter(\router\Router $router): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `\router\Router $router` | See signature for accepted type and optional default. |

Return contract: `void`.

### `getRouters()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getRouters(): array
```

Return contract: `array`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\interface\api;

// The caller supplies an initialized IRuntimeRouterCapabilities implementation/instance.
function inspectIRuntimeRouterCapabilities(\runtime\interface\api\IRuntimeRouterCapabilities $component): mixed
{
    return $component->getRouters();
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
