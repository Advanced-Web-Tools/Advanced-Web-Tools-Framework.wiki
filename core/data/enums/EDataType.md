# `data\enums\EDataType`

[Core index](../../README.md) · [Legacy media data guide](../../../development/storage-and-resources.md)

## Purpose

Defines the named choices used by legacy media data. Case declarations below show the backing values, if any.

## How it works

Legacy awt_data records remain supported for @data URLs. New persistent storage uses awt_storage. The installer compatibility helper preserves both formats rather than treating them as the same metadata schema.

## Declaration and source

Source: [awt_src/classes/data/enums/EDataType.php](../../../../awt_src/classes/data/enums/EDataType.php) (declaration near line 18).

```php
enum EDataType
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `Image`

```php
case Image;
```

### `Icon`

```php
case Icon;
```

### `Audio`

```php
case Audio;
```

### `Document`

```php
case Document;
```

### `Video`

```php
case Video;
```

### `Cache`

```php
case Cache;
```

### `TempData`

```php
case TempData;
```

### `Other`

```php
case Other;
```

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

No methods are declared directly.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace data\enums;

$choice = \data\enums\EDataType::Image;
$name = $choice->name;
```

For a complete feature workflow, see [Legacy media data guide](../../../development/storage-and-resources.md).
