# Welcome to Advanced Web Tools

AWT is a modular PHP framework for applications that execute on the server. Packages supply application behavior; the core coordinates their startup, routes requests, renders views, and delivers responses.

The guiding idea is simple: build a feature, connect its components, and let the framework execute it. You should be able to choose a useful organization for your application without modifying framework internals to create a controller or route.

## Read this wiki

- [Philosophy](philosophy.md): why AWT exists and what its design tries to achieve.
- [Architecture](architecture.md): the components and the path from entry point to response.
- [Core reference](core/README.md): every framework class, interface, trait, enum, method, property, constant, and standalone function.
- [Development](development/README.md): application development, extension points, and framework contribution.
- [Documentation maintenance](development/documentation.md): update the persistent reference when implementation changes.

Start with [getting started](development/getting-started.md), then follow [routing and controllers](development/routing-and-controllers.md). Core pages explain declarations and local behavior; development guides show how those pieces work together.

## What this documentation promises

The reference describes the checked-in implementation. Native and legacy APIs are distinguished. Private and protected members are included for contributors, but are not promises of stable application APIs. Application packages, test fixtures, generated caches, and external vendor dependencies are outside the Core inventory. The integrated and customized BladeOne class is included.

Code examples state their bootstrap/dependency assumptions. Database settings and credentials are not reproduced. Features mentioned as future work in the repository README are not presented as implemented behavior.

## Example: a response produced on the server

Inside a registered controller action, return a response and let the bootstrap send it:

```php
public function hello(array $params): \response\Response
{
    return \response\Response::make(200)
        ->data(['greeting' => 'Hello ' . ($params['name'] ?? 'world')])
        ->asJson();
}
```

A route `/hello/{name}` supplies `$params['name']`. The browser receives a JSON response; the controller and application runtime remain on the server.
