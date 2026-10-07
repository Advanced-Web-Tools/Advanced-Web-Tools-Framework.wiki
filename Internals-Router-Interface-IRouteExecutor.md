# router\interface\IRouteExecutor

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/interface/IRouteExecutor.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouteExecutor.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use redirect\Redirect;
use response\Response;
use router\interface\IRequest;
use router\interface\IRoute;
use view\View;
```


## IRouteExecutor

### Declaration and architectural role

```php
interface IRouteExecutor
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [execute](#method-execute) | `public function execute(IRoute $route, IRequest $request, array $params = []): View\|Redirect\|Response` |

<a id="method-execute"></a>

### `execute`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRouteExecutor.php#L14)

```php
public function execute(IRoute $route, IRequest $request, array $params = []): View|Redirect|Response;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$route` | `IRoute $route` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$request` | `IRequest $request` | Request snapshot consumed by matching, method and security checks. |
| `$params` | `array $params = []` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Enforce route policies before running middleware, events and the action.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [redirect\Redirect](Internals-Redirect-Redirect)

- [response\Response](Internals-Response-Response)

- [router\interface\IRequest](Internals-Router-Interface-IRequest)

- [router\interface\IRoute](Internals-Router-Interface-IRoute)

- [view\View](Internals-View-View)
