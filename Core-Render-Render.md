# `render\Render`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Rendering guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Maintains the render bundle and DOM and exposes operations for inserting or replacing HTML elements.

## How it works

Render holds bundle/DOM state. View performs the Blade compile/run step. BladeOne supports the integrated .awt.php extension and package-specific @asset, @data, and @resource directives. Compiler helper methods belong to the internal extension surface.

Despite older PHPDoc about merging @extends, loadTemplate() currently reloads the DOM. Blade inheritance is handled by BladeOne during View::render().

## Declaration and source

Source: [awt_src/classes/render/Render.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/render/Render.php) (declaration near line 18).

```php
class Render
```

Related contracts and collaborators (including the parent reference where available):

- [`event\EventDispatcher`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-EventDispatcher)
- [`render\TemplateEngine\BladeOne`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-TemplateEngine-BladeOne)
- [`render\events\RenderReadyEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-Events-RenderReadyEvent)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$routes`

```php
public array $routes = [];
```

Declared default: `[]`.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$localAssetPath`

```php
public string $localAssetPath;
```

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$bundle`

```php
public array $bundle;
```

Used by `addToBundle()`, `createBundleObjects()`. These operations describe how the state is initialized, read, or changed.

### `$dom`

```php
protected DOMDocument $dom;
```

Used by `createDocument()`, `loadTemplate()`, `getDom()`, `replaceElementsByClassname()`, `insertAfterByClassname()`, `insertBeforeByClassname()`, `insertIntoByClassname()`. These operations describe how the state is initialized, read, or changed.

### `$eventDispatcher`

```php
public EventDispatcher $eventDispatcher;
```

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$packageName`

```php
public string $packageName;
```

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `createDocument()`

Creates a new DOMDocument instance and loads HTML content into it. Updates `$this->dom`.

```php
public function createDocument(string $html = "<html lang=''></html>"): DOMDocument
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $html = "<html lang=''></html>"` | The HTML content to load into the DOMDocument. Defaults to a basic HTML structure. |

Return contract: `DOMDocument`.

Direct effects visible in this implementation: process termination.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
try {
            $this->dom = new DOMDocument();
            $this->dom->formatOutput = true;
            $this->dom->loadHTML($html);
            return $this->dom;
        } catch (Exception $exception) {
            die("AWT Renderer: Failed to create document.");
        }
```

</details>

### `loadTemplate()`

Loads a template from an HTML document if it extends another template. Uses regex to find the "@extends" directive and merges the content with the base template. Uses `createDocument()`.

```php
protected function loadTemplate(): void
```

Return contract: `void`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$htmlContent = $this->dom->saveHTML();
        $this->createDocument($htmlContent);
```

</details>

### `getDom()`

Returns `$this->dom`.

```php
public function getDom(): DOMDocument
```

Return contract: `DOMDocument`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->dom;
```

</details>

### `replaceElementsByClassname()`

Replaces all elements in the DOM that match the given class name with a new DOM element.

```php
public function replaceElementsByClassname(string $classname, DOMDocument $newElement): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $classname` | The class name to search for in the current DOM. |
| `DOMDocument $newElement` | The new element to replace the matching elements. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$xpath = new \DOMXPath($this->dom);
        $elements = $xpath->query("//*[contains(concat(' ', normalize-space(@class), ' '), ' $classname ')]");

        foreach ($elements as $element) {
            $importedNode = $this->dom->importNode($newElement->documentElement, true);
            $element->parentNode->replaceChild($importedNode, $element);
        }
```

</details>

### `insertAfterByClassname()`

Inserts a new element in the DOM after the elements that match the given class name.

```php
public function insertAfterByClassname(string $classname, DOMDocument $html): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $classname` | The class name to search for in the current DOM. |
| `DOMDocument $html` | The new element to insert after the matching elements. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$xpath = new \DOMXPath($this->dom);
        $elements = $xpath->query("//*[contains(concat(' ', normalize-space(@class), ' '), ' $classname ')]");

        foreach ($elements as $element) {
            $newNode = $this->dom->importNode($html->documentElement, true);

            if ($element->nextSibling) {
                $element->parentNode->insertBefore($newNode, $element->nextSibling);
            } else {
                $element->parentNode->appendChild($newNode);
            }
        }
```

</details>

### `insertBeforeByClassname()`

Inserts a new element in the DOM before the elements that match the given class name.

```php
public function insertBeforeByClassname(string $classname, DOMDocument $html): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $classname` | The class name to search for in the current DOM. |
| `DOMDocument $html` | The new element to insert before the matching elements. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$xpath = new DOMXPath($this->dom);
        $elements = $xpath->query("//*[contains(concat(' ', normalize-space(@class), ' '), ' $classname ')]");

        foreach ($elements as $element) {
            $newNode = $this->dom->importNode($html->documentElement, true);
            $element->parentNode->insertBefore($newNode, $element);
        }
```

</details>

### `insertIntoByClassname()`

Appends a new element into elements that match the given class name.

```php
public function insertIntoByClassname(string $classname, DOMDocument $html): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $classname` | The class name to search for in the current DOM. |
| `DOMDocument $html` | The new element to append to the matching elements. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`, `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!isset($this->dom)) {
            throw new \RuntimeException('DOMDocument instance is not initialized.');
        }

        $classname = ltrim($classname, '.'); // Remove leading `.` if present

        if (!preg_match('/^[a-zA-Z0-9-_]+$/', $classname)) {
            throw new \InvalidArgumentException("Invalid class name: '$classname'.");
        }

        if ($html->documentElement === null) {
            throw new \InvalidArgumentException('The provided DOMDocument has no valid documentElement.');
        }

        $xpath = new DOMXPath($this->dom);

        // Match the exact class name
        $elements = $xpath->query("//*[contains(concat(' ', normalize-space(@class), ' '), ' {$classname} ')]");

        foreach ($elements as $element) {
            if ($element instanceof \DOMElement) {
                $newNode = $this->dom->importNode($html->documentElement, true);
                $element->appendChild($newNode);
            }
        }
```

</details>

### `addToBundle()`

Adds a key-value pair to the bundle. The bundle stores various data to be used in rendering. Updates `$this->bundle[$key]`.

```php
public function addToBundle(string $key, string $value): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $key` | The key associated with the bundle item. |
| `string $value` | The value of the bundle item. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->bundle[$key] = $value;
```

</details>

### `createBundleObjects()`

Converts the bundle key-value pairs into object properties for later use in rendering.

```php
protected function createBundleObjects(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($this->bundle as $key => $bundle) {
            $this->{$key} = $bundle;
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace render;

use DOMDocument;
use DOMXPath;
use Error;
use event\EventDispatcher;
use Exception;
use render\events\RenderReadyEvent;
use render\TemplateEngine\BladeOne;
use Throwable;

// The caller supplies an initialized Render implementation/instance.
function inspectRender(\render\Render $component): mixed
{
    return $component->getDom();
}
```

For a complete feature workflow, see [Rendering guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
