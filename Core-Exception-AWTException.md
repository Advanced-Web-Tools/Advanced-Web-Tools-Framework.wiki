# `exception\AWTException`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Exceptions guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Contributing)

## Purpose

Wraps another throwable with framework exception context for the global error handler.

## How it works

The global handler wraps non-framework throwables and chooses CLI or web rendering. DEBUG controls extra diagnostics. Native PHP Throwable chaining and framework Context preserve the origin of failures.

## Declaration and source

Source: [awt_src/classes/exception/AWTException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/exception/AWTException.php) (declaration near line 5).

```php
class AWTException extends ExceptionBase
```

Related contracts and collaborators (including the parent reference where available):

- [`exception\ExceptionBase`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Exception-ExceptionBase)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `buildMessage()`

Returns `"AWT has encountered an error. While executing within the {$this->context->contextName}."`.

```php
public function buildMessage(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "AWT has encountered an error. While executing within the {$this->context->contextName}.";
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace exception;

// Integration helper: caller supplies the initialized component and inputs.
function useAWTException(\exception\AWTException $component): void
{
    $component->buildMessage();
}
```

For a complete feature workflow, see [Exceptions guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Contributing).
