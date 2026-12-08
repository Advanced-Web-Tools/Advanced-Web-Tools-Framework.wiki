# Framework Philosophy

[Home](Home) · [Developer Guide](Developer-Guide) · [Framework Internals](Framework-Internals)

Build the application you want to ship. Your package defines what users can do, the rules that govern those actions, and what they see. AWT runs the package and provides shared services for routing, rendering, database access, and file storage. The administrator configures those services for the installation, and your application uses them through AWT’s APIs.

For example, a task management app defines how tasks are created, assigned, and completed. It uses AWT to route requests and store tasks. An administrator can install the app on a compatible AWT instance through the Store.

## Organize around features

A package brings related behavior together. It can contain its own routes, controllers, views, services and database definitions.

For example, a website might have separate packages for a product catalogue, customer enquiries and an administration dashboard. Each package has a clear responsibility, making it easier to understand where a feature belongs and how it connects to the rest of the application.

Packages do not have to be small. A complete application can live in one package, with smaller runtime components organizing its startup.

## Keep the core focused

The framework's role is to coordinate the application and provide reusable services. Your application's rules and content belong in its packages.

The goal is to add or change features through package code whenever the existing APIs support it. This keeps application-specific changes away from the shared foundation and makes packages easier to reuse across projects.

## Make connections explicit

Packages declare their dependencies so the framework can check compatibility and run required packages first. Within a package, runtimes prepare services, register controllers and routes, or connect other runtime components.

When applications work together, they can depend on public interfaces, shared services, or events. A task management app can publish an event when a task is completed. An optional reporting app can listen for that event and update its reports. The task app works with or without the reporting app installed, and the reporting app only needs to know what the event contains.

## Separate responsibilities

Routes connect URLs to controller actions. Controllers handle requests, views present information, and models or repositories work with stored data. Runtimes organize startup rather than handling every request themselves.

These boundaries are useful because each part has a job that can be understood and changed on its own. They are a guide to organizing your application, not a requirement to create a separate package for every class.

## Build and distribute a package

Ship your application as a ZIP that a user can install through AWT. If the application uses PHP libraries, declare them in its `composer.json`, run Composer when preparing the release, and include the generated `vendor/` directory in the ZIP. Composer prepares the libraries your application uses. AWT installs the application and runs it on the target instance.

## Choose the application you need

AWT Framework provides the foundation for both standalone applications and an AWT CMS. CMS features belong at the application and package level; installing the framework alone does not install a complete CMS.

Start with the [first-package tutorial](Developer-Guide-First-Package) to see these ideas in practice. The [runtime guide](Developer-Guide-Runtimes) explains how components connect, and [events and objects](Developer-Guide-Events-and-Objects) covers cooperation between packages.
