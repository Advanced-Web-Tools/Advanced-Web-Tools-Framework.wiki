# `packages\runtime\handler\enums\ERuntimeExceptions`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Defines the named choices used by legacy packages. Case declarations below show the backing values, if any.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/runtime/handler/enums/ERuntimeExceptions.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/runtime/handler/enums/ERuntimeExceptions.php) (declaration near line 12).

```php
enum ERuntimeExceptions
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `InvalidFlag`

```php
case InvalidFlag;
```

Exception thrown when an invalid flag is encountered during runtime.

### `CircularError`

```php
case CircularError;
```

Exception thrown when a circular dependency error occurs, indicating that some packages are waiting
for each other to be loaded.

### `NotRuntime`

```php
case NotRuntime;
```

Exception thrown when a non-runtime object is provided where a runtime object is expected.

### `MissingRuntimeAPI`

```php
case MissingRuntimeAPI;
```

Exception thrown when the runtime attempts to initialize the RuntimeAPI, but it is not found.

### `LinkerMissingRuntimeAPI`

```php
case LinkerMissingRuntimeAPI;
```

Exception thrown when the linker provided non-runtime API files, indicating a configuration issue.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

No methods are declared directly.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\runtime\handler\enums;

$choice = \packages\runtime\handler\enums\ERuntimeExceptions::InvalidFlag;
$name = $choice->name;
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
