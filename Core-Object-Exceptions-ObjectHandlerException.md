# `object\exceptions\ObjectHandlerException`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Object creation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Extending-The-Framework)

## Purpose

Reports failures in object creation. Constructor and context details are recorded below; inherited Throwable methods retain PHP behavior.

## How it works

ObjectFactory delays construction until create(), applies configured properties, then calls configured methods. ObjectHandler discovers classes declared by a file, including previously included files. ObjectCollection is an in-memory typed/indexed container.

## Declaration and source

Source: [awt_src/classes/object/exceptions/ObjectHandlerException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/object/exceptions/ObjectHandlerException.php) (declaration near line 7).

```php
class ObjectHandlerException extends ExceptionBase
```

Related contracts and collaborators (including the parent reference where available):

- [`exception\ExceptionBase`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Exception-ExceptionBase)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `buildMessage()`

Returns `"Object Handler Exception: There was an error creating the object. Within {$this->context->contextName}."`.

```php
public function buildMessage(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "Object Handler Exception: There was an error creating the object. Within {$this->context->contextName}.";
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace object\exceptions;

use exception\ExceptionBase;

// Integration helper: caller supplies the initialized component and inputs.
function useObjectHandlerException(\object\exceptions\ObjectHandlerException $component): void
{
    $component->buildMessage();
}
```

For a complete feature workflow, see [Object creation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Extending-The-Framework).
