# redirect\Redirect

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Responses) · [Developer guide](Developer-Guide-Responses-and-Errors)

Source: [awt_src/classes/redirect/Redirect.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/Redirect.php) · Snapshot `8411f4287706`.

Redirect stores a target consumed by the web bootstrap. Breadcrumbs keeps the last rendered page in the PHP session.

## Imports and dependencies

```php
use redirect\breadcrumbs\BreadCrumbs;
```


## Redirect

### Declaration and architectural role

```php
class Redirect extends BreadCrumbs
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

The Redirect class extends the BreadCrumbs class and is responsible for managing
redirection logic, including routing, custom redirects, and going back to the previous page.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $routes | `public array $routes = [];` | Used by `setRoutes()`, `route()`. |
| $redirectTo | `public string $redirectTo;` | Used by `route()`, `back()`, `redirect()`, `getRedirectTo()`. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct()` |
| [setRoutes](#method-setroutes) | `public function setRoutes(array $routes): void` |
| [route](#method-route) | `public function route(string $name): self` |
| [back](#method-back) | `public function back(): self` |
| [redirect](#method-redirect) | `public function redirect(string $path): self` |
| [getRedirectTo](#method-getredirectto) | `public function getRedirectTo(): string` |

<a id="method-__construct"></a>

### `__construct`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/Redirect.php#L16)

```php
public function __construct()
```


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct()
    {
        parent::__construct();
    }
```


</details>

<a id="method-setroutes"></a>

### `setRoutes`

[Source line 30](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/Redirect.php#L30)

```php
public function setRoutes(array $routes): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$routes` | `array $routes` | An associative array of routes. |


Sets the routes for the redirection logic.

This method assigns an array of routes to the `$routes` property.
Each route is a key-value pair where the key is the route name,
and the value is the corresponding URL.

@param array $routes An associative array of routes.

State writes: `$this->routes`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Sets the routes for the redirection logic.
     *
     * This method assigns an array of routes to the `$routes` property.
     * Each route is a key-value pair where the key is the route name,
     * and the value is the corresponding URL.
     *
     * @param array $routes An associative array of routes.
     */
    public function setRoutes(array $routes): void
    {
        $this->routes = $routes;
    }
```


</details>

<a id="method-route"></a>

### `route`

[Source line 45](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/Redirect.php#L45)

```php
public function route(string $name): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | The name of the route. |


Sets the redirection URL based on a named route.

This method accepts a route name, retrieves the corresponding URL from the `$routes` array,
and assigns it to the `$redirectTo` property.

@param string $name The name of the route.
@return self Returns the instance of the Redirect class to allow method chaining.

State writes: `$this->redirectTo`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Sets the redirection URL based on a named route.
     *
     * This method accepts a route name, retrieves the corresponding URL from the `$routes` array,
     * and assigns it to the `$redirectTo` property.
     *
     * @param string $name The name of the route.
     * @return self Returns the instance of the Redirect class to allow method chaining.
     */
    public function route(string $name): self
    {
        $this->redirectTo = $this->routes[$name];
        return $this;
    }
```


</details>

<a id="method-back"></a>

### `back`

[Source line 59](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/Redirect.php#L59)

```php
public function back(): self
```


Sets the redirection URL to the last visited page.

This method retrieves the last visited page URL (via the `getLast()` method inherited
from BreadCrumbs) and assigns it to the `$redirectTo` property.

@return self Returns the instance of the Redirect class to allow method chaining.

State writes: `$this->redirectTo`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Sets the redirection URL to the last visited page.
     *
     * This method retrieves the last visited page URL (via the `getLast()` method inherited
     * from BreadCrumbs) and assigns it to the `$redirectTo` property.
     *
     * @return self Returns the instance of the Redirect class to allow method chaining.
     */
    public function back(): self
    {
        $this->redirectTo = $this->getLast();
        return $this;
    }
```


</details>

<a id="method-redirect"></a>

### `redirect`

[Source line 73](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/Redirect.php#L73)

```php
public function redirect(string $path): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | The URL to which the user should be redirected. |


Manually sets the redirection URL to a specific path.

This method directly assigns a given path (or URL) to the `$redirectTo` property.

@param string $path The URL to which the user should be redirected.
@return self Returns the instance of the Redirect class to allow method chaining.

State writes: `$this->redirectTo`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Manually sets the redirection URL to a specific path.
     *
     * This method directly assigns a given path (or URL) to the `$redirectTo` property.
     *
     * @param string $path The URL to which the user should be redirected.
     * @return self Returns the instance of the Redirect class to allow method chaining.
     */
    public function redirect(string $path): self
    {
        $this->redirectTo = $path;
        return $this;
    }
```


</details>

<a id="method-getredirectto"></a>

### `getRedirectTo`

[Source line 87](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/Redirect.php#L87)

```php
public function getRedirectTo(): string
```


Retrieves the current redirection URL.

This method returns the value of the `$redirectTo` property, which contains
the URL to which the user will be redirected.

@return string The URL to redirect to.

Return expressions (including local callbacks): `$this->redirectTo`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Retrieves the current redirection URL.
     *
     * This method returns the value of the `$redirectTo` property, which contains
     * the URL to which the user will be redirected.
     *
     * @return string The URL to redirect to.
     */
    public function getRedirectTo(): string
    {
        return $this->redirectTo;
    }
```


</details>

## Related types

- [redirect\breadcrumbs\BreadCrumbs](Internals-Redirect-Breadcrumbs-BreadCrumbs)
