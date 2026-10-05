# `redirect\Redirect`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Navigation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Builds redirect destinations and records the last location for later navigation.

## How it works

Controller actions may return Redirect. Bootstrap emits its Location header and exits. Navigation helpers keep last-location/breadcrumb state separately from the route’s request dispatch.

## Declaration and source

Source: [awt_src/classes/redirect/Redirect.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/redirect/Redirect.php) (declaration near line 11).

```php
class Redirect extends BreadCrumbs
```

Related contracts and collaborators (including the parent reference where available):

- [`redirect\breadcrumbs\BreadCrumbs`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Redirect-Breadcrumbs-BreadCrumbs)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$routes`

```php
public array $routes = [];
```

Declared default: `[]`.

Used by `setRoutes()`, `route()`. These operations describe how the state is initialized, read, or changed.

### `$redirectTo`

```php
public string $redirectTo;
```

Used by `route()`, `back()`, `redirect()`, `getRedirectTo()`. These operations describe how the state is initialized, read, or changed.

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

### `setRoutes()`

Sets the routes for the redirection logic.
 This method assigns an array of routes to the `$routes` property. Each route is a key-value pair where the key is the route name, and the value is the corresponding URL. Updates `$this->routes`.

```php
public function setRoutes(array $routes): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $routes` | An associative array of routes. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->routes = $routes;
```

</details>

### `route()`

Sets the redirection URL based on a named route.
 This method accepts a route name, retrieves the corresponding URL from the `$routes` array, and assigns it to the `$redirectTo` property. Updates `$this->redirectTo`. Returns this instance for chaining on the successful path.

```php
public function route(string $name): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The name of the route. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->redirectTo = $this->routes[$name];
        return $this;
```

</details>

### `back()`

Sets the redirection URL to the last visited page.
 This method retrieves the last visited page URL (via the `getLast()` method inherited from BreadCrumbs) and assigns it to the `$redirectTo` property. Updates `$this->redirectTo`. Uses `getLast()`. Returns this instance for chaining on the successful path.

```php
public function back(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->redirectTo = $this->getLast();
        return $this;
```

</details>

### `redirect()`

Manually sets the redirection URL to a specific path.
 This method directly assigns a given path (or URL) to the `$redirectTo` property. Updates `$this->redirectTo`. Returns this instance for chaining on the successful path.

```php
public function redirect(string $path): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | The URL to which the user should be redirected. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->redirectTo = $path;
        return $this;
```

</details>

### `getRedirectTo()`

Returns `$this->redirectTo`.

```php
public function getRedirectTo(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->redirectTo;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace redirect;

use redirect\breadcrumbs\BreadCrumbs;

// The caller supplies an initialized Redirect implementation/instance.
function inspectRedirect(\redirect\Redirect $component): mixed
{
    return $component->getRedirectTo();
}
```

For a complete feature workflow, see [Navigation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
