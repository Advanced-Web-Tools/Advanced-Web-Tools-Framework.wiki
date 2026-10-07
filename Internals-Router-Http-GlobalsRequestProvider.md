# router\http\GlobalsRequestProvider

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/http/GlobalsRequestProvider.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/GlobalsRequestProvider.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use router\interface\IRequest;
use router\interface\IRequestProvider;
```


## GlobalsRequestProvider

### Declaration and architectural role

```php
final class GlobalsRequestProvider implements IRequestProvider
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [current](#method-current) | `public function current(): IRequest` |

<a id="method-current"></a>

### `current`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/http/GlobalsRequestProvider.php#L10)

```php
public function current(): IRequest
```


Return expressions (including local callbacks): `new Request($_SERVER, $_POST, $body)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function current(): IRequest
    {
        $body = '';
        if (str_starts_with(strtolower($_SERVER['CONTENT_TYPE'] ?? ''), 'application/x-www-form-urlencoded')) {
            $body = file_get_contents('php://input') ?: '';
        }
        return new Request($_SERVER, $_POST, $body);
    }
```


</details>

## Related types

- [router\interface\IRequest](Internals-Router-Interface-IRequest)

- [router\interface\IRequestProvider](Internals-Router-Interface-IRequestProvider)
