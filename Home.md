# Welcome to the AWT Framework Wiki

Advanced Web Tools (AWT) is a modular PHP framework for building web applications from packages. The framework supplies the common machinery: routing, views, database access, events and file storage - while your packages provide application behavior.

AWT Framework is the foundation on which an AWT CMS or standalone applications can be built. This checkout contains the framework and a local example application package; it does not contain a separate CMS distribution or an automatic CMS installation command. Installing the framework creates its core tables and configuration. Installing application packages gives the site its pages and features.

A **package** is a folder with a manifest and PHP entry point. A **runtime** runs that package's startup code and can connect smaller components. **Controllers** handle requests, **routes** connect URLs to actions, **views** produce HTML, and **models** represent database records. **Events** let packages communicate without calling each other's implementation. **Resources** locate files, while **storage** manages registered files and their ownership.

Read the [framework philosophy](Philosophy) for the ideas behind AWT, and the [architecture overview](Architecture) to see how its parts work together.

## Choose your starting point

| Section | Start here when you want to… |
| --- | --- |
| [Installation Guide](Installation-Guide) | Set up PHP, MySQL and a web server, install AWT, and verify a working environment. |
| [Developer Guide](Developer-Guide) | Build your first package, then add routes, templates, data and integrations. |
| [Framework Internals](Framework-Internals) | Understand startup order, extend collaborators, or look up an exact API contract and implementation. |

These pages describe the inspected implementation, AWT **27.0.0**. [Known discrepancies](Documentation-Discrepancies) explains where README claims, comments or incomplete code differ from current behavior. [Verification](Documentation-Verification) records what was checked and what still requires a real deployment.
