# router\interface\IRequest

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/interface/IRequest.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRequest.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## IRequest

### Declaration and architectural role

```php
interface IRequest
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [path](#method-path) | `public function path(): string` |
| [method](#method-method) | `public function method(): string` |
| [csrfToken](#method-csrftoken) | `public function csrfToken(string $name = '_token'): mixed` |

<a id="method-path"></a>

### `path`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRequest.php#L7)

```php
public function path(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-method"></a>

### `method`

[Source line 8](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRequest.php#L8)

```php
public function method(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-csrftoken"></a>

### `csrfToken`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/interface/IRequest.php#L9)

```php
public function csrfToken(string $name = '_token'): mixed;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name = '_token'` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
