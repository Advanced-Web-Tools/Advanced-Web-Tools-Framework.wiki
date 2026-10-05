# `runtime\enums\ERuntimeStatus`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the named choices used by package execution. Case declarations below show the backing values, if any.

## How it works

Package metadata is distinct from execution state. RuntimeLoader/Creator create state; RuntimeOrchestrator validates and orders execution; RuntimeExecutor injects context/registries and runs environmentSetup → setup → main. Linked components have independent flags and waits.

## Declaration and source

Source: [awt_src/classes/runtime/enums/ERuntimeStatus.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/runtime/enums/ERuntimeStatus.php) (declaration near line 18).

```php
enum ERuntimeStatus
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `NOT_STARTED`

```php
case NOT_STARTED;
```

### `RUNNING`

```php
case RUNNING;
```

### `IGNORED`

```php
case IGNORED;
```

### `STOPPED`

```php
case STOPPED;
```

### `PAUSED`

```php
case PAUSED;
```

### `EXECUTED`

```php
case EXECUTED;
```

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

No methods are declared directly.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace runtime\enums;

$choice = \runtime\enums\ERuntimeStatus::NOT_STARTED;
$name = $choice->name;
```

For a complete feature workflow, see [Package execution guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
