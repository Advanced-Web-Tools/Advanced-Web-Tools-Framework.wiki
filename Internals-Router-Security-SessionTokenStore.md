# router\security\SessionTokenStore

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/security/SessionTokenStore.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/security/SessionTokenStore.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use router\interface\ICsrfTokenStore;
use session\SessionHandler;
```


## SessionTokenStore

### Declaration and architectural role

```php
final class SessionTokenStore implements ICsrfTokenStore
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `public function __construct(private readonly SessionHandler $session = new SessionHandler())` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(private readonly SessionHandler $session = new SessionHandler())` |
| [start](#method-start) | `private function start(): void` |
| [get](#method-get) | `public function get(string $name): ?string` |
| [put](#method-put) | `public function put(string $name, string $token): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/security/SessionTokenStore.php#L10)

```php
public function __construct(private readonly SessionHandler $session = new SessionHandler());
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$session` | `private readonly SessionHandler $session = new SessionHandler()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-start"></a>

### `start`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/security/SessionTokenStore.php#L12)

```php
private function start(): void
```


Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function start(): void
    {
        if (session_status() !== PHP_SESSION_ACTIVE) {
            $this->session->SessionHandler();
        }
        if (session_status() !== PHP_SESSION_ACTIVE) {
            throw new \RuntimeException('CSRF protection requires an active session.');
        }
    }
```


</details>

<a id="method-get"></a>

### `get`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/security/SessionTokenStore.php#L22)

```php
public function get(string $name): ?string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `is_string($token) ? $token : null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function get(string $name): ?string
    {
        $this->start();
        $token = $_SESSION[$name] ?? null;
        return is_string($token) ? $token : null;
    }
```


</details>

<a id="method-put"></a>

### `put`

[Source line 29](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/security/SessionTokenStore.php#L29)

```php
public function put(string $name, string $token): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$token` | `string $token` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Delegates to `start()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function put(string $name, string $token): void
    {
        $this->start();
        $_SESSION[$name] = $token;
    }
```


</details>

## Related types

- [router\interface\ICsrfTokenStore](Internals-Router-Interface-ICsrfTokenStore)

- [session\SessionHandler](Internals-Session-SessionHandler)
