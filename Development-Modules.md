# Modules and package runtime

An installed package combines metadata, source files, and one executable startup entry point when its type requires execution. The runtime is the execution state; the package API is the object that performs application work.

## Manifest and installed state

The current installation format is flat JSON. Required fields include name, version, minimum_awt_version, integer type, and a dependencies list. Types are 0 for library/metadata packages, 1 for plugins, and 2 for themes. Dependency entries require name; version defaults to `*` and url to an empty string.

Supported version requirements are `*`, an exact version, or whitespace-separated comparisons (`>=`, `>`, `<=`, `<`, `=`, `==`, `!=`) combined with AND. Caret/tilde ranges and OR expressions are rejected. Dependency URLs describe sources; startup does not download dependencies.

Installation validates compatibility and installed dependency versions, moves/registers the package, registers data, and runs supported hooks. Native postInstall receives the package ID and returns void; legacy postInstall receives ID/name and returns bool. Failure does not imply a complete filesystem/database rollback across the entire installation. New registrations default to disabled.

Runtime reads dependencies from the installed database record. Editing manifest.json alone does not update that metadata. Startup validates missing/disabled dependencies, versions, and cycles before package lifecycles run. Required executable packages complete before a dependent begins; type-0 packages are validated without executing main.php.

## Lifecycle and collaboration

`environmentSetup()` declares capability flags and early waits. `setup()` prepares local dependencies and can declare additional waits. `main()` publishes application behavior. The executor resolves waits at each boundary without repeating setup. Optional RuntimeLinkerAPI components register links in main; children run in link registration order with their own flags/waits.

Shared services are stored by package/name with `setShared()` and read with `getShared(package, name, expectedType)`. Passable instances are API objects published after main when CreatePassable is set. Native `getPassable(className)` accesses the current package; the legacy call accepts package name and class name. The registry key is the actual class name, including its namespace.

Use manifest dependencies for availability/version requirements and `waitForPackage()` for additional startup order. A wait does not install anything or enforce a version. Cycles and unavailable wait targets are failures, not indefinite retries.

Existing packages using packages/runtime APIs remain supported by LegacyRuntimeAdapter. Native code uses runtime/api and runtime/enums; native CreatePassable replaces the old CreatePassableObject spelling. See the [existing migration guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/docs/runtime-refactor.md) for compatibility details.

Core references: [orchestrator](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-RuntimeOrchestrator), [executor](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-RuntimeExecutor), [Dependency](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Dependency-Dependency), [installer](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-PackageInstaller).

## Example: manifest and optional links

Hello’s manifest, suitable for the endpoint in the routing guide:

```json
{
  "name": "Hello",
  "version": "1.0.0",
  "minimum_awt_version": "27.0.0",
  "maximum_awt_version": null,
  "author": "Developer",
  "type": 1,
  "system_package": false,
  "dependencies": []
}
```

For a larger package, an alternative main.php can link explicitly chosen components:

```php
<?php
final class HelloMain extends \runtime\api\RuntimeLinkerAPI
{
    public function main(): void
    {
        $this->createLink('services', '/features/services.php');
        $this->createLink('http', '/greeting/http.php');
    }
}
```

Each linked file declares its own RuntimeAPI subclass. The first can publish a shared service; the second can extend RuntimeRouterAPI and register routes after that service exists.
