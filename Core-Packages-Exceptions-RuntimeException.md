# `packages\exceptions\RuntimeException`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Reports failures in legacy packages. Constructor and context details are recorded below; inherited Throwable methods retain PHP behavior.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/exceptions/RuntimeException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/exceptions/RuntimeException.php) (declaration near line 8).

```php
class RuntimeException extends ExceptionBase
```

Related contracts and collaborators (including the parent reference where available):

- [`exception\ExceptionBase`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Exception-ExceptionBase)
- [`packages\exceptions\enums\ERuntimeExceptionsMessage`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Exceptions-Enums-ERuntimeExceptionsMessage)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$ERuntimeExceptionsMessage`

```php
private ERuntimeExceptionsMessage $ERuntimeExceptionsMessage;
```

Used by `__construct()`, `buildMessage()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(ERuntimeExceptionsMessage $ERuntimeExceptionsMessage, ?\Throwable $previous = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `ERuntimeExceptionsMessage $ERuntimeExceptionsMessage` | See signature for accepted type and optional default. |
| `?\Throwable $previous = null` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->ERuntimeExceptionsMessage = $ERuntimeExceptionsMessage;
        parent::__construct($previous);
```

</details>

### `buildMessage()`

Returns `"{$this->context->contextName} runtime error. {$this->ERuntimeExceptionsMessage->value}"`.

```php
public function buildMessage(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "{$this->context->contextName} runtime error. {$this->ERuntimeExceptionsMessage->value}";
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\exceptions;

use exception\ExceptionBase;
use packages\exceptions\enums\ERuntimeExceptionsMessage;

// Integration helper: caller supplies the initialized component and inputs.
function useRuntimeException(\packages\exceptions\RuntimeException $component): void
{
    $component->buildMessage();
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
