# `controller\Controller`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Controllers guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers)

## Purpose

Base controller with explicit root/view paths and package context. Inherits view rendering and bundle state.

## How it works

Controllers extend View and Render. They need explicit paths and render dependencies when returning HTML. RuntimeControllerAPI can attach package context to instances or factories, while Router sets viewName to the action before invoking it.

A concrete subclass must implement IController::index(array|string $params), returning View, Redirect, or Response. Additional route actions receive their matched parameter array.

## Declaration and source

Source: [awt_src/classes/controller/Controller.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/controller/Controller.php) (declaration near line 37).

```php
abstract class Controller extends View implements IController
```

Related contracts and collaborators (including the parent reference where available):

- [`context\Context`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Context)
- [`controller\interfaces\IController`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Controller-Interfaces-IController)
- [`view\View`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-View-View)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$controllerName`

```php
public string $controllerName;
```

Source annotation: `string $controllerName The name of the controller.`.

### `$rootDirPath`

```php
public string $rootDirPath;
```

Source annotation: `string $rootDirPath The root directory path for the controller.`.

### `$context`

```php
private ?Context $context = null;
```

Declared default: `null`.

Used by `setContext()`, `getContext()`. These operations describe how the state is initialized, read, or changed.

### `$shared`

```php
public array $shared = [];
```

Declared default: `[]`.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `setContext()`

Runs the setContext operation. Updates `$this->context`.

```php
public function setContext(Context $context): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `Context $context` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->context = $context;
```

</details>

### `getContext()`

Returns `$this->context`.

```php
public function getContext(): ?Context
```

Return contract: `?Context`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->context;
```

</details>

### `setRootPath()`

Sets the root directory path for the controller.
 This method allows the root directory path to be set, which can be used to locate views or other resources relative to this path. Updates `$this->rootDirPath`.

```php
final public function setRootPath(string $rootDirPath): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $rootDirPath` | The root directory path to set. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->rootDirPath = $rootDirPath;
```

</details>

### `setViewPath()`

Sets the view directory path for the controller.
 This method constructs the full path to the view directory by concatenating the root directory path with the provided relative path. Updates `$this->viewDirectory`.

```php
final public function setViewPath(string $path): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | The relative path to the view directory. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->viewDirectory = $this->rootDirPath . $path;
```

</details>

### `setName()`

Sets the name for controller. Updates `$this->controllerName`.

```php
final public function setName(string $name): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->controllerName = $name;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace controller;

use context\Context;
use
    controller\interfaces\IController;
use
    view\View;

// The caller supplies an initialized Controller implementation/instance.
function inspectController(\controller\Controller $component): mixed
{
    return $component->getContext();
}
```

For a complete feature workflow, see [Controllers guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers).
