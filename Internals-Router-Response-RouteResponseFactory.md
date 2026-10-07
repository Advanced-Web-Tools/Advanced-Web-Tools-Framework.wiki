# router\response\RouteResponseFactory

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/response/RouteResponseFactory.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/response/RouteResponseFactory.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use response\Response;
use router\interface\IRouteResponseFactory;
```


## RouteResponseFactory

### Declaration and architectural role

```php
final class RouteResponseFactory implements IRouteResponseFactory
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [notFound](#method-notfound) | `public function notFound(): Response` |
| [methodNotAllowed](#method-methodnotallowed) | `public function methodNotAllowed(array $allowed): Response` |
| [csrfRejected](#method-csrfrejected) | `public function csrfRejected(): Response` |

<a id="method-notfound"></a>

### `notFound`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/response/RouteResponseFactory.php#L10)

```php
public function notFound(): Response
```


Return expressions (including local callbacks): `Response::make(404, 'Not Found')->asHtml()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function notFound(): Response
    {
        return Response::make(404, 'Not Found')->asHtml();
    }
```


</details>

<a id="method-methodnotallowed"></a>

### `methodNotAllowed`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/response/RouteResponseFactory.php#L15)

```php
public function methodNotAllowed(array $allowed): Response
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$allowed` | `array $allowed` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `Response::make(405, 'Method Not Allowed') ->header('Allow', implode(', ', $allowed))->asJson()`.

External effects include `header`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function methodNotAllowed(array $allowed): Response
    {
        return Response::make(405, 'Method Not Allowed')
            ->header('Allow', implode(', ', $allowed))->asJson();
    }
```


</details>

<a id="method-csrfrejected"></a>

### `csrfRejected`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/response/RouteResponseFactory.php#L21)

```php
public function csrfRejected(): Response
```


Return expressions (including local callbacks): `Response::make(403, 'Invalid CSRF token')->asJson()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function csrfRejected(): Response
    {
        return Response::make(403, 'Invalid CSRF token')->asJson();
    }
```


</details>

## Related types

- [response\Response](Internals-Response-Response)

- [router\interface\IRoute](Internals-Router-Interface-IRoute)

- [router\interface\IRouteResponseFactory](Internals-Router-Interface-IRouteResponseFactory)
