# `controller\interfaces\IController`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Controllers guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers)

## Purpose

Defines the IController contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Controllers extend View and Render. They need explicit paths and render dependencies when returning HTML. RuntimeControllerAPI can attach package context to instances or factories, while Router sets viewName to the action before invoking it.

## Declaration and source

Source: [awt_src/classes/controller/interfaces/IController.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/controller/interfaces/IController.php) (declaration near line 17).

```php
interface IController
```

Related contracts and collaborators (including the parent reference where available):

- [`redirect\Redirect`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Redirect-Redirect)
- [`response\Response`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Response)
- [`view\View`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-View-View)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `setRootPath()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setRootPath(string $rootDirPath): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $rootDirPath` | The root directory path to set. |

Return contract: `void`.

### `setViewPath()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setViewPath(string $viewDirPath): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $viewDirPath` | The path to the view directory to set. |

Return contract: `void`.

### `index()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function index(array|string $params): View|Redirect|Response
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array&#124;string $params` | The parameters for the index action, which |

Return contract: `View&#124;Redirect&#124;Response`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace controller\interfaces;

use redirect\Redirect;
use response\Response;
use view\View;

// Integration helper: caller supplies the initialized component and inputs.
function useIController(\controller\interfaces\IController $component, string $rootDirPath): void
{
    $component->setRootPath($rootDirPath);
}
```

For a complete feature workflow, see [Controllers guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers).
