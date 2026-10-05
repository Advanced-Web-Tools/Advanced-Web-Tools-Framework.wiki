# `render\enums\ETemplateExceptions`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Rendering guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Defines the named choices used by rendering. Case declarations below show the backing values, if any.

## How it works

Render holds bundle/DOM state. View performs the Blade compile/run step. BladeOne supports the integrated .awt.php extension and package-specific @asset, @data, and @resource directives. Compiler helper methods belong to the internal extension surface.

## Declaration and source

Source: [awt_src/classes/render/enums/ETemplateExceptions.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/render/enums/ETemplateExceptions.php) (declaration near line 5).

```php
enum ETemplateExceptions
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `ExtendsInvalidPath`

```php
case ExtendsInvalidPath;
```

### `TemplateUnknownMethod`

```php
case TemplateUnknownMethod;
```

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

No methods are declared directly.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace render\enums;

$choice = \render\enums\ETemplateExceptions::ExtendsInvalidPath;
$name = $choice->name;
```

For a complete feature workflow, see [Rendering guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
