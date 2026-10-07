# Developer Guide

[Home](Home) · [Installation Guide](Installation-Guide) · [Framework Internals](Framework-Internals)

AWT applications live in packages. Learn the startup and request APIs by building a small package, then add capabilities as needed. Examples are adapted from the inspected local `awt_packages/Branislav10` application: its linker, lazy controller factories, separate routers, request repositories, installer schema and Blade templates. Reusable examples use DemoSite, MessageHub and Reports instead of that application's domain-specific names.

## Learning sequence

| Order | Page | You will learn |
| --- | --- | --- |
| 1 | [First package](Developer-Guide-First-Package) | Create a manifest, runtime, route, controller and view. |
| 2 | [Package structure](Developer-Guide-Package-Structure) | Required files, metadata, dependency constraints and naming. |
| 3 | [Package lifecycle](Developer-Guide-Package-Lifecycle) | Install, enable, run, update, disable and remove packages. |
| 4 | [Runtimes](Developer-Guide-Runtimes) | Choose APIs, order linked components and use flags/hooks. |
| 5 | [Events and objects](Developer-Guide-Events-and-Objects) | Register listeners, communicate, share services and retrieve passable runtimes. |
| 6 | [Routing and controllers](Developer-Guide-Routing-and-Controllers) | Match requests, load controllers, apply middleware and protect forms. |
| 7 | [Views and resources](Developer-Guide-Views-and-Resources) | Render Blade, resolve assets and modify output through events. |
| 8 | [Database and models](Developer-Guide-Database-and-Models) | Query, hydrate, persist and relate records; define schema. |
| 9 | [Storage and caching](Developer-Guide-Storage-and-Caching) | Upload files, authorize access, use transient pools and cache data. |
| 10 | [Configuration and CLI](Developer-Guide-Configuration-and-CLI) | Read settings, register commands and use admin/session APIs. |
| 11 | [Responses and errors](Developer-Guide-Responses-and-Errors) | Return JSON/files/redirects and handle failures. |
| 12 | [Extension points](Developer-Guide-Extension-Points) | Replace collaborators and understand implementation limits. |

Guide snippets are either complete named files or explicitly labeled excerpts. Database-dependent examples assume the framework is installed. [Verification](Documentation-Verification) distinguishes syntax/API checks from deployment tests. Public signatures and the complete framework-owned API are linked from each topic's corresponding internals overview.
