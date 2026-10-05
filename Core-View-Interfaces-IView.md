# `view\interfaces\IView`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Views guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Defines the IView contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

A controller prepares its view with view(data), which initializes bundle/DOM state. render() uses BladeOne in automatic mode and dispatches render.ready after compiling HTML.

## Declaration and source

Source: [awt_src/classes/view/interfaces/IView.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/view/interfaces/IView.php) (declaration near line 15).

```php
interface IView
```

Related contracts and collaborators (including the parent reference where available):

- [`redirect\Redirect`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Redirect-Redirect)
- [`view\View`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-View-View)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `index()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function index(): View|Redirect
```

Return contract: `View&#124;Redirect`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace view\interfaces;

use redirect\Redirect;
use view\View;

// Integration helper: caller supplies the initialized component and inputs.
function useIView(\view\interfaces\IView $component): void
{
    $component->index();
}
```

For a complete feature workflow, see [Views guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
