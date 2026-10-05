# `model\exceptions\ModelCreationException`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Models guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Reports failures in models. Constructor and context details are recorded below; inherited Throwable methods retain PHP behavior.

## How it works

Model extends DatabaseManager. fill uses an allowlist; hydrateRow/fromArray serve trusted data. Casts, output hiding, writable attributes, original-state snapshots, and eager relationship definitions govern different stages. ModelCollection loads eagerly.

## Declaration and source

Source: [awt_src/classes/model/exceptions/ModelCreationException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/model/exceptions/ModelCreationException.php) (declaration near line 7).

```php
class ModelCreationException extends ExceptionBase
```

Related contracts and collaborators (including the parent reference where available):

- [`exception\ExceptionBase`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Exception-ExceptionBase)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `buildMessage()`

Returns `"Model Exception: There was an error creating the model. Within {$this->context->contextName}."`.

```php
public function buildMessage(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "Model Exception: There was an error creating the model. Within {$this->context->contextName}.";
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace model\exceptions;

use exception\ExceptionBase;

// Integration helper: caller supplies the initialized component and inputs.
function useModelCreationException(\model\exceptions\ModelCreationException $component): void
{
    $component->buildMessage();
}
```

For a complete feature workflow, see [Models guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
