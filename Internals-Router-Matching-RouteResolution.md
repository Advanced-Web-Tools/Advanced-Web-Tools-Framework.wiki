# router\matching\RouteResolution

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/matching/RouteResolution.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/matching/RouteResolution.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use router\interface\IRoute;
```


## RouteResolution

### Declaration and architectural role

```php
final class RouteResolution
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `public readonly ?IRoute $route = null` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `public readonly array $params = []` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `public readonly array $allowed = []` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( public readonly ?IRoute $route = null, public readonly array $params = [], public readonly array $allowed = [], )` |

<a id="method-__construct"></a>

### `__construct`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/matching/RouteResolution.php#L9)

```php
public function __construct(
        public readonly ?IRoute $route = null,
        public readonly array $params = [],
        public readonly array $allowed = [],
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$route` | `public readonly ?IRoute $route = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$params` | `public readonly array $params = []` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$allowed` | `public readonly array $allowed = []` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

## Related types

- [router\interface\IRoute](Internals-Router-Interface-IRoute)
