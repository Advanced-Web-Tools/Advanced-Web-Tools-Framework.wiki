# render\Render

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Rendering) · [Developer guide](Developer-Guide-Views-and-Resources)

Source: [awt_src/classes/render/Render.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/Render.php) · Snapshot `8411f4287706`.

Rendering combines package views, Blade compilation, DOM processing and the renderer.ready event. The upstream BladeOne engine is excluded from the exhaustive framework reference; AWT integration is documented separately.

## Imports and dependencies

```php
use DOMDocument;
use DOMXPath;
use Error;
use event\EventDispatcher;
use Exception;
use render\events\RenderReadyEvent;
use render\TemplateEngine\BladeOne;
use Throwable;
```


## Render

### Declaration and architectural role

```php
class Render
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

The Render class provides tools to manipulate HTML documents, load templates, and manage dynamic content rendering.
It uses DOM manipulation and integrates an event dispatcher for handling specific events during the render process.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $routes | `public array $routes = [];` | Declared extension/state field; no own method directly consumes it in this source file. |
| $localAssetPath | `public string $localAssetPath;` | Declared extension/state field; no own method directly consumes it in this source file. |
| $bundle | `public array $bundle;` | Used by `addToBundle()`, `createBundleObjects()`. |
| $dom | `protected DOMDocument $dom;` | Used by `createDocument()`, `loadTemplate()`, `getDom()`, `replaceElementsByClassname()`, `insertAfterByClassname()`, `insertBeforeByClassname()`, `insertIntoByClassname()`. |
| $eventDispatcher | `public EventDispatcher $eventDispatcher;` | Declared extension/state field; no own method directly consumes it in this source file. |
| $packageName | `public string $packageName;` | Declared extension/state field; no own method directly consumes it in this source file. |

### Method index

| Method | Signature |
| --- | --- |
| [createDocument](#method-createdocument) | `public function createDocument(string $html = "<html lang=''></html>"): DOMDocument` |
| [loadTemplate](#method-loadtemplate) | `protected function loadTemplate(): void` |
| [getDom](#method-getdom) | `public function getDom(): DOMDocument` |
| [replaceElementsByClassname](#method-replaceelementsbyclassname) | `public function replaceElementsByClassname(string $classname, DOMDocument $newElement): void` |
| [insertAfterByClassname](#method-insertafterbyclassname) | `public function insertAfterByClassname(string $classname, DOMDocument $html): void` |
| [insertBeforeByClassname](#method-insertbeforebyclassname) | `public function insertBeforeByClassname(string $classname, DOMDocument $html): void` |
| [insertIntoByClassname](#method-insertintobyclassname) | `public function insertIntoByClassname(string $classname, DOMDocument $html): void` |
| [addToBundle](#method-addtobundle) | `public function addToBundle(string $key, string $value): void` |
| [createBundleObjects](#method-createbundleobjects) | `protected function createBundleObjects(): void` |

<a id="method-createdocument"></a>

### `createDocument`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/Render.php#L33)

```php
public function createDocument(string $html = "<html lang=''></html>"): DOMDocument
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$html` | `string $html = "<html lang=''></html>"` | The HTML content to load into the DOMDocument. Defaults to a basic HTML structure. |


Creates a new DOMDocument instance and loads HTML content into it.

@param string $html The HTML content to load into the DOMDocument. Defaults to a basic HTML structure.
@return DOMDocument The created and loaded DOMDocument instance.

State writes: `$this->dom`.

Return expressions (including local callbacks): `$this->dom`.

Failure handling catches `Exception`.

External effects include `die`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Creates a new DOMDocument instance and loads HTML content into it.
     *
     * @param string $html The HTML content to load into the DOMDocument. Defaults to a basic HTML structure.
     * @return DOMDocument The created and loaded DOMDocument instance.
     */
    public function createDocument(string $html = "<html lang=''></html>"): DOMDocument
    {
        try {
            $this->dom = new DOMDocument();
            $this->dom->formatOutput = true;
            $this->dom->loadHTML($html);
            return $this->dom;
        } catch (Exception $exception) {
            die("AWT Renderer: Failed to create document.");
        }
    }
```


</details>

<a id="method-loadtemplate"></a>

### `loadTemplate`

[Source line 51](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/Render.php#L51)

```php
protected function loadTemplate(): void
```


Loads a template from an HTML document if it extends another template.
Uses regex to find the "@extends" directive and merges the content with the base template.

@throws Exception If the template cannot be loaded or extended.

Delegates to `createDocument()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Loads a template from an HTML document if it extends another template.
     * Uses regex to find the "@extends" directive and merges the content with the base template.
     *
     * @throws Exception If the template cannot be loaded or extended.
     */
    protected function loadTemplate(): void
    {
        $htmlContent = $this->dom->saveHTML();
        $this->createDocument($htmlContent);
    }
```


</details>

<a id="method-getdom"></a>

### `getDom`

[Source line 58](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/Render.php#L58)

```php
public function getDom(): DOMDocument
```


Return expressions (including local callbacks): `$this->dom`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getDom(): DOMDocument
    {
        return $this->dom;
    }
```


</details>

<a id="method-replaceelementsbyclassname"></a>

### `replaceElementsByClassname`

[Source line 69](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/Render.php#L69)

```php
public function replaceElementsByClassname(string $classname, DOMDocument $newElement): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$classname` | `string $classname` | The class name to search for in the current DOM. |
| `$newElement` | `DOMDocument $newElement` | The new element to replace the matching elements. |


Replaces all elements in the DOM that match the given class name with a new DOM element.

@param string $classname The class name to search for in the current DOM.
@param DOMDocument $newElement The new element to replace the matching elements.

Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Replaces all elements in the DOM that match the given class name with a new DOM element.
     *
     * @param string $classname The class name to search for in the current DOM.
     * @param DOMDocument $newElement The new element to replace the matching elements.
     */
    public function replaceElementsByClassname(string $classname, DOMDocument $newElement): void
    {
        $xpath = new \DOMXPath($this->dom);
        $elements = $xpath->query("//*[contains(concat(' ', normalize-space(@class), ' '), ' $classname ')]");

        foreach ($elements as $element) {
            $importedNode = $this->dom->importNode($newElement->documentElement, true);
            $element->parentNode->replaceChild($importedNode, $element);
        }
    }
```


</details>

<a id="method-insertafterbyclassname"></a>

### `insertAfterByClassname`

[Source line 86](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/Render.php#L86)

```php
public function insertAfterByClassname(string $classname, DOMDocument $html): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$classname` | `string $classname` | The class name to search for in the current DOM. |
| `$html` | `DOMDocument $html` | The new element to insert after the matching elements. |


Inserts a new element in the DOM after the elements that match the given class name.

@param string $classname The class name to search for in the current DOM.
@param DOMDocument $html The new element to insert after the matching elements.

Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Inserts a new element in the DOM after the elements that match the given class name.
     *
     * @param string $classname The class name to search for in the current DOM.
     * @param DOMDocument $html The new element to insert after the matching elements.
     */
    public function insertAfterByClassname(string $classname, DOMDocument $html): void
    {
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
    }
```


</details>

<a id="method-insertbeforebyclassname"></a>

### `insertBeforeByClassname`

[Source line 108](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/Render.php#L108)

```php
public function insertBeforeByClassname(string $classname, DOMDocument $html): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$classname` | `string $classname` | The class name to search for in the current DOM. |
| `$html` | `DOMDocument $html` | The new element to insert before the matching elements. |


Inserts a new element in the DOM before the elements that match the given class name.

@param string $classname The class name to search for in the current DOM.
@param DOMDocument $html The new element to insert before the matching elements.

Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Inserts a new element in the DOM before the elements that match the given class name.
     *
     * @param string $classname The class name to search for in the current DOM.
     * @param DOMDocument $html The new element to insert before the matching elements.
     */
    public function insertBeforeByClassname(string $classname, DOMDocument $html): void
    {
        $xpath = new DOMXPath($this->dom);
        $elements = $xpath->query("//*[contains(concat(' ', normalize-space(@class), ' '), ' $classname ')]");

        foreach ($elements as $element) {
            $newNode = $this->dom->importNode($html->documentElement, true);
            $element->parentNode->insertBefore($newNode, $element);
        }
    }
```


</details>

<a id="method-insertintobyclassname"></a>

### `insertIntoByClassname`

[Source line 125](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/Render.php#L125)

```php
public function insertIntoByClassname(string $classname, DOMDocument $html): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$classname` | `string $classname` | The class name to search for in the current DOM. |
| `$html` | `DOMDocument $html` | The new element to append to the matching elements. |


Appends a new element into elements that match the given class name.

@param string $classname The class name to search for in the current DOM.
@param DOMDocument $html The new element to append to the matching elements.

Explicit exceptions: `\RuntimeException`, `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Appends a new element into elements that match the given class name.
     *
     * @param string $classname The class name to search for in the current DOM.
     * @param DOMDocument $html The new element to append to the matching elements.
     */
    public function insertIntoByClassname(string $classname, DOMDocument $html): void
    {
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
    }
```


</details>

<a id="method-addtobundle"></a>

### `addToBundle`

[Source line 160](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/Render.php#L160)

```php
public function addToBundle(string $key, string $value): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$key` | `string $key` | The key associated with the bundle item. |
| `$value` | `string $value` | The value of the bundle item. |


Adds a key-value pair to the bundle. The bundle stores various data to be used in rendering.

@param string $key The key associated with the bundle item.
@param string $value The value of the bundle item.

State writes: `$this->bundle[$key]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Adds a key-value pair to the bundle. The bundle stores various data to be used in rendering.
     *
     * @param string $key The key associated with the bundle item.
     * @param string $value The value of the bundle item.
     */
    public function addToBundle(string $key, string $value): void
    {
        $this->bundle[$key] = $value;
    }
```


</details>

<a id="method-createbundleobjects"></a>

### `createBundleObjects`

[Source line 168](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/render/Render.php#L168)

```php
protected function createBundleObjects(): void
```


Converts the bundle key-value pairs into object properties for later use in rendering.

Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Converts the bundle key-value pairs into object properties for later use in rendering.
     */
    protected function createBundleObjects(): void
    {
        foreach ($this->bundle as $key => $bundle) {
            $this->{$key} = $bundle;
        }
    }
```


</details>

## Related types

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [render\events\RenderReadyEvent](Internals-Render-Events-RenderReadyEvent)
