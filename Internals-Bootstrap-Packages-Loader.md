# bootstrap/packages/loader.php

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Bootstrap) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [bootstrap/packages/loader.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/bootstrap/packages/loader.php) · Snapshot `8411f4287706`.

Bootstrap scripts wire globals, constants and collaborators in a defined order. These files are executable entry points rather than a reusable class API.

## Imports and dependencies

```php
use event\EventDispatcher;
use package\model\repository\PackageRepository;
use package\model\service\PackageService;
use runtime\Runtime;
use runtime\RuntimeCreator;
use runtime\RuntimeExecutor;
use runtime\RuntimeLoader;
use runtime\RuntimeOrchestrator;
```


## Execution and global state

The script below is executed by its caller. Constants, registered callbacks, global assignments, guards, included files and their order are preserved here. Unlike class methods, entry-point execution can start the CLI loop, route a request, emit output, or terminate the process.

```php
<?php
use event\EventDispatcher;
use package\model\repository\PackageRepository;
use package\model\service\PackageService;
use runtime\Runtime;
use runtime\RuntimeCreator;
use runtime\RuntimeExecutor;
use runtime\RuntimeLoader;
use runtime\RuntimeOrchestrator;

global $shared, $eventDispatcher, $cliHandler;

$service = new PackageService(new PackageRepository());
$runtimeLoader = new RuntimeLoader($service, new RuntimeCreator(Runtime::create()));
$runtimeLoader->load();
foreach ($runtimeLoader->getLoaded() as $runtime) $runtime->setEventDispatcher($eventDispatcher);

// Keep the loader's public registries available to the existing bootstrap and packages.
$loader = new RuntimeExecutor();
$loader->sharedObjects = $shared;
$loader->CLIHandler = $cliHandler ?? null;
$orchestrator = new RuntimeOrchestrator($loader, $runtimeLoader->getLoaded(), $service->getInstalled());
$orchestrator->run();
$shared = $loader->sharedObjects;
$eventDispatcher = $loader->eventDispatcher ?? $eventDispatcher;
return $loader;
```


## Related types

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [package\model\repository\PackageRepository](Internals-Package-Model-Repository-PackageRepository)

- [package\model\service\PackageService](Internals-Package-Model-Service-PackageService)

- [runtime\Runtime](Internals-Runtime-Runtime)

- [runtime\RuntimeCreator](Internals-Runtime-RuntimeCreator)

- [runtime\RuntimeExecutor](Internals-Runtime-RuntimeExecutor)

- [runtime\RuntimeLoader](Internals-Runtime-RuntimeLoader)

- [runtime\RuntimeOrchestrator](Internals-Runtime-RuntimeOrchestrator)
