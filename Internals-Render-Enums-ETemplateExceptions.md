# render\enums\ETemplateExceptions

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Rendering) · [Developer guide](Developer-Guide-Views-and-Resources)

Source: [awt_src/classes/render/enums/ETemplateExceptions.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/enums/ETemplateExceptions.php) · Snapshot `8411f4287706`.

Rendering combines package views, Blade compilation, DOM processing and the renderer.ready event. The upstream BladeOne engine is excluded from the exhaustive framework reference; AWT integration is documented separately.

## ETemplateExceptions

### Declaration and architectural role

```php
enum ETemplateExceptions
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| case ExtendsInvalidPath | `case ExtendsInvalidPath;` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case TemplateUnknownMethod | `case TemplateUnknownMethod;` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
