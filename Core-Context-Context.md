# `context\Context`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Context guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Events-And-Context)

## Purpose

Carries the active package’s path, name, and identifier between runtime components and controllers.

## How it works

Context holds the active package identity/path. Runtime execution updates context responders; controller routing adds the controller context responder. Use explicit package aliases when resource resolution must be independent of the current context.

## Declaration and source

Source: [awt_src/classes/context/Context.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/context/Context.php) (declaration near line 5).

```php
final class Context
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$contextPath`

```php
public string $contextPath;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

### `$contextName`

```php
public string $contextName;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

### `$contextId`

```php
public string $contextId;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(
        public string $contextPath,
        public string $contextName,
        public string $contextId,
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `public string $contextPath` | See signature for accepted type and optional default. |
| `public string $contextName` | See signature for accepted type and optional default. |
| `public string $contextId` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->contextPath = $contextPath;
        $this->contextName = $contextName;
        $this->contextId = $contextId;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace context;

// Build the value/component from explicit caller-provided inputs.
function createContext(string $contextPath, string $contextName, string $contextId): \context\Context
{
    return new \context\Context($contextPath, $contextName, $contextId);
}
```

For a complete feature workflow, see [Context guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Events-And-Context).
