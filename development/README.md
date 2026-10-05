# Development guides

These guides cover building applications, understanding framework internals, and contributing changes. Examples use native runtime APIs; legacy compatibility is explained where signatures differ.

1. [Getting started](getting-started.md)
2. [Application structure](application-structure.md)
3. [Routing and controllers](routing-and-controllers.md)
4. [Modules and runtime](modules.md)
5. [Views and responses](views-and-responses.md)
6. [Database and models](database-and-models.md)
7. [Storage and resources](storage-and-resources.md)
8. [Events and context](events-and-context.md)
9. [Configuration and CLI](configuration-and-cli.md)
10. [Sessions and administration](sessions-and-admin.md)
11. [Extending the framework](extending-the-framework.md)
12. [Contributing](contributing.md)
13. [Documentation maintenance](documentation.md)

Use the [Core index](../core/README.md) to inspect exact signatures or an internal collaborator. Complete workflow examples belong here; private helper documentation belongs in Core.

## Example: choose a guide by task

To add an endpoint, follow routing/controllers. If it needs HTML, add views/responses. If it writes records, add database/models. If another package supplies its services, declare a dependency and consult modules/runtime. Each guide ends with an example you can adapt to that feature.
