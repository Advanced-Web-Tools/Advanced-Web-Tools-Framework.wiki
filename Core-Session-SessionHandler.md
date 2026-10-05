# `session\SessionHandler`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Sessions guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Sessions-And-Admin)

## Purpose

Explicit session initialization and expiration/regeneration helper. SessionHandler() is an ordinary method, not a PHP constructor.

## How it works

Call SessionHandler() explicitly to configure/start the session and apply expiration/ID regeneration logic. The class does not implement PHP’s SessionHandlerInterface and is not a custom session save handler.

The PHPDoc mentions IP binding, but the current method does not check a client IP. SessionHandler() is not __construct(); construction alone does not start a session.

## Declaration and source

Source: [awt_src/classes/session/SessionHandler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/session/SessionHandler.php) (declaration near line 7).

```php
class SessionHandler
```

Related contracts and collaborators (including the parent reference where available):

- [`setting\Config`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Setting-Config)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$time`

```php
private string $time;
```

Used by `SessionHandler()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `SessionHandler()`

Initializes and manages session handling.
 - Starts the session if it’s not already active. - Configures session cookie parameters such as SameSite, Secure, and HttpOnly based on configuration. - Tracks session start time and manages session expiration and ID regeneration. - Optionally binds session to a client IP address to prevent session hijacking. - Clears the session when necessary (e.g., expiration, IP mismatch). Updates `$this->time`. Uses `sessionClearing()`.

```php
public function SessionHandler(): bool
```

Return contract: `bool`.

Direct effects visible in this implementation: session changes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->time = time();

        if (session_status() !== PHP_SESSION_ACTIVE) {
            $sameSite = Config::getConfig("AWT", "Session SameSite")->getValue();
            $sameSite = ($sameSite == 'true') ? "Strict" : "None";

            $secure = Config::getConfig("AWT", "Session HTTPS Only")->getValue() == 'true';
            $httpOnly = Config::getConfig("AWT", "Session HTTP Only")->getValue() == 'true';

            session_set_cookie_params([
                "SameSite" => $sameSite,
                "Secure" => $secure,
                "HttpOnly" => $httpOnly
            ]);

            session_start();
        }

        $_SESSION['sessionInfo']['started'] = $_SESSION['sessionInfo']['started'] ?? $this->time;

        if (isset($_SESSION['sessionInfo']['expires'])) {
            if ($_SESSION['sessionInfo']['expires'] < $this->time) {
                $this->sessionClearing();
            } else {
                $_SESSION['sessionInfo']['expires'] += Config::getConfig("AWT", "Session ID Regeneration Time")->getValue();
            }
        }

        if (isset($_SESSION['sessionInfo']['regenerate_id'])) {
            if ($this->time - $_SESSION['sessionInfo']['regenerate_id'] > 10) {
                $_SESSION['sessionInfo']['regenerate_id'] = $this->time;
                session_regenerate_id(true);
            }
        } else {
            $_SESSION['sessionInfo']['regenerate_id'] = $this->time;
        }

        return true;
```

</details>

### `sessionClearing()`

Runs the sessionClearing operation.

```php
protected function sessionClearing(): void
```

Return contract: `void`.

Direct effects visible in this implementation: session changes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
unset($_SESSION);
        unset($_COOKIE['LAST_IP']);
        session_destroy();
```

</details>

### `sessionDumper()`

Runs the sessionDumper operation.

```php
public function sessionDumper(): void
```

Return contract: `void`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
var_dump($_SESSION);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace session;

use setting\Config;

$sessions = new \session\SessionHandler();
$sessions->SessionHandler(); // call before sending response headers
```

For a complete feature workflow, see [Sessions guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Sessions-And-Admin).
