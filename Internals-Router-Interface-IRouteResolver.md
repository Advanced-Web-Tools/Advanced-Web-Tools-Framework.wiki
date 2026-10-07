# router\interface\IRouteResolver

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/interface/IRouteResolver.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouteResolver.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## IRouteResolver

### Declaration and architectural role

```php
interface IRouteResolver
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [resolve](#method-resolve) | `public function resolve(array $routes, IRequest $request): \router\matching\RouteResolution` |

<a id="method-resolve"></a>

### `resolve`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouteResolver.php#L8)

```php
public function resolve(array $routes, IRequest $request): \router\matching\RouteResolution;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$routes` | `array $routes` | */ |
| `$request` | `IRequest $request` | Request snapshot consumed by matching, method and security checks. |


@param IRoute[] $routes

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [router\matching\RouteResolution](Internals-Router-Matching-RouteResolution)
