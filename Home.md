# Welcome to Advanced Web Tools

AWT is a modular PHP framework for applications that execute on the server. Packages supply application behavior; the core coordinates their startup, routes requests, renders views, and delivers responses.

The guiding idea is simple: build a feature, connect its components, and let the framework execute it. You should be able to choose a useful organization for your application without modifying framework internals to create a controller or route.

## Read this wiki

- [Philosophy](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Philosophy): why AWT exists and what its design tries to achieve.
- [Architecture](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Architecture): the components and the path from entry point to response.
- [Core reference](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference): every framework class, interface, trait, enum, method, property, constant, and standalone function.
- [Development](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Guides): application development, extension points, and framework contribution.
- [Documentation maintenance](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Documentation): update the persistent reference when implementation changes.

Start with [getting started](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Getting-Started), then follow [routing and controllers](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Routing-And-Controllers). Core pages explain declarations and local behavior; development guides show how those pieces work together.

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

## Browse the Core reference

- [Administration](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Administration)
- [Bootstrap controllers](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Bootstrap-Controllers)
- [CLI](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-CLI)
- [Context](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Context)
- [Controllers](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Controllers)
- [Legacy media data](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Legacy-Media-Data)
- [Database and schema](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Database-And-Schema)
- [Events](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Events)
- [Exceptions](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Exceptions)
- [Installation](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Installation)
- [Middleware](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Middleware)
- [Models](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Models)
- [Object creation](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Object-Creation)
- [Package metadata](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Package-Metadata)
- [Legacy packages](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Legacy-Packages)
- [Navigation](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Navigation)
- [Rendering](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Rendering)
- [HTTP responses](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-HTTP-Responses)
- [Routing](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Routing)
- [Package execution](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Package-Execution)
- [Sessions](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Sessions)
- [Settings](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Settings)
- [Virtual filesystem](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Virtual-Filesystem)
- [Views](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Views)
- [Standalone functions](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Index-Standalone-Functions)

[Publishing and maintaining this wiki](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Publishing-the-Wiki).
