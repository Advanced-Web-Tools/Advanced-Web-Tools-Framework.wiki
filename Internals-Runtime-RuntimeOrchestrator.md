# runtime\RuntimeOrchestrator

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/RuntimeOrchestrator.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeOrchestrator.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use runtime\enums\ERuntimeStatus;
use runtime\interface\IRuntime;
use runtime\interface\IRuntimeExecutor;
use runtime\interface\IRuntimeOrchestrator;
```


## RuntimeOrchestrator

### Declaration and architectural role

```php
final class RuntimeOrchestrator implements IRuntimeOrchestrator
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Validates the installed dependency graph before running any package code.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $byName | `private array $byName = [];` | Used by `__construct()`, `run()`, `validate()`, `runPackage()`. |
| $stack | `private array $stack = [];` | Used by `runPackage()`. |
| $loaded | `private array $loaded = [];` | Used by `run()`, `runPackage()`. |
| Constructor-promoted | `public function __construct(private IRuntimeExecutor $runtimeExecutor` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private array $runtimes` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private array $installed = [])` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(private IRuntimeExecutor $runtimeExecutor, private array $runtimes, private array $installed = [])` |
| [getRuntimes](#method-getruntimes) | `public function getRuntimes(): array` |
| [run](#method-run) | `public function run(): array` |
| [validate](#method-validate) | `private function validate(): void` |
| [runPackage](#method-runpackage) | `private function runPackage(string $name): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeOrchestrator.php#L16)

```php
public function __construct(private IRuntimeExecutor $runtimeExecutor, private array $runtimes, private array $installed = [])
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$runtimeExecutor` | `private IRuntimeExecutor $runtimeExecutor` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$runtimes` | `private array $runtimes` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$installed` | `private array $installed = []` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->byName[$name]`, `$this->installed`.

Explicit exceptions: `\runtime\exceptions\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(private IRuntimeExecutor $runtimeExecutor, private array $runtimes, private array $installed = [])
    {
        foreach ($runtimes as $runtime) {
            $name = $runtime->getRuntimeName();
            if (isset($this->byName[$name])) throw new \runtime\exceptions\RuntimeException("Duplicate runtime package: {$name}");
            $this->byName[$name] = $runtime;
        }
        if ($installed === []) {
            $this->installed = array_map(fn($runtime) => $runtime->getPackage(), $runtimes);
        }
        $this->runtimeExecutor->setDependencyRunner($this->runPackage(...));
    }
```


</details>

<a id="method-getruntimes"></a>

### `getRuntimes`

[Source line 29](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeOrchestrator.php#L29)

```php
public function getRuntimes(): array
```


Return expressions (including local callbacks): `$this->runtimes`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getRuntimes(): array { return $this->runtimes; }
```


</details>

<a id="method-run"></a>

### `run`

[Source line 30](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeOrchestrator.php#L30)

```php
public function run(): array
```


Return expressions (including local callbacks): `$this->loaded`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function run(): array
    {
        $this->validate();
        foreach (array_keys($this->byName) as $name) $this->runPackage($name);
        return $this->loaded;
    }
```


</details>

<a id="method-validate"></a>

### `validate`

[Source line 37](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeOrchestrator.php#L37)

```php
private function validate(): void
```


Explicit exceptions: `\runtime\exceptions\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function validate(): void
    {
        $installed = [];
        foreach ($this->installed as $package) $installed[$package->getName()] = $package;
        foreach ($this->byName as $name => $runtime) {
            $package = $runtime->getPackage();
            if (!is_file($runtime->getRootPath() . 'main.php')) {
                throw new \runtime\exceptions\RuntimeException("Package {$name} has no main.php entry point.");
            }
            if (defined('AWT_VERSION') && (version_compare(AWT_VERSION, $package->minimum_awt_version, '<')
                || ($package->maximum_awt_version !== null && version_compare(AWT_VERSION, $package->maximum_awt_version, '>')))) {
                throw new \runtime\exceptions\RuntimeException("Package {$name} is incompatible with AWT " . AWT_VERSION);
            }
            foreach ($package->getDependencies() as $dependency) {
                $target = $installed[$dependency['name']] ?? null;
                if ($target === null) throw new \runtime\exceptions\RuntimeException("Package {$name} requires missing package {$dependency['name']}.");
                if (!$target->getStatus()) throw new \runtime\exceptions\RuntimeException("Package {$name} requires disabled package {$dependency['name']}.");
                if (!\package\dependency\Dependency::matchesVersion($target->getVersion(), $dependency['version'])) {
                    throw new \runtime\exceptions\RuntimeException("Package {$name} requires {$dependency['name']} {$dependency['version']}; installed {$target->version}.");
                }
                if ($target->type !== 0 && !isset($this->byName[$target->name])) {
                    throw new \runtime\exceptions\RuntimeException("Dependency {$target->name} has no executable runtime.");
                }
            }
        }
        $visited = [];
        $visiting = [];
        $visit = function (string $name) use (&$visit, &$visited, &$visiting): void {
            if (isset($visiting[$name])) throw new \runtime\exceptions\RuntimeException('Circular manifest dependency: ' . implode(' -> ', array_keys($visiting)) . ' -> ' . $name);
            if (isset($visited[$name])) return;
            $visiting[$name] = true;
            foreach ($this->byName[$name]->getPackage()->getDependencies() as $dep) {
                if (isset($this->byName[$dep['name']])) $visit($dep['name']);
            }
            unset($visiting[$name]);
            $visited[$name] = true;
        };
        foreach (array_keys($this->byName) as $name) $visit($name);
    }
```


</details>

<a id="method-runpackage"></a>

### `runPackage`

[Source line 77](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeOrchestrator.php#L77)

```php
private function runPackage(string $name): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


State writes: `$this->stack[$name]`, `$this->loaded[$name]`.

Explicit exceptions: `\runtime\exceptions\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `\Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function runPackage(string $name): void
    {
        if (isset($this->loaded[$name])) return;
        $runtime = $this->byName[$name] ?? throw new \runtime\exceptions\RuntimeException("Cannot wait for missing, disabled, or non-runtime package {$name}.");
        if (isset($this->stack[$name])) throw new \runtime\exceptions\RuntimeException('Circular runtime wait: ' . implode(' -> ', array_keys($this->stack)) . ' -> ' . $name);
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
    }
```


</details>

## Related types

- [package\dependency\Dependency](Internals-Package-Dependency-Dependency)

- [runtime\enums\ERuntimeStatus](Internals-Runtime-Enums-ERuntimeStatus)

- [runtime\exceptions\RuntimeException](Internals-Runtime-Exceptions-RuntimeException)

- [runtime\interface\IRuntime](Internals-Runtime-Interface-IRuntime)

- [runtime\interface\IRuntimeExecutor](Internals-Runtime-Interface-IRuntimeExecutor)

- [runtime\interface\IRuntimeOrchestrator](Internals-Runtime-Interface-IRuntimeOrchestrator)
