# `router\interface\IRouter`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Routing guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers)

## Purpose

Defines the IRouter contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Package router APIs contribute Router objects to RouterManager. The manager strips the request query string and tries registered paths in order. Parameters occupy whole path segments; actions receive one parameter array. There is no HTTP-method constraint in Router.

## Declaration and source

Source: [awt_src/classes/router/interface/IRouter.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/router/interface/IRouter.php) (declaration near line 11).

```php
interface IRouter
```

Related contracts and collaborators (including the parent reference where available):

- [`router\Router`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Router)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `addRouter()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function addRouter(Router $router): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Router $router` | The Router instance to be added. |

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
namespace router\interface;

use router\Router;

// The caller supplies an initialized IRouter implementation/instance.
function inspectIRouter(\router\interface\IRouter $component): mixed
{
    return $component->getRouters();
}
```

For a complete feature workflow, see [Routing guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers).
