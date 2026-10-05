# `render\events\RenderReadyEvent`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Rendering guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Carries or responds to an event in rendering. getName() supplies the dispatch key; payload fields or listener methods are listed below.

## How it works

Render holds bundle/DOM state. View performs the Blade compile/run step. BladeOne supports the integrated .awt.php extension and package-specific @asset, @data, and @resource directives. Compiler helper methods belong to the internal extension surface.

## Declaration and source

Source: [awt_src/classes/render/events/RenderReadyEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/render/events/RenderReadyEvent.php) (declaration near line 14).

```php
class RenderReadyEvent implements IEvent
```

Related contracts and collaborators (including the parent reference where available):

- [`event\interfaces\IEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEvent)
- [`render\Render`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-Render)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$renderer`

```php
public Render $renderer;
```

Source annotation: `Render $renderer`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getName()`

Returns `"renderer.ready"`.

```php
public function getName(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "renderer.ready";
```

</details>

### `bundle()`

Returns `["renderer" => $this->renderer]`.

```php
public function bundle(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ["renderer" => $this->renderer];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace render\events;

use event\interfaces\IEvent;
use render\Render;

// The caller supplies an initialized RenderReadyEvent implementation/instance.
function inspectRenderReadyEvent(\render\events\RenderReadyEvent $component): mixed
{
    return $component->getName();
}
```

For a complete feature workflow, see [Rendering guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
