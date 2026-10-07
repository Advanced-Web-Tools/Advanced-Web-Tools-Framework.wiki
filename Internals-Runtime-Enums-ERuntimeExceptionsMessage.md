# runtime\enums\ERuntimeExceptionsMessage

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/enums/ERuntimeExceptionsMessage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/enums/ERuntimeExceptionsMessage.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## ERuntimeExceptionsMessage

### Declaration and architectural role

```php
enum ERuntimeExceptionsMessage: string
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| case EXECUTION | `case EXECUTION = "There was an error while executing the package.";` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case NO_RUNTIME | `case NO_RUNTIME = "No runtime found for package.";` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case INVALID_FLAG | `case INVALID_FLAG = "Invalid flag encountered.";` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case CIRCULAR_DEPENDENCY | `case CIRCULAR_DEPENDENCY = "Circular dependency detected.";` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case MISSING_RUNTIME_API | `case MISSING_RUNTIME_API = "RuntimeAPI not found for linked file.";` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case UNKNOWN_RUNTIME_EXCEPTION | `case UNKNOWN_RUNTIME_EXCEPTION = "Unknown runtime exception.";` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
