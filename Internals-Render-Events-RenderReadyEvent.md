# render\events\RenderReadyEvent

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Rendering) · [Developer guide](Developer-Guide-Views-and-Resources)

Source: [awt_src/classes/render/events/RenderReadyEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/events/RenderReadyEvent.php) · Snapshot `8411f4287706`.

Rendering combines package views, Blade compilation, DOM processing and the renderer.ready event. The upstream BladeOne engine is excluded from the exhaustive framework reference; AWT integration is documented separately.

## Imports and dependencies

```php
use event\interfaces\IEvent;
use render\Render;
```


## RenderReadyEvent

### Declaration and architectural role

```php
class RenderReadyEvent implements IEvent
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

RenderReadyEvent class

It is used to signal when the rendering process is complete,
providing access to the renderer instance that handled the render.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $renderer | `public Render $renderer;` | @var Render $renderer Stores an instance of the Render class that executed the rendering. |

### Method index

| Method | Signature |
| --- | --- |
| [getName](#method-getname) | `public function getName(): string` |
| [bundle](#method-bundle) | `public function bundle(): array` |

<a id="method-getname"></a>

### `getName`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/events/RenderReadyEvent.php#L23)

```php
public function getName(): string
```


Return expressions (including local callbacks): `"renderer.ready"`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getName(): string
    {
        return "renderer.ready";
    }
```


</details>

<a id="method-bundle"></a>

### `bundle`

[Source line 28](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/events/RenderReadyEvent.php#L28)

```php
public function bundle(): array
```


Return expressions (including local callbacks): `["renderer" => $this->renderer]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function bundle(): array
    {
        return ["renderer" => $this->renderer];
    }
```


</details>

## Related types

- [event\interfaces\IEvent](Internals-Event-Interfaces-IEvent)

- [render\Render](Internals-Render-Render)
