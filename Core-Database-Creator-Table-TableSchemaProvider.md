# `database\creator\table\TableSchemaProvider`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Obtains table/column metadata through the configured registry.

## How it works

DatabaseManager delegates SQL construction to QueryBuilder and execution to IProvider. Values are bound; identifiers are validated. SELECT caches include bindings, writes invalidate the table, JOIN reads bypass caching, and managed transactions defer invalidation until commit.

## Declaration and source

Source: [awt_src/classes/database/creator/table/TableSchemaProvider.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/database/creator/table/TableSchemaProvider.php) (declaration near line 20).

```php
class TableSchemaProvider implements ITableSchemaProvider
```

Related contracts and collaborators (including the parent reference where available):

- [`database\creator\interface\ITableSchemaProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Creator-Interface-ITableSchemaProvider)
- [`database\interface\IProvider`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Interface-IProvider)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$provider`

```php
private readonly IProvider $provider;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `executeDDL()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        private readonly IProvider $provider,
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly IProvider $provider` | The database execution provider. |

Return contract: no explicit PHP return type.

### `executeDDL()`

{@inheritdoc}
 The statement is executed with an empty bindings array because DDL never uses parameterised placeholders.

```php
public function executeDDL(string $sql): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $sql` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$stmt = $this->provider->execute($sql, []);
        $stmt->closeCursor();
        return true;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace database\creator\table;

use database\creator\interface\ITableSchemaProvider;
use database\interface\IProvider;

// Integration helper: caller supplies the initialized component and inputs.
function useTableSchemaProvider(\database\creator\table\TableSchemaProvider $component, string $sql): void
{
    $component->executeDDL($sql);
}
```

For a complete feature workflow, see [Database and schema guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
