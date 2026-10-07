# runtime\enums\ERuntimeStatus

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/enums/ERuntimeStatus.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/enums/ERuntimeStatus.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## ERuntimeStatus

### Declaration and architectural role

```php
enum ERuntimeStatus
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| case NOT_STARTED | `case NOT_STARTED;` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case RUNNING | `case RUNNING;` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case IGNORED | `case IGNORED;` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case STOPPED | `case STOPPED;` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case PAUSED | `case PAUSED;` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case EXECUTED | `case EXECUTED;` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
