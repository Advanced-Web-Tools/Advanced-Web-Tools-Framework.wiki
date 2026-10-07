# database\creator\table\TableRegistry

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Database) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/database/creator/table/TableRegistry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php) · Snapshot `8411f4287706`.

DatabaseManager delegates SQL generation to QueryBuilder, execution to IProvider, and result caching to ICache. Schema builders use MySQL DDL and the framework table registry.

## Imports and dependencies

```php
use database\creator\interface\ITableRegistry;
use database\DatabaseManager;
```


## TableRegistry

### Declaration and architectural role

```php
class TableRegistry implements ITableRegistry
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

TableRegistry

Manages the framework's schema registry: the awt_table and
awt_table_structure tables that record every table and column created
by the framework.

All reads and writes go through DatabaseManager so they participate in
the same read-through cache and condition-aware invalidation as the rest
of the application.

This class handles only registry data. It never issues DDL or touches
the real database schema; that is TableSchemaProvider's responsibility.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private readonly DatabaseManager $db` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private readonly DatabaseManager $db, )` |
| [tableExists](#method-tableexists) | `public function tableExists(string $name): bool` |
| [columnExists](#method-columnexists) | `public function columnExists(string $table, string $column): bool` |
| [getTableId](#method-gettableid) | `public function getTableId(string $name): ?int` |
| [registerTable](#method-registertable) | `public function registerTable(string $name, int $creatorId): int` |
| [registerColumn](#method-registercolumn) | `public function registerColumn(int $tableId, string $columnName, string $columnType): void` |
| [unregisterTable](#method-unregistertable) | `public function unregisterTable(string $name): void` |
| [unregisterColumn](#method-unregistercolumn) | `public function unregisterColumn(string $table, string $column): void` |
| [updateColumnType](#method-updatecolumntype) | `public function updateColumnType(string $table, string $column, string $newType): void` |
| [renameColumn](#method-renamecolumn) | `public function renameColumn(string $table, string $oldName, string $newName): void` |
| [findByOwner](#method-findbyowner) | `public function findByOwner(int $ownerId): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L27)

```php
public function __construct(
        private readonly DatabaseManager $db,
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$db` | `private readonly DatabaseManager $db` | The database manager used for all registry queries. |


@param DatabaseManager $db The database manager used for all registry queries.

Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-tableexists"></a>

### `tableExists`

[Source line 36](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L36)

```php
public function tableExists(string $name): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


{@inheritdoc}

Return expressions (including local callbacks): `!empty($rows)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// =========================================================================
    // ITableRegistry
    // =========================================================================

    /** {@inheritdoc} */
    public function tableExists(string $name): bool
    {
        $rows = $this->db
            ->table('awt_table')
            ->select(['id'])
            ->where(['name' => $name])
            ->get();

        return !empty($rows);
    }
```


</details>

<a id="method-columnexists"></a>

### `columnExists`

[Source line 48](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L48)

```php
public function columnExists(string $table, string $column): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$column` | `string $column` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


{@inheritdoc}

Return expressions (including local callbacks): `false`; `!empty($rows)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function columnExists(string $table, string $column): bool
    {
        $tableId = $this->getTableId($table);

        if ($tableId === null) {
            return false;
        }

        $rows = $this->db
            ->table('awt_table_structure')
            ->select(['id'])
            ->where(['table_id' => $tableId, 'column_name' => $column])
            ->get();

        return !empty($rows);
    }
```


</details>

<a id="method-gettableid"></a>

### `getTableId`

[Source line 66](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L66)

```php
public function getTableId(string $name): ?int
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


{@inheritdoc}

Return expressions (including local callbacks): `!empty($rows) ? (int) $rows[0]['id'] : null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function getTableId(string $name): ?int
    {
        $rows = $this->db
            ->table('awt_table')
            ->select(['id'])
            ->where(['name' => $name])
            ->get();

        return !empty($rows) ? (int) $rows[0]['id'] : null;
    }
```


</details>

<a id="method-registertable"></a>

### `registerTable`

[Source line 78](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L78)

```php
public function registerTable(string $name, int $creatorId): int
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$creatorId` | `int $creatorId` | Package ownership ID written into schema registry records. |


{@inheritdoc}

Return expressions (including local callbacks): `(int) $this->db ->table('awt_table') ->insert(['name' => $name, 'creator' => $creatorId]) ->executeInsert()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function registerTable(string $name, int $creatorId): int
    {
        return (int) $this->db
            ->table('awt_table')
            ->insert(['name' => $name, 'creator' => $creatorId])
            ->executeInsert();
    }
```


</details>

<a id="method-registercolumn"></a>

### `registerColumn`

[Source line 87](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L87)

```php
public function registerColumn(int $tableId, string $columnName, string $columnType): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$tableId` | `int $tableId` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$columnName` | `string $columnName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$columnType` | `string $columnType` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


{@inheritdoc}

Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function registerColumn(int $tableId, string $columnName, string $columnType): void
    {
        $this->db
            ->table('awt_table_structure')
            ->insert([
                'table_id'    => $tableId,
                'column_name' => $columnName,
                'column_type' => strtolower($columnType),
            ])
            ->executeInsert();
    }
```


</details>

<a id="method-unregistertable"></a>

### `unregisterTable`

[Source line 100](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L100)

```php
public function unregisterTable(string $name): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


{@inheritdoc}

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function unregisterTable(string $name): void
    {
        $tableId = $this->getTableId($name);

        if ($tableId === null) {
            return;
        }

        // Remove all column entries first to satisfy any foreign key constraints
        // on awt_table_structure that reference awt_table.id.
        $this->db->transaction(function () use ($tableId, $name): void {
            // Tables with no registered columns legitimately delete zero column rows.
            $this->db->table('awt_table_structure')->where(['table_id' => $tableId])->delete();
            if (!$this->db->table('awt_table')->where(['id' => $tableId])->delete()) {
                throw new \RuntimeException("Failed to unregister table: {$name}");
            }
        });
    }
```


</details>

<a id="method-unregistercolumn"></a>

### `unregisterColumn`

[Source line 120](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L120)

```php
public function unregisterColumn(string $table, string $column): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$column` | `string $column` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


{@inheritdoc}

Delegates to `getTableId()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function unregisterColumn(string $table, string $column): void
    {
        $tableId = $this->getTableId($table);

        if ($tableId === null) {
            return;
        }

        $this->db
            ->table('awt_table_structure')
            ->where(['table_id' => $tableId, 'column_name' => $column])
            ->delete();
    }
```


</details>

<a id="method-updatecolumntype"></a>

### `updateColumnType`

[Source line 135](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L135)

```php
public function updateColumnType(string $table, string $column, string $newType): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$column` | `string $column` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$newType` | `string $newType` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


{@inheritdoc}

Delegates to `getTableId()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function updateColumnType(string $table, string $column, string $newType): void
    {
        $tableId = $this->getTableId($table);

        if ($tableId === null) {
            return;
        }

        $this->db
            ->table('awt_table_structure')
            ->where(['table_id' => $tableId, 'column_name' => $column])
            ->update(['column_type' => strtolower($newType)]);
    }
```


</details>

<a id="method-renamecolumn"></a>

### `renameColumn`

[Source line 150](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L150)

```php
public function renameColumn(string $table, string $oldName, string $newName): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$oldName` | `string $oldName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$newName` | `string $newName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


{@inheritdoc}

Delegates to `getTableId()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function renameColumn(string $table, string $oldName, string $newName): void
    {
        $tableId = $this->getTableId($table);

        if ($tableId === null) {
            return;
        }

        $this->db
            ->table('awt_table_structure')
            ->where(['table_id' => $tableId, 'column_name' => $oldName])
            ->update(['column_name' => $newName]);
    }
```


</details>

<a id="method-findbyowner"></a>

### `findByOwner`

[Source line 165](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/database/creator/table/TableRegistry.php#L165)

```php
public function findByOwner(int $ownerId): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$ownerId` | `int $ownerId` | Owning record ID or null. |


{@inheritdoc}

Return expressions (including local callbacks): `array_column($rows, 'name')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** {@inheritdoc} */
    public function findByOwner(int $ownerId): array
    {
        $rows = $this->db->table('awt_table')->select(['name'])
            ->where(['creator' => $ownerId])->get();

        return array_column($rows, 'name');
    }
```


</details>

## Related types

- [database\DatabaseManager](Internals-Database-DatabaseManager)

- [database\creator\interface\ITableRegistry](Internals-Database-Creator-Interface-ITableRegistry)
