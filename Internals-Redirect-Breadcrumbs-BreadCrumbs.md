# redirect\breadcrumbs\BreadCrumbs

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Responses) · [Developer guide](Developer-Guide-Responses-and-Errors)

Source: [awt_src/classes/redirect/breadcrumbs/BreadCrumbs.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/breadcrumbs/BreadCrumbs.php) · Snapshot `8411f4287706`.

Redirect stores a target consumed by the web bootstrap. Breadcrumbs keeps the last rendered page in the PHP session.

## Imports and dependencies

```php
use session\SessionHandler;
```


## BreadCrumbs

### Declaration and architectural role

```php
class BreadCrumbs extends SessionHandler
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

The BreadCrumbs class extends the SessionHandler class
and is responsible for managing the last visited page (breadcrumbs) in a session.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $last | `private string $last;` | Used by `__construct()`, `setLast()`, `getLast()`. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct()` |
| [setLast](#method-setlast) | `public function setLast(): void` |
| [getLast](#method-getlast) | `public function getLast(): string` |

<a id="method-__construct"></a>

### `__construct`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/breadcrumbs/BreadCrumbs.php#L15)

```php
public function __construct()
```


State writes: `$this->last`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct()
    {
        $this->SessionHandler();

        if (isset($_SESSION['last_page'])) {
            $this->last = $_SESSION["last_page"];
        } else {
            $this->last = $_SERVER["REQUEST_URI"];
            $_SESSION["last_page"] = $this->last;
        }

    }
```


</details>

<a id="method-setlast"></a>

### `setLast`

[Source line 34](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/breadcrumbs/BreadCrumbs.php#L34)

```php
public function setLast(): void
```


Sets the last page URL to the current page URL and stores it in the session.

This method updates both the `$last` property and the session's `last_page` variable
to the current request URI (`$_SERVER["REQUEST_URI"]`).

State writes: `$this->last`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Sets the last page URL to the current page URL and stores it in the session.
     *
     * This method updates both the `$last` property and the session's `last_page` variable
     * to the current request URI (`$_SERVER["REQUEST_URI"]`).
     */
    public function setLast(): void
    {
        $this->last = $_SERVER["REQUEST_URI"];
        $_SESSION["last_page"] = $this->last;
    }
```


</details>

<a id="method-getlast"></a>

### `getLast`

[Source line 45](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/redirect/breadcrumbs/BreadCrumbs.php#L45)

```php
public function getLast(): string
```


Returns the last visited page URL.

@return string The value of `$last`, which stores the last page visited.

Return expressions (including local callbacks): `$this->last`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Returns the last visited page URL.
     *
     * @return string The value of `$last`, which stores the last page visited.
     */
    public function getLast(): string
    {
        return $this->last;
    }
```


</details>

## Related types

- [session\SessionHandler](Internals-Session-SessionHandler)
