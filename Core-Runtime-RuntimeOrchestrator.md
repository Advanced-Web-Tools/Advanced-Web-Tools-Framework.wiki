# `runtime\RuntimeOrchestrator`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Validates availability, versions, and cycles, then schedules packages so dependencies complete before dependents.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/RuntimeOrchestrator.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/RuntimeOrchestrator.php) (declaration near line 10).

```php
final class RuntimeOrchestrator implements IRuntimeOrchestrator
```

Related contracts and collaborators (including the parent reference where available):

- [`runtime\enums\ERuntimeStatus`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Enums-ERuntimeStatus)
- [`runtime\interface\IRuntime`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntime)
- [`runtime\interface\IRuntimeExecutor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeExecutor)
- [`runtime\interface\IRuntimeOrchestrator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Runtime-Interface-IRuntimeOrchestrator)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$byName`

```php
private array $byName = [];
```

Declared default: `[]`.

Used by `__construct()`, `run()`, `validate()`, `runPackage()`. These operations describe how the state is initialized, read, or changed.

### `$stack`

```php
private array $stack = [];
```

Declared default: `[]`.

Used by `runPackage()`. These operations describe how the state is initialized, read, or changed.

### `$loaded`

```php
private array $loaded = [];
```

Declared default: `[]`.

Used by `run()`, `runPackage()`. These operations describe how the state is initialized, read, or changed.

### `$runtimeExecutor`

```php
private IRuntimeExecutor $runtimeExecutor;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `__construct()`, `runPackage()`. These operations describe how the state is initialized, read, or changed.

### `$runtimes`

```php
private array $runtimes;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `getRuntimes()`. These operations describe how the state is initialized, read, or changed.

### `$installed`

```php
private array $installed = [];
```

Declared default: `[]`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `__construct()`, `validate()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(private IRuntimeExecutor $runtimeExecutor, private array $runtimes, private array $installed = [])
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private IRuntimeExecutor $runtimeExecutor` | See signature for accepted type and optional default. |
| `private array $runtimes` | See signature for accepted type and optional default. |
| `private array $installed = []` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($runtimes as $runtime) {
            $name = $runtime->getRuntimeName();
            if (isset($this->byName[$name])) throw new \RuntimeException("Duplicate runtime package: {$name}");
            $this->byName[$name] = $runtime;
        }
        if ($installed === []) {
            $this->installed = array_map(fn($runtime) => $runtime->getPackage(), $runtimes);
        }
        $this->runtimeExecutor->setDependencyRunner($this->runPackage(...));
```

</details>

### `getRuntimes()`

Returns `$this->runtimes`.

```php
public function getRuntimes(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->runtimes;
```

</details>

### `run()`

Runs the run operation. Uses `validate()`, `runPackage()`.

```php
public function run(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->validate();
        foreach (array_keys($this->byName) as $name) $this->runPackage($name);
        return $this->loaded;
```

</details>

### `validate()`

Runs the validate operation.

```php
private function validate(): void
```

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$installed = [];
        foreach ($this->installed as $package) $installed[$package->getName()] = $package;
        foreach ($this->byName as $name => $runtime) {
            $package = $runtime->getPackage();
            if (!is_file($runtime->getRootPath() . 'main.php')) {
                throw new \RuntimeException("Package {$name} has no main.php entry point.");
            }
            if (defined('AWT_VERSION') && (version_compare(AWT_VERSION, $package->minimum_awt_version, '<')
                || ($package->maximum_awt_version !== null && version_compare(AWT_VERSION, $package->maximum_awt_version, '>')))) {
                throw new \RuntimeException("Package {$name} is incompatible with AWT " . AWT_VERSION);
            }
            foreach ($package->getDependencies() as $dependency) {
                $target = $installed[$dependency['name']] ?? null;
                if ($target === null) throw new \RuntimeException("Package {$name} requires missing package {$dependency['name']}.");
                if (!$target->getStatus()) throw new \RuntimeException("Package {$name} requires disabled package {$dependency['name']}.");
                if (!\package\dependency\Dependency::matchesVersion($target->getVersion(), $dependency['version'])) {
                    throw new \RuntimeException("Package {$name} requires {$dependency['name']} {$dependency['version']}; installed {$target->version}.");
                }
                if ($target->type !== 0 && !isset($this->byName[$target->name])) {
                    throw new \RuntimeException("Dependency {$target->name} has no executable runtime.");
                }
            }
        }
        $visited = [];
        $visiting = [];
        $visit = function (string $name) use (&$visit, &$visited, &$visiting): void {
            if (isset($visiting[$name])) throw new \RuntimeException('Circular manifest dependency: ' . implode(' -> ', array_keys($visiting)) . ' -> ' . $name);
            if (isset($visited[$name])) return;
            $visiting[$name] = true;
            foreach ($this->byName[$name]->getPackage()->getDependencies() as $dep) {
                if (isset($this->byName[$dep['name']])) $visit($dep['name']);
            }
            unset($visiting[$name]);
            $visited[$name] = true;
        };
        foreach (array_keys($this->byName) as $name) $visit($name);
```

</details>

### `runPackage()`

Runs the runPackage operation. Updates `$this->stack[$name]`, `$this->loaded[$name]`. Uses `runPackage()`.

```php
private function runPackage(string $name): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (isset($this->loaded[$name])) return;
        $runtime = $this->byName[$name] ?? throw new \RuntimeException("Cannot wait for missing, disabled, or non-runtime package {$name}.");
        if (isset($this->stack[$name])) throw new \RuntimeException('Circular runtime wait: ' . implode(' -> ', array_keys($this->stack)) . ' -> ' . $name);
        $this->stack[$name] = true;
        $runtime->setRuntimeStatus(ERuntimeStatus::RUNNING);
        try {
            foreach ($runtime->getPackage()->getDependencies() as $dep) {
                if (isset($this->byName[$dep['name']])) $this->runPackage($dep['name']);
            }
            $this->runtimeExecutor->run($runtime);
            $runtime->setRuntimeStatus(ERuntimeStatus::EXECUTED);
            $this->loaded[$name] = $runtime;
        } catch (\Throwable $e) {
            $runtime->setRuntimeStatus(ERuntimeStatus::STOPPED);
            throw $e;
        } finally {
            unset($this->stack[$name]);
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime;

use runtime\enums\ERuntimeStatus;
use runtime\interface\IRuntime;
use runtime\interface\IRuntimeExecutor;
use runtime\interface\IRuntimeOrchestrator;

// The caller supplies an initialized RuntimeOrchestrator implementation/instance.
function inspectRuntimeOrchestrator(\runtime\RuntimeOrchestrator $component): mixed
{
    return $component->getRuntimes();
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
