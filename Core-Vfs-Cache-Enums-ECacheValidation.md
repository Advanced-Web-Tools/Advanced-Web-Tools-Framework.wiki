# `vfs\cache\enums\ECacheValidation`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Defines the named choices used by virtual filesystem. Case declarations below show the backing values, if any.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/cache/enums/ECacheValidation.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/cache/enums/ECacheValidation.php) (declaration near line 5).

```php
enum ECacheValidation: string
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `NONE`

```php
case NONE = 'none';
```

Declared value: `'none'`.

### `EXPIRE`

```php
case EXPIRE = 'expire';
```

Declared value: `'expire'`.

### `EXPIRE_LONGER`

```php
case EXPIRE_LONGER = 'expire_longer';
```

Declared value: `'expire_longer'`.

### `MODIFIED`

```php
case MODIFIED = 'modified';
```

Declared value: `'modified'`.

### `HASH`

```php
case HASH = 'hash';
```

Declared value: `'hash'`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

No methods are declared directly.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\cache\enums;

$choice = \vfs\cache\enums\ECacheValidation::NONE;
$name = $choice->name;
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
