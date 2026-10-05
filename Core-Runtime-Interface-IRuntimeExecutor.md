# `runtime\interface\IRuntimeExecutor`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the IRuntimeExecutor contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/interface/IRuntimeExecutor.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/interface/IRuntimeExecutor.php) (declaration near line 3).

```php
interface IRuntimeExecutor
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `setRuntime()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setRuntime(IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

### `initRuntime()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function initRuntime(): void
```

Return contract: `void`.

### `setupEnvironment()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setupEnvironment(): void
```

Return contract: `void`.

### `setup()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setup(): void
```

Return contract: `void`.

### `execute()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function execute(): void
```

Return contract: `void`.

### `run()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function run(IRuntime $runtime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IRuntime $runtime` | See signature for accepted type and optional default. |

Return contract: `void`.

### `setDependencyRunner()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function setDependencyRunner(callable $runner): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $runner` | See signature for accepted type and optional default. |

Return contract: `void`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\interface;

// Integration helper: caller supplies the initialized component and inputs.
function useIRuntimeExecutor(\runtime\interface\IRuntimeExecutor $component, IRuntime $runtime): void
{
    $component->setRuntime($runtime);
}
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
