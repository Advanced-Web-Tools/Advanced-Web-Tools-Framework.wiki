# router\http\HttpMethod

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/http/HttpMethod.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/HttpMethod.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## HttpMethod

### Declaration and architectural role

```php
final class HttpMethod implements \router\interface\IMethodPolicy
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

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/HttpMethod.php#L7)

```php
public function normalize(string $method): string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$method` | `string $method` | HTTP method token; validation/normalization follows the method policy. |


Return expressions (including local callbacks): `$method`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function normalize(string $method): string
    {
        $method = strtoupper(trim($method));
        if (!preg_match('/^[A-Z]+$/D', $method)) {
            throw new \InvalidArgumentException('Invalid HTTP method.');
        }
        return $method;
    }
```


</details>

<a id="method-issafe"></a>

### `isSafe`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/HttpMethod.php#L16)

```php
public function isSafe(string $method): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$method` | `string $method` | HTTP method token; validation/normalization follows the method policy. |


Return expressions (including local callbacks): `in_array(strtoupper($method), ['GET', 'HEAD', 'OPTIONS'], true)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function isSafe(string $method): bool
    {
        return in_array(strtoupper($method), ['GET', 'HEAD', 'OPTIONS'], true);
    }
```


</details>

<a id="method-allows"></a>

### `allows`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/HttpMethod.php#L21)

```php
public function allows(string $routeMethod, string $requestMethod): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$routeMethod` | `string $routeMethod` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$requestMethod` | `string $requestMethod` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$routeMethod === $requestMethod || ($routeMethod === 'GET' && $requestMethod === 'HEAD')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function allows(string $routeMethod, string $requestMethod): bool
    {
        return $routeMethod === $requestMethod || ($routeMethod === 'GET' && $requestMethod === 'HEAD');
    }
```


</details>

<a id="method-allowed"></a>

### `allowed`

[Source line 26](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/HttpMethod.php#L26)

```php
public function allowed(string $routeMethod): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$routeMethod` | `string $routeMethod` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$routeMethod === 'GET' ? ['GET', 'HEAD'] : [$routeMethod]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function allowed(string $routeMethod): array
    {
        return $routeMethod === 'GET' ? ['GET', 'HEAD'] : [$routeMethod];
    }
```


</details>

## Related types

- [router\interface\IMethodPolicy](Internals-Router-Interface-IMethodPolicy)
