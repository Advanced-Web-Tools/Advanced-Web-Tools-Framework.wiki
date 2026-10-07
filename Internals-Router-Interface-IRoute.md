# router\interface\IRoute

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/interface/IRoute.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use controller\Controller;
use event\EventDispatcher;
use middleware\IMiddleware;
use object\ObjectFactory;
use redirect\Redirect;
use response\Response;
use view\View;
```


## IRoute

### Declaration and architectural role

```php
interface IRoute
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [getName](#method-getname) | `public function getName(): ?string` |
| [setName](#method-setname) | `public function setName(string $name): self` |
| [getPath](#method-getpath) | `public function getPath(): string` |
| [getAction](#method-getaction) | `public function getAction(): string` |
| [getAlias](#method-getalias) | `public function getAlias(): ?string` |
| [setAlias](#method-setalias) | `public function setAlias(string $alias): self` |
| [isService](#method-isservice) | `public function isService(): bool` |
| [getController](#method-getcontroller) | `public function getController(): ObjectFactory\|Controller` |
| [setController](#method-setcontroller) | `public function setController(ObjectFactory\|Controller $controller): self` |
| [getEventDispatcher](#method-geteventdispatcher) | `public function getEventDispatcher(): EventDispatcher` |
| [addEventDispatcher](#method-addeventdispatcher) | `public function addEventDispatcher(EventDispatcher $eventDispatcher): self` |
| [getMiddleware](#method-getmiddleware) | `public function getMiddleware(): ?IMiddleware` |
| [addMiddleware](#method-addmiddleware) | `public function addMiddleware(IMiddleware $middleware): self` |
| [getMethod](#method-getmethod) | `public function getMethod(): string` |
| [setMethod](#method-setmethod) | `public function setMethod(string $method): self` |
| [requiresCsrf](#method-requirescsrf) | `public function requiresCsrf(): bool` |
| [withoutCsrf](#method-withoutcsrf) | `public function withoutCsrf(): self` |
| [match](#method-match) | `public function match(string $requestPath): ?array` |
| [route](#method-route) | `public function route(array $params = [], ?IRequest $request = null): View\|Redirect\|Response` |

<a id="method-getname"></a>

### `getName`

[Source line 15](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L15)

```php
public function getName(): ?string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setname"></a>

### `setName`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L16)

```php
public function setName(string $name): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getpath"></a>

### `getPath`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L17)

```php
public function getPath(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getaction"></a>

### `getAction`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L18)

```php
public function getAction(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getalias"></a>

### `getAlias`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L19)

```php
public function getAlias(): ?string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setalias"></a>

### `setAlias`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L20)

```php
public function setAlias(string $alias): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$alias` | `string $alias` | Resource alias or route metadata alias according to this component. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-isservice"></a>

### `isService`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L21)

```php
public function isService(): bool;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getcontroller"></a>

### `getController`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L22)

```php
public function getController(): ObjectFactory|Controller;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setcontroller"></a>

### `setController`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L23)

```php
public function setController(ObjectFactory|Controller $controller): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$controller` | `ObjectFactory\|Controller $controller` | Controller instance or lazy ObjectFactory depending on the union type. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-geteventdispatcher"></a>

### `getEventDispatcher`

[Source line 24](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L24)

```php
public function getEventDispatcher(): EventDispatcher;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-addeventdispatcher"></a>

### `addEventDispatcher`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L25)

```php
public function addEventDispatcher(EventDispatcher $eventDispatcher): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$eventDispatcher` | `EventDispatcher $eventDispatcher` | Dispatcher used for synchronous listener registration/dispatch and context propagation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getmiddleware"></a>

### `getMiddleware`

[Source line 26](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L26)

```php
public function getMiddleware(): ?IMiddleware;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-addmiddleware"></a>

### `addMiddleware`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L27)

```php
public function addMiddleware(IMiddleware $middleware): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$middleware` | `IMiddleware $middleware` | Middleware object or class name according to the component; route and storage return handling differ. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getmethod"></a>

### `getMethod`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L28)

```php
public function getMethod(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setmethod"></a>

### `setMethod`

[Source line 29](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L29)

```php
public function setMethod(string $method): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$method` | `string $method` | HTTP method token; validation/normalization follows the method policy. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-requirescsrf"></a>

### `requiresCsrf`

[Source line 30](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L30)

```php
public function requiresCsrf(): bool;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-withoutcsrf"></a>

### `withoutCsrf`

[Source line 31](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L31)

```php
public function withoutCsrf(): self;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-match"></a>

### `match`

[Source line 32](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L32)

```php
public function match(string $requestPath): ?array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$requestPath` | `string $requestPath` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-route"></a>

### `route`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRoute.php#L33)

```php
public function route(array $params = [], ?IRequest $request = null): View|Redirect|Response;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$params` | `array $params = []` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$request` | `?IRequest $request = null` | Request snapshot consumed by matching, method and security checks. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [controller\Controller](Internals-Controller-Controller)

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [middleware\IMiddleware](Internals-Middleware-IMiddleware)

- [object\ObjectFactory](Internals-Object-ObjectFactory)

- [redirect\Redirect](Internals-Redirect-Redirect)

- [response\Response](Internals-Response-Response)

- [view\View](Internals-View-View)
