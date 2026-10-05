# `redirect\breadcrumbs\BreadCrumbs`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Navigation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Maintains breadcrumb/navigation state derived from configured routes.

## How it works

Controller actions may return Redirect. Bootstrap emits its Location header and exits. Navigation helpers keep last-location/breadcrumb state separately from the route’s request dispatch.

## Declaration and source

Source: [awt_src/classes/redirect/breadcrumbs/BreadCrumbs.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/redirect/breadcrumbs/BreadCrumbs.php) (declaration near line 11).

```php
class BreadCrumbs extends SessionHandler
```

Related contracts and collaborators (including the parent reference where available):

- [`session\SessionHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Session-SessionHandler)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$last`

```php
private string $last;
```

Used by `__construct()`, `setLast()`, `getLast()`. These operations describe how the state is initialized, read, or changed.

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
$this->SessionHandler();

        if (isset($_SESSION['last_page'])) {
            $this->last = $_SESSION["last_page"];
        } else {
            $this->last = $_SERVER["REQUEST_URI"];
            $_SESSION["last_page"] = $this->last;
        }
```

</details>

### `setLast()`

Sets the last page URL to the current page URL and stores it in the session.
 This method updates both the `$last` property and the session's `last_page` variable to the current request URI (`$_SERVER["REQUEST_URI"]`). Updates `$this->last`.

```php
public function setLast(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->last = $_SERVER["REQUEST_URI"];
        $_SESSION["last_page"] = $this->last;
```

</details>

### `getLast()`

Returns `$this->last`.

```php
public function getLast(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->last;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace redirect\breadcrumbs;

use session\SessionHandler;

// The caller supplies an initialized BreadCrumbs implementation/instance.
function inspectBreadCrumbs(\redirect\breadcrumbs\BreadCrumbs $component): mixed
{
    return $component->getLast();
}
```

For a complete feature workflow, see [Navigation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
