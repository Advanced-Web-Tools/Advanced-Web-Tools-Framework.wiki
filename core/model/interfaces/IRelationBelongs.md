# `model\interfaces\IRelationBelongs`

[Core index](../../README.md) · [Models guide](../../../development/database-and-models.md)

## Purpose

Defines the IRelationBelongs contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Model extends DatabaseManager. fill uses an allowlist; hydrateRow/fromArray serve trusted data. Casts, output hiding, writable attributes, original-state snapshots, and eager relationship definitions govern different stages. ModelCollection loads eagerly.

## Declaration and source

Source: [awt_src/classes/model/interfaces/IRelationBelongs.php](../../../../awt_src/classes/model/interfaces/IRelationBelongs.php) (declaration near line 6).

```php
interface IRelationBelongs
```

Related contracts and collaborators (including the parent reference where available):

- [`model\Model`](../Model.md)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `belongsTo()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function belongsTo(): array
```

Return contract: `array`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace model\interfaces;

use model\Model;

// Integration helper: caller supplies the initialized component and inputs.
function useIRelationBelongs(\model\interfaces\IRelationBelongs $component): void
{
    $component->belongsTo();
}
```

For a complete feature workflow, see [Models guide](../../../development/database-and-models.md).
