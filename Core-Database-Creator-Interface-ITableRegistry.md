# `database\creator\interface\ITableRegistry`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Defines the ITableRegistry contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/creator/interface/ITableRegistry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/creator/interface/ITableRegistry.php) (declaration near line 20).

```php
interface ITableRegistry
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `tableExists()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function tableExists(string $name): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The table name to look up. |

Return contract: `bool`.

### `columnExists()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function columnExists(string $table, string $column): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The table to inspect. |
| `string $column` | The column name to look up. |

Return contract: `bool`.

### `getTableId()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function getTableId(string $name): ?int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The table name. |

Return contract: `?int`.

### `registerTable()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function registerTable(string $name, int $creatorId): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The table name. |
| `int $creatorId` | The package/plugin ID that created the table. |

Return contract: `int`.

### `registerColumn()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function registerColumn(int $tableId, string $columnName, string $columnType): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $tableId` | The registry ID returned by registerTable(). |
| `string $columnName` | The column name. |
| `string $columnType` | The lowercase SQL type keyword (e.g. "int", "varchar"). |

Return contract: `void`.

### `unregisterTable()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function unregisterTable(string $name): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The table name to remove. |

Return contract: `void`.

### `unregisterColumn()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function unregisterColumn(string $table, string $column): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The table that owns the column. |
| `string $column` | The column name to remove. |

Return contract: `void`.

### `updateColumnType()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function updateColumnType(string $table, string $column, string $newType): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The table that owns the column. |
| `string $column` | The column whose type changed. |
| `string $newType` | The new lowercase SQL type keyword. |

Return contract: `void`.

### `renameColumn()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function renameColumn(string $table, string $oldName, string $newName): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table` | The table that owns the column. |
| `string $oldName` | The current column name. |
| `string $newName` | The new column name. |

Return contract: `void`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\creator\interface;

// Integration helper: caller supplies the initialized component and inputs.
function useITableRegistry(\database\creator\interface\ITableRegistry $component, string $name): void
{
    $component->tableExists($name);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
