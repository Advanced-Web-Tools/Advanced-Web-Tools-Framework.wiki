# `middleware\IMiddleware`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Middleware guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers)

## Purpose

Defines the IMiddleware contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

A route has one optional middleware object whose handle() runs before its controller action. Storage persists middleware class names and authorizes delivery with a separate fail-closed resolver.

## Declaration and source

Source: [awt_src/classes/middleware/IMiddleware.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/middleware/IMiddleware.php) (declaration near line 5).

```php
interface IMiddleware
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `handle()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function handle()
```

Return contract: no explicit PHP return type.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace middleware;

// Integration helper: caller supplies the initialized component and inputs.
function useIMiddleware(\middleware\IMiddleware $component): void
{
    $component->handle();
}
```

For a complete feature workflow, see [Middleware guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers).
