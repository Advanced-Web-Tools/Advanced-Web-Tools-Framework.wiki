# `database\creator\interface\ITableSchemaProvider`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Defines the ITableSchemaProvider contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/creator/interface/ITableSchemaProvider.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/creator/interface/ITableSchemaProvider.php) (declaration near line 20).

```php
interface ITableSchemaProvider
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `executeDDL()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function executeDDL(string $sql): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sql` | A complete DDL statement with no placeholders. |

Return contract: `bool`.

Source PHPDoc declares: `\RuntimeException`. Refer to the implementation below for the actual branches.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\creator\interface;

// Integration helper: caller supplies the initialized component and inputs.
function useITableSchemaProvider(\database\creator\interface\ITableSchemaProvider $component, string $sql): void
{
    $component->executeDDL($sql);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
