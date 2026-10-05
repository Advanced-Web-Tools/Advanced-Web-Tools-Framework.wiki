# `cli\commands\RoutesCommand`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Implements the CLICommand contract for the routes command: command name/help, execution, and buffered result.

## How it works

The CLI uses the same package bootstrap as web requests but skips request routing. Packages can register commands before dispatch. The handler calls execute(command,args), then prints result(). The interactive loop continues until EOF.

## Declaration and source

Source: [awt_src/classes/cli/commands/RoutesCommand.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/cli/commands/RoutesCommand.php) (declaration near line 8).

```php
class RoutesCommand implements CLICommand
```

Related contracts and collaborators (including the parent reference where available):

- [`cli\interfaces\CLICommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Interfaces-CLICommand)
- [`object\ObjectFactory`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectFactory)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$lastResult`

```php
private string $lastResult = '';
```

Declared default: `''`.

Used by `execute()`, `result()`. These operations describe how the state is initialized, read, or changed.

### `$routes`

```php
private array $routes = [];
```

Declared default: `[]`.

Used by `addRoutes()`, `execute()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `addRoutes()`

Runs the addRoutes operation. Updates `$this->routes[]`.

```php
public function addRoutes(array $routes): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $routes` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->routes[] = $routes;
```

</details>

### `getCommand()`

Returns `'routes'`.

```php
public function getCommand(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return 'routes';
```

</details>

### `getHelp()`

Returns `"Displays all registered routes"`.

```php
public function getHelp(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "Displays all registered routes";
```

</details>

### `getArguments()`

Returns `["No arguments"]`.

```php
public function getArguments(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ["No arguments"];
```

</details>

### `execute()`

Runs the execute operation. Updates `$this->lastResult`, `$this->lastResult`, `$this->lastResult`.

```php
public function execute(string $command, array $args = []): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $command` | See signature for accepted type and optional default. |
| `array $args = []` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$colors = [
            'name' => "\033[1;34m",        // Blue
            'path' => "\033[1;32m",        // Green
            'action' => "\033[1;33m",      // Yellow
            'controller' => "\033[1;35m",  // Magenta
            'lazy' => "\033[1;36m",
            'reset' => "\033[0m"
        ];


        $colWidths = [
            'name' => 20,
            'path' => 100,
            'action' => 20,
            'controller' => 25,
            'lazy' => 25
        ];


        $this->lastResult = sprintf(
            "%-{$colWidths['name']}s %-{$colWidths['path']}s %-{$colWidths['action']}s %-{$colWidths['controller']}s %-{$colWidths['lazy']}s\n",
            'Name', 'Path', 'Action', 'Controller', 'Lazy controller'
        );
        $this->lastResult .= str_repeat('-', array_sum($colWidths)) . PHP_EOL;


        foreach ($this->routes as $router => $route) {
            foreach ($route as $finalRoute) {

                $lazyLoaded = false;
                if($finalRoute->controller instanceof ObjectFactory)
                    $lazyLoaded = true;

                $this->lastResult .= sprintf(
                    "%s%-{$colWidths['name']}s%s %s%-{$colWidths['path']}s%s %s%-{$colWidths['action']}s%s %s%-{$colWidths['controller']}s%s %s%-{$colWidths['lazy']}s%s\n",
                    $colors['name'], $finalRoute->name, $colors['reset'],
                    $colors['path'], $finalRoute->path, $colors['reset'],
                    $colors['action'], $finalRoute->action, $colors['reset'],
                    $colors['controller'], $finalRoute->controller->controllerName ?? "Unknown Controller", $colors['reset'],
                    $colors['lazy'], $lazyLoaded ? 'Yes' : 'No', $colors['reset']
                );
            }
        }
```

</details>

### `result()`

Returns `$this->lastResult`.

```php
public function result(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->lastResult;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace cli\commands;

use cli\interfaces\CLICommand;
use object\ObjectFactory;

// The caller supplies an initialized RoutesCommand implementation/instance.
function inspectRoutesCommand(\cli\commands\RoutesCommand $component): mixed
{
    return $component->getCommand();
}
```

For a complete feature workflow, see [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
