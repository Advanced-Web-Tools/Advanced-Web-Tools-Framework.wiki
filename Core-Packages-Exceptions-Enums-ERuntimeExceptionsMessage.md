# `packages\exceptions\enums\ERuntimeExceptionsMessage`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the named choices used by legacy packages. Case declarations below show the backing values, if any.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/exceptions/enums/ERuntimeExceptionsMessage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/exceptions/enums/ERuntimeExceptionsMessage.php) (declaration near line 7).

```php
enum ERuntimeExceptionsMessage: string
```

Related contracts and collaborators (including the parent reference where available):

- [`exception\ExceptionBase`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Exception-ExceptionBase)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `EXECUTION`

```php
case EXECUTION = "There was an error while executing the package.";
```

Declared value: `"There was an error while executing the package."`.

### `NO_RUNTIME`

```php
case NO_RUNTIME = "No runtime found for package.";
```

Declared value: `"No runtime found for package."`.

### `INVALID_FLAG`

```php
case INVALID_FLAG = "Invalid flag encountered.";
```

Declared value: `"Invalid flag encountered."`.

### `CIRCULAR_DEPENDENCY`

```php
case CIRCULAR_DEPENDENCY = "Circular dependency detected.";
```

Declared value: `"Circular dependency detected."`.

### `MISSING_RUNTIME_API`

```php
case MISSING_RUNTIME_API = "RuntimeAPI not found for linked file.";
```

Declared value: `"RuntimeAPI not found for linked file."`.

### `UNKNOWN_RUNTIME_EXCEPTION`

```php
case UNKNOWN_RUNTIME_EXCEPTION = "Unknown runtime exception.";
```

Declared value: `"Unknown runtime exception."`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

No methods are declared directly.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\exceptions\enums;

use exception\ExceptionBase;

$choice = \packages\exceptions\enums\ERuntimeExceptionsMessage::EXECUTION;
$name = $choice->name;
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
