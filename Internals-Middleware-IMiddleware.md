# middleware\IMiddleware

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/middleware/IMiddleware.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/middleware/IMiddleware.php) · Snapshot `8411f4287706`.

Middleware is a handle() contract. Routes call one middleware instance before the controller action; storage authorization additionally interprets explicit false as denial.

## IMiddleware

### Declaration and architectural role

```php
interface IMiddleware
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [handle](#method-handle) | `public function handle()` |

<a id="method-handle"></a>

### `handle`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/middleware/IMiddleware.php#L7)

```php
public function handle();
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
