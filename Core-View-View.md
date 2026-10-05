# `view\View`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Views guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Loads a selected .awt.php view, compiles it through BladeOne, updates its DOM, and dispatches render.ready.

## How it works

A controller prepares its view with view(data), which initializes bundle/DOM state. render() uses BladeOne in automatic mode and dispatches render.ready after compiling HTML.

## Declaration and source

Source: [awt_src/classes/view/View.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/view/View.php) (declaration near line 12).

```php
class View extends Render
```

Related contracts and collaborators (including the parent reference where available):

- [`render\Render`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-Render)
- [`render\TemplateEngine\BladeOne`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-TemplateEngine-BladeOne)
- [`render\events\RenderReadyEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Render-Events-RenderReadyEvent)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$viewDirectory`

```php
protected string $viewDirectory;
```

Source annotation: `string The directory where view files are stored.`.

### `$viewName`

```php
public string $viewName;
```

Source annotation: `string The name of the view to be rendered.`.

### `$page`

```php
private DOMDocument $page;
```

Source annotation: `DOMDocument The DOM representation of the rendered view page.`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `view()`

Renders the view with the provided data.
 This method prepares the view by bundling the data, creating the document, and loading the view content from the specified view file. Updates `$this->bundle`. Uses `createBundleObjects()`, `createDocument()`, `getViewContent()`. Returns this instance for chaining on the successful path.

```php
public function view(array $data = []): View
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data = []` | The data to be passed to the view. |

Return contract: `View`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->bundle = $data;

        $this->createBundleObjects();

        $this->createDocument($this->getViewContent());

        return $this;
```

</details>

### `getViewContent()`

Loads the content of the view file and returns it as a string.
 This method uses output buffering to capture the contents of the included view file and return it as a string.

```php
protected function getViewContent(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
ob_start();
        include $this->viewDirectory . $this->viewName . '.awt.php';
        return ob_get_clean();
```

</details>

### `render()`

Renders the HTML document, processes templates, and dispatches a render-ready event. It applies template parsing for loops, conditions, assets, and variables before returning the final HTML string. Uses `loadTemplate()`, `createBundleObjects()`.

```php
public function render(): string
```

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->loadTemplate();
        $this->createBundleObjects();
        try {
            $parser = new BladeOne($this->viewDirectory, COMPILED, BladeOne::MODE_AUTO);
            $parser->setFileExtension(".awt.php");

            $parser->addAssetDict(0, $this->localAssetPath);
            $parser->setPackageName($this->packageName);


            $parser->with($this->bundle);
            $compiled = $parser->run($this->viewName);

            $this->dom->loadHTML($compiled);

            $ready = new RenderReadyEvent();
            $ready->renderer = $this;
            $this->eventDispatcher->dispatch($ready);

            return $this->dom->saveHTML();

        } catch (Throwable $e) {
            if(DEBUG)
                $e->getTraceAsString();

            echo "An error has occurred while rendering: " . $e->getMessage();
        }
        return "";
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace view;

use DOMDocument;
use Exception;
use render\events\RenderReadyEvent;
use render\Render;
use render\TemplateEngine\BladeOne;
use Throwable;

// Integration helper: caller supplies the initialized component and inputs.
function useView(\view\View $component, array $data = []): void
{
    $component->view($data);
}
```

For a complete feature workflow, see [Views guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
