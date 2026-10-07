# controller\Controller

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/controller/Controller.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/controller/Controller.php) · Snapshot `8411f4287706`.

Controllers extend View and receive package context, paths and the dispatcher from their runtime or object factory. Route execution selects an action method.

## Imports and dependencies

```php
use context\Context;
use /**
 * Interface IController
 *
 * Defines the contract for controllers within the application.
 * Controllers implementing this interface are responsible for
 * handling requests and returning appropriate responses.
 */
    controller\interfaces\IController;
use /**
 * The View class is responsible for rendering templates and managing the output display.
 * This class typically handles the dynamic content replacement in templates and
 * facilitates the interaction between the controller and the user interface.
 */
    view\View;
```


## Controller

### Declaration and architectural role

```php
abstract class Controller extends View implements IController
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Abstract class representing a controller, which implements the IController interface.

This class provides functionality for managing controller-related properties,
including the controller name, the root directory path, and shared data. It
also defines methods for setting paths necessary for view rendering.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $controllerName | `public string $controllerName;` | @var string $controllerName The name of the controller. |
| $rootDirPath | `public string $rootDirPath;` | @var string $rootDirPath The root directory path for the controller. |
| $context | `private ?Context $context = null;` | Used by `setContext()`, `getContext()`. |
| $shared | `public array $shared = [];` | Declared extension/state field; no own method directly consumes it in this source file. |

### Method index

| Method | Signature |
| --- | --- |
| [setContext](#method-setcontext) | `public function setContext(Context $context): void` |
| [getContext](#method-getcontext) | `public function getContext(): ?Context` |
| [setRootPath](#method-setrootpath) | `final public function setRootPath(string $rootDirPath): void` |
| [setViewPath](#method-setviewpath) | `final public function setViewPath(string $path): void` |
| [setName](#method-setname) | `final public function setName(string $name): void` |

<a id="method-setcontext"></a>

### `setContext`

[Source line 51](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/controller/Controller.php#L51)

```php
public function setContext(Context $context): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$context` | `Context $context` | Package context object or package name according to the declared type. |


State writes: `$this->context`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setContext(Context $context): void
    {
        $this->context = $context;
    }
```


</details>

<a id="method-getcontext"></a>

### `getContext`

[Source line 56](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/controller/Controller.php#L56)

```php
public function getContext(): ?Context
```


Return expressions (including local callbacks): `$this->context`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getContext(): ?Context
    {
        return $this->context;
    }
```


</details>

<a id="method-setrootpath"></a>

### `setRootPath`

[Source line 70](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/controller/Controller.php#L70)

```php
final public function setRootPath(string $rootDirPath): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$rootDirPath` | `string $rootDirPath` | The root directory path to set. |


Sets the root directory path for the controller.

This method allows the root directory path to be set, which can be
used to locate views or other resources relative to this path.

@param string $rootDirPath The root directory path to set.
@return void

State writes: `$this->rootDirPath`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Sets the root directory path for the controller.
     *
     * This method allows the root directory path to be set, which can be
     * used to locate views or other resources relative to this path.
     *
     * @param string $rootDirPath The root directory path to set.
     * @return void
     */
    final public function setRootPath(string $rootDirPath): void
    {
        $this->rootDirPath = $rootDirPath;
    }
```


</details>

<a id="method-setviewpath"></a>

### `setViewPath`

[Source line 85](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/controller/Controller.php#L85)

```php
final public function setViewPath(string $path): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | The relative path to the view directory. |


Sets the view directory path for the controller.

This method constructs the full path to the view directory by
concatenating the root directory path with the provided relative
path.

@param string $path The relative path to the view directory.
@return void

State writes: `$this->viewDirectory`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Sets the view directory path for the controller.
     *
     * This method constructs the full path to the view directory by
     * concatenating the root directory path with the provided relative
     * path.
     *
     * @param string $path The relative path to the view directory.
     * @return void
     */
    final public function setViewPath(string $path): void
    {
        $this->viewDirectory = $this->rootDirPath . $path;
    }
```


</details>

<a id="method-setname"></a>

### `setName`

[Source line 95](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/controller/Controller.php#L95)

```php
final public function setName(string $name): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | * @return void |


Sets the name for controller.
@param string $name
@return void

State writes: `$this->controllerName`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Sets the name for controller.
     * @param string $name
     * @return void
     */
    final public function setName(string $name): void
    {
        $this->controllerName = $name;
    }
```


</details>

## Related types

- [context\Context](Internals-Context-Context)

- [controller\interfaces\IController](Internals-Controller-Interfaces-IController)

- [view\View](Internals-View-View)
