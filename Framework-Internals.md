# Framework Internals

[Home](Home) · [Developer Guide](Developer-Guide) · [Source inventory](Internals-Source-Inventory)

This technical reference describes the inspected AWT 27.0.0 working tree, based on commit `8411f4287706f7cb60b2642a6fe4a693522cf8f4`. Each component page preserves declarations and signatures, explains its subsystem role, identifies state writes/return paths/explicit failures, and includes implementation traces for exact validation and interaction order. Private and protected members are included. Source descriptions are retained with discrepancies linked; code takes precedence over stale comments.

## Architecture

```mermaid
flowchart TD
    Boot[Bootstrap and configuration] --> Metadata[Installed package repository]
    Metadata --> Runtime[Loader / orchestrator / executor]
    Runtime --> Events[Dispatcher and context]
    Runtime --> Controllers[Controller factories]
    Runtime --> Router[Router manager]
    Router --> Request[Method / CSRF / middleware / action]
    Request --> View[Views and Blade / DOM]
    Request --> Response[Response senders / redirects]
    View --> Resources[Resources and compiled cache]
    Controllers --> Models[Models / query builder / provider]
    Models --> DB[PDO and database cache]
    Resources --> Storage[VFS / transient files / storage records]
```

## Subsystems

- [Bootstrap](Internals-Bootstrap)
- [Packages](Internals-Packages)
- [Runtime](Internals-Runtime)
- [Events and Context](Internals-Events-and-Context)
- [Objects](Internals-Objects)
- [HTTP](Internals-HTTP)
- [Rendering](Internals-Rendering)
- [Database](Internals-Database)
- [Models](Internals-Models)
- [Installation](Internals-Installation)
- [Storage](Internals-Storage)
- [CLI](Internals-CLI)
- [Identity](Internals-Identity)
- [Errors](Internals-Errors)
- [Responses](Internals-Responses)
- [Settings](Internals-Settings)

## Reading the reference

Start with a subsystem overview, then follow the type/interface/helper pages. Inherited members are described at the declaring parent's page; related-type links expose those relationships. Signatures preserve PHP types, visibility, modifiers and defaults. Property declarations without initializers may be uninitialized; promoted properties are initialized by constructor arguments. Callback and collaborator failures are additional to explicit throws.

Implementation traces are included under expandable details to keep pages usable while retaining exact guards, side effects and return branches. These excerpts are source, not standalone example programs. The source map includes framework classes, functions, entry/config/bootstrap scripts and error templates. Application packages, generated output, Composer dependencies and upstream BladeOne code are excluded, while [AWT's Blade modifications](Internals-Blade-Integration) are documented separately.

[Known discrepancies](Documentation-Discrepancies) distinguishes advertised features from implementation and records incomplete or unused contracts. [Verification](Documentation-Verification) records syntax, link, inventory and isolated behavior checks.
