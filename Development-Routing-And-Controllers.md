# Routing and controllers

A Router connects a path pattern, an action name, and a Controller instance or ObjectFactory. A RuntimeRouterAPI collects these routers for bootstrap. The controller does not have to live in a globally prescribed controllers directory.

## Matching and dispatch

RouterManager removes the query string from REQUEST_URI and tries routes in registration order. A placeholder such as `{name}` matches one entire slash-separated segment. The segment count must match; `/` only matches `/`. Matching returns an associative array, and the action receives that array as its single argument.

Router has no HTTP-method constraint and no automatic input validation/type conversion. Action code can check the request method when required. Duplicate route names or paths replace entries in the corresponding manager indexes, so use distinct names/paths.

The optional middleware’s `handle()` runs before controller resolution. Route middleware’s return value is ignored; it must interrupt flow itself when denying a request. This differs from storage authorization, where false explicitly denies access.

Every concrete controller must implement IController::index(array|string $params), even when its registered route uses another action. Factories declare Controller as their expected type. Creation occurs when the route is invoked. The route then retains the created controller. Router sets viewName to the action, supplies the controller’s context responder when available, dispatches route.enter, and invokes the action.

## Native package wiring

For a minimal endpoint, main.php itself can extend RuntimeRouterAPI, create a controller factory, and register a route. For larger features, split registration into linked files or use RuntimeControllerAPI for named controllers. When overriding environmentSetup on any runtime base, call the parent so its capability flags are retained.

The example below uses an explicit factory and supplies package context itself. It has no HTML dependencies because the action returns Response. Install/enable the package as explained in [getting started](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Getting-Started). Use the [manifest](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules) example with the name Hello.

Core references: [Router](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Router), [RouterManager](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Router-Manager-RouterManager), [Controller](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Controller-Controller), [ObjectFactory](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectFactory), [RuntimeRouterAPI](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Api-RuntimeRouterAPI).

## Example: complete Hello endpoint

`awt_packages/Hello/main.php`:

```php
<?php
final class HelloMain extends \runtime\api\RuntimeRouterAPI
{
    public function main(): void
    {
        $context = new \context\Context($this->rootPath, $this->name, (string) $this->id);
        $factory = (new \object\ObjectFactory())
            ->setClassPath($this->rootPath . '/greeting/GreetingController.php')
            ->setType(\controller\Controller::class)
            ->setProperties([
                'controllerName' => 'Greeting',
                'packageName' => $this->name,
                'eventDispatcher' => $this->eventDispatcher,
            ])
            ->addMethodCall('setContext')
            ->addMethodArgs('setContext', [$context]);

        $this->addRouter(
            (new \router\Router('/hello/{name}', 'hello', $factory))
                ->setName('hello')
        );
    }
}
```

`awt_packages/Hello/greeting/GreetingController.php`:

```php
<?php
final class GreetingController extends \controller\Controller
{
    public function index(array|string $params): \response\Response
    {
        return $this->hello(is_array($params) ? $params : ['name' => $params]);
    }

    public function hello(array $params): \response\Response
    {
        $name = trim($params['name'] ?? 'world');
        return \response\Response::make(200)
            ->data(['greeting' => 'Hello ' . $name])
            ->asJson();
    }
}
```

A request to `/hello/Ada` returns the framework JSON envelope with `data.greeting` equal to `Hello Ada`. Neither directory name `greeting` nor controller filename discovery requires editing the core.
