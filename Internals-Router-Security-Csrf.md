# router\security\Csrf

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/security/Csrf.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/security/Csrf.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use router\interface\ICsrfTokenManager;
use router\interface\ICsrfTokenStore;
```


## Csrf

### Declaration and architectural role

```php
final class Csrf implements ICsrfTokenManager
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `public function __construct(private readonly ICsrfTokenStore $store = new SessionTokenStore())` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(private readonly ICsrfTokenStore $store = new SessionTokenStore())` |
| [token](#method-token) | `public function token(string $name = '_token'): string` |
| [regenerate](#method-regenerate) | `public function regenerate(string $name = '_token'): string` |
| [validateToken](#method-validatetoken) | `public function validateToken(mixed $token, string $name = '_token'): bool` |

<a id="method-__construct"></a>

### `__construct`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/security/Csrf.php#L10)

```php
public function __construct(private readonly ICsrfTokenStore $store = new SessionTokenStore());
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$store` | `private readonly ICsrfTokenStore $store = new SessionTokenStore()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-token"></a>

### `token`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/security/Csrf.php#L12)

```php
public function token(string $name = '_token'): string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name = '_token'` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `$token !== null && $token !== '' ? $token : $this->regenerate($name)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function token(string $name = '_token'): string
    {
        $token = $this->store->get($name);
        return $token !== null && $token !== '' ? $token : $this->regenerate($name);
    }
```


</details>

<a id="method-regenerate"></a>

### `regenerate`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/security/Csrf.php#L18)

```php
public function regenerate(string $name = '_token'): string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name = '_token'` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `$token`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function regenerate(string $name = '_token'): string
    {
        $token = bin2hex(random_bytes(32));
        $this->store->put($name, $token);
        return $token;
    }
```


</details>

<a id="method-validatetoken"></a>

### `validateToken`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/security/Csrf.php#L25)

```php
public function validateToken(mixed $token, string $name = '_token'): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$token` | `mixed $token` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$name` | `string $name = '_token'` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `$expected !== null && $expected !== '' && is_string($token) && hash_equals($expected, $token)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function validateToken(mixed $token, string $name = '_token'): bool
    {
        $expected = $this->store->get($name);
        return $expected !== null && $expected !== '' && is_string($token)
            && hash_equals($expected, $token);
    }
```


</details>

## Related types

- [router\interface\ICsrfTokenManager](Internals-Router-Interface-ICsrfTokenManager)

- [router\interface\ICsrfTokenStore](Internals-Router-Interface-ICsrfTokenStore)
