# bootstrap/routes/default.php

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Bootstrap) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [bootstrap/routes/default.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/bootstrap/routes/default.php) · Snapshot `8411f4287706`.

Bootstrap scripts wire globals, constants and collaborators in a defined order. These files are executable entry points rather than a reusable class API.

## Imports and dependencies

```php
use context\Context;
use router\Router;
use \bootstrap\controllers\StorageController;
```


## Execution and global state

The script below is executed by its caller. Constants, registered callbacks, global assignments, guards, included files and their order are preserved here. Unlike class methods, entry-point execution can start the CLI loop, route a request, emit output, or terminate the process.

```php
<?php
use context\Context;
use router\Router;
use \bootstrap\controllers\StorageController;
require_once BASE_PATH . '/bootstrap/controllers/StorageController.php';

$controller = new StorageController();
$controller->setContext(new Context(BASE_PATH, "System", 0));

$request = $_SERVER['REQUEST_URI'] ?? '/';

$routes = [
    0 => new Router("/storage/{id}/{name}", "Index", $controller),
];

$requestPath = parse_url($request, PHP_URL_PATH);
if (is_string($requestPath) && str_starts_with($requestPath, '/awt_packages/')) {
    $segments = explode('/', substr($requestPath, strlen('/awt_packages/')));
    if (count($segments) >= 2) {
        $route = '/awt_packages/{package}';
        for ($i = 0; $i < count($segments) - 2; $i++) $route .= '/{resource' . $i . '}';
        $routes[] = new Router($route . '/{file}', 'Resource', $controller);
    }
}

return $routes;
```


## Related types

- [context\Context](Internals-Context-Context)

- [router\Router](Internals-Router-Router)

- [bootstrap\controllers\StorageController](Internals-Bootstrap-Controllers-StorageController)
