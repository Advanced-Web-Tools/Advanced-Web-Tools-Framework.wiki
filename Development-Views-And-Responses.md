# Views and responses

Controller actions return a View, Redirect, or Response. Bootstrap chooses delivery based on that returned type. HTML templates execute on the server; public assets are delivered separately.

## HTML preparation

Controller inherits View and Render. Configure rootDirPath/viewDirectory, localAssetPath, packageName, and eventDispatcher before rendering. Router sets viewName to the action name; an action can override it to choose a different template.

`view($data)` sets the bundle, exposes its entries as render properties, and initializes the DOM by including the view file. `render()` then runs BladeOne with the bundle, loads compiled HTML into the DOM, dispatches render.ready, and returns the DOM serialization. Templates therefore pass through preparation and compilation; keep application side effects out of templates. Use bundle names that do not overwrite controller/render state.

Templates use `.awt.php`. Blade inheritance/sections are handled by BladeOne. Render::loadTemplate currently reloads DOM state; older comments about it performing inheritance are historical. Automatic compilation notices template/compiler changes.

`@asset` uses the configured local asset dictionary, `@data` uses legacy package data records, and `@resource` resolves package aliases at render time and preserves resolved subdirectories. Resource output is escaped and URL encoded. A physical lookup is still subject to PublicResource rules when the browser requests the generated URL.

## Response delivery

Response stores status/message/headers/payload and resolves a sender. Explicit MIME wins, then a file extension, then a supported Accept type, then JSON. For JSON array payloads it emits status/message/data. `file()` supplies a path, not file contents. `send()` emits headers and output; actions normally return the Response so bootstrap calls it once.

SenderRegistry is replaceable via Response::setRegistry. Custom senders implement SenderInterface. Media helpers may support partial delivery; consult their Core methods for range branches. For unknown storage extensions, the built-in controller uses binary delivery rather than Accept-based inference.

Redirect objects are handled by bootstrap with a Location header. Response::redirect emits a header and exits immediately; it does not return a response object for later delivery.

Core references: [View](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-View-View), [Render](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-Render), [BladeOne](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-TemplateEngine-BladeOne), [Response](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Response).

## Example: render an HTML greeting

After resolving a controller through the package API/factory, configure it:

```php
$controller->setRootPath($packageRoot);
$controller->setViewPath('/views/');
$controller->localAssetPath = '/awt_packages/Hello/views/assets';
$controller->packageName = 'Hello';
$controller->eventDispatcher = $dispatcher;
```

Its routed action:

```php
public function hello(array $params): \view\View
{
    return $this->view(['greeting' => 'Hello ' . ($params['name'] ?? 'world')]);
}
```

`views/hello.awt.php`:

```blade
<!doctype html>
<html lang="en">
<head><title>Greeting</title></head>
<body>
    <h1>{{ $greeting }}</h1>
    <img src="@resource('views/assets/logo.png')" alt="Hello logo">
</body>
</html>
```

The standard escaped Blade interpolation renders the greeting. The image must exist at an allowed public asset path to be delivered.
