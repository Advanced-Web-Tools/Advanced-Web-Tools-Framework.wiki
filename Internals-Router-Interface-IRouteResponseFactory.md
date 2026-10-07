# router\interface\IRouteResponseFactory

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/interface/IRouteResponseFactory.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouteResponseFactory.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## IRouteResponseFactory

### Declaration and architectural role

```php
interface IRouteResponseFactory
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [notFound](#method-notfound) | `public function notFound(): \response\Response` |
| [methodNotAllowed](#method-methodnotallowed) | `public function methodNotAllowed(array $allowed): \response\Response` |
| [csrfRejected](#method-csrfrejected) | `public function csrfRejected(): \response\Response` |

<a id="method-notfound"></a>

### `notFound`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouteResponseFactory.php#L7)

```php
public function notFound(): \response\Response;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-methodnotallowed"></a>

### `methodNotAllowed`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouteResponseFactory.php#L8)

```php
public function methodNotAllowed(array $allowed): \response\Response;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$allowed` | `array $allowed` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-csrfrejected"></a>

### `csrfRejected`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouteResponseFactory.php#L9)

```php
public function csrfRejected(): \response\Response;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [response\Response](Internals-Response-Response)
