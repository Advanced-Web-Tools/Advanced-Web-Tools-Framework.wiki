# router\http\Request

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/http/Request.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/Request.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Request

### Declaration and architectural role

```php
final class Request implements \router\interface\IRequest
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

A request snapshot, independent of PHP globals after construction.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private readonly array $server = []` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private readonly array $post = []` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private readonly string $body = ''` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private readonly array $server = [], private readonly array $post = [], private readonly string $body = '', )` |
| [path](#method-path) | `public function path(): string` |
| [method](#method-method) | `public function method(): string` |
| [csrfToken](#method-csrftoken) | `public function csrfToken(string $name = '_token'): mixed` |

<a id="method-__construct"></a>

### `__construct`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/Request.php#L8)

```php
public function __construct(
        private readonly array $server = [],
        private readonly array $post = [],
        private readonly string $body = '',
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$server` | `private readonly array $server = []` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$post` | `private readonly array $post = []` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$body` | `private readonly string $body = ''` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-path"></a>

### `path`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/Request.php#L14)

```php
public function path(): string
```


Return expressions (including local callbacks): `parse_url($this->server['REQUEST_URI'] ?? '/', PHP_URL_PATH) ?: '/'`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function path(): string
    {
        return parse_url($this->server['REQUEST_URI'] ?? '/', PHP_URL_PATH) ?: '/';
    }
```


</details>

<a id="method-method"></a>

### `method`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/Request.php#L19)

```php
public function method(): string
```


Return expressions (including local callbacks): `strtoupper($override)`; `$method`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function method(): string
    {
        $method = strtoupper($this->server['REQUEST_METHOD'] ?? 'GET');
        $override = $this->post['_method'] ?? null;
        if ($method === 'POST' && is_string($override)
            && in_array(strtoupper($override), ['PUT', 'PATCH', 'DELETE'], true)) {
            return strtoupper($override);
        }
        return $method;
    }
```


</details>

<a id="method-csrftoken"></a>

### `csrfToken`

[Source line 31](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/Request.php#L31)

```php
public function csrfToken(string $name = '_token'): mixed
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name = '_token'` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return malformed values unchanged so validation can reject them.

Return expressions (including local callbacks): `$token`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Return malformed values unchanged so validation can reject them. */
    public function csrfToken(string $name = '_token'): mixed
    {
        $token = $this->server['HTTP_X_CSRF_TOKEN'] ?? $this->post[$name] ?? null;
        if ($token === null && str_starts_with(strtolower($this->server['CONTENT_TYPE'] ?? ''), 'application/x-www-form-urlencoded')) {
            parse_str($this->body, $fields);
            $token = $fields[$name] ?? null;
        }
        return $token;
    }
```


</details>

## Related types

- [router\interface\IRequest](Internals-Router-Interface-IRequest)
