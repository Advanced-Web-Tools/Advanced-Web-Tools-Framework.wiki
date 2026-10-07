# router\interface\IMethodPolicy

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/interface/IMethodPolicy.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IMethodPolicy.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## IMethodPolicy

### Declaration and architectural role

```php
interface IMethodPolicy
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [normalize](#method-normalize) | `public function normalize(string $method): string` |
| [isSafe](#method-issafe) | `public function isSafe(string $method): bool` |
| [allows](#method-allows) | `public function allows(string $routeMethod, string $requestMethod): bool` |
| [allowed](#method-allowed) | `public function allowed(string $routeMethod): array` |

<a id="method-normalize"></a>

### `normalize`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IMethodPolicy.php#L7)

```php
public function normalize(string $method): string;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$method` | `string $method` | HTTP method token; validation/normalization follows the method policy. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-issafe"></a>

### `isSafe`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IMethodPolicy.php#L8)

```php
public function isSafe(string $method): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$method` | `string $method` | HTTP method token; validation/normalization follows the method policy. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-allows"></a>

### `allows`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IMethodPolicy.php#L9)

```php
public function allows(string $routeMethod, string $requestMethod): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$routeMethod` | `string $routeMethod` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$requestMethod` | `string $requestMethod` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-allowed"></a>

### `allowed`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IMethodPolicy.php#L10)

```php
public function allowed(string $routeMethod): array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$routeMethod` | `string $routeMethod` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
