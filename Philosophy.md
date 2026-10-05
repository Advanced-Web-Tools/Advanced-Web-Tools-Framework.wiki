# Why AWT exists

AWT follows three principles stated by its creator: applications belong on the server, developers should focus on creating behavior rather than managing rigid file placement, and modularity should shape the framework.

## Applications execute on the server

The application owns its domain logic, data access, package startup, and request decisions on the server. Clients receive the output needed to interact: rendered HTML, structured responses, and explicitly public assets. JavaScript can improve the interface without requiring the entire application to be delivered to the browser.

In AWT, package PHP files execute through the runtime. Controllers return views, redirects, or responses. Blade templates compile on the server. PublicResource separately decides which package assets can be delivered over HTTP. Internal resource lookup can locate source files without making those files public.

This is an architectural preference, not a claim that all client-side code is forbidden. Styles, scripts, images, fonts, and media still have a place in the user interface.

## File organization serves the feature

Creating a route should express a URL, an action, and its controller. Creating a controller should express request behavior. Package components can be discovered from explicitly linked files; controller factories can point at files chosen by the developer. A feature can live together instead of being split across a mandatory global controllers/routes hierarchy.

The current implementation still has anchors: executable packages have `main.php` in the package root, manifests have `manifest.json`, and namespace autoloading maps names to paths. Explicit ObjectFactory and linker paths provide flexibility inside that boundary. View paths are configured explicitly, including the separators needed for path concatenation.

The principle is to minimize organization work, not to pretend that file resolution disappears. Examples use readable folders as a convention; those folder names are not runtime requirements.

## Modularity is the unit of growth

A package groups related functionality. Its manifest identifies it and declares dependencies. Its API exposes lifecycle work. Linked components can separate routing, controllers, and services when that makes the feature clearer. A small package can use one runtime component.

Interfaces separate responsibilities: a database provider executes SQL, a repository stores metadata, a service hydrates package objects, a sender delivers a response, and an owner strategy places stored files. Constructor injection makes these boundaries replaceable where the implementation provides a contract.

Events connect components without requiring every participant to know every other participant. Shared services and passable runtime instances offer explicit collaboration across package startup. They last for the request; they are not a persistent application-wide dependency container.

## Design choices and present limits

Prefer application packages and supported contracts when adding behavior. Core changes remain appropriate when fixing the framework itself. Declarative dependencies express availability/version requirements; runtime waits express execution order. These are related but distinct tools.

The framework currently bootstraps installed executable packages before request dispatch. It does not automatically execute only the controller package for the requested page. Routing is path-based and does not provide HTTP-method constraints in Router. These details matter when assessing the implementation against the philosophy.

## Example: organize by feature

```text
awt_packages/Hello/
├── manifest.json
├── main.php
└── greeting/
    ├── http.php
    ├── GreetingController.php
    └── views/
        └── hello.awt.php
```

`main.php` can link `/greeting/http.php`. An ObjectFactory can load `/greeting/GreetingController.php`, and `setViewPath('/greeting/views/')` can configure its views. The route still describes `/hello/{name}` and the `hello` action. The feature’s organization belongs to the developer.
