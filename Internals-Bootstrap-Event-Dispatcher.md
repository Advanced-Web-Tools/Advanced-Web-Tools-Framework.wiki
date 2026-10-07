# bootstrap/event/dispatcher.php

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Bootstrap) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [bootstrap/event/dispatcher.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/bootstrap/event/dispatcher.php) · Snapshot `8411f4287706`.

Bootstrap scripts wire globals, constants and collaborators in a defined order. These files are executable entry points rather than a reusable class API.

## Imports and dependencies

```php
use event\EventDispatcher;
use router\events\EDynamicRouteListener;
```


## Execution and global state

The script below is executed by its caller. Constants, registered callbacks, global assignments, guards, included files and their order are preserved here. Unlike class methods, entry-point execution can start the CLI loop, route a request, emit output, or terminate the process.

```php
<?php
use event\EventDispatcher;
use router\events\EDynamicRouteListener;

global $routerManager;
global $eventDispatcher;

$dynamicRouteEvent = new EDynamicRouteListener();

$dynamicRouteEvent->addManager($routerManager);

$eventDispatcher->addListener("route.dynamic.add", $dynamicRouteEvent);

return $eventDispatcher;
```


## Related types

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [router\events\EDynamicRoute](Internals-Router-Events-EDynamicRoute)

- [router\events\EDynamicRouteListener](Internals-Router-Events-EDynamicRouteListener)
