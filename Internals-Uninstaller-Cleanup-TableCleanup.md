# uninstaller\cleanup\TableCleanup

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/uninstaller/cleanup/TableCleanup.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/cleanup/TableCleanup.php) · Snapshot `8411f4287706`.

Uninstallation deletes the package record before attempting each cleanup collaborator. Failures are collected; cleanup continues and can leave partial state.

## Imports and dependencies

```php
use database\creator\interface\ITableRegistry;
use database\creator\interface\ITableSchemaProvider;
use uninstaller\interfaces\IPackageCleanup;
```


## TableCleanup

### Declaration and architectural role

```php
class TableCleanup implements IPackageCleanup
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private readonly ITableRegistry $registry` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private readonly ITableSchemaProvider $schema` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private readonly ITableRegistry $registry, private readonly ITableSchemaProvider $schema, )` |
| [clean](#method-clean) | `public function clean(int $id, string $name): array` |

<a id="method-__construct"></a>

### `__construct`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/cleanup/TableCleanup.php#L11)

```php
public function __construct(
        private readonly ITableRegistry $registry,
        private readonly ITableSchemaProvider $schema,
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$registry` | `private readonly ITableRegistry $registry` | Registration or lookup collaborator. |
| `$schema` | `private readonly ITableSchemaProvider $schema` | DDL executor collaborator. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-clean"></a>

### `clean`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/cleanup/TableCleanup.php#L16)

```php
public function clean(int $id, string $name): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `array_values($pending)`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `\Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function clean(int $id, string $name): array
    {
        $pending = array_fill_keys($this->registry->findByOwner($id), '');
        do {
            $progress = false;
            foreach (array_keys($pending) as $table) {
                try {
                    $quoted = '`' . str_replace('`', '``', $table) . '`';
                    // Allows retry after successful DDL but failed registry cleanup.
                    if (!$this->schema->executeDDL("DROP TABLE IF EXISTS {$quoted}")) {
                        throw new \RuntimeException('Table drop failed.');
                    }
                    $this->registry->unregisterTable($table);
                    unset($pending[$table]);
                    $progress = true;
                } catch (\Throwable $error) {
                    $pending[$table] = "Table {$table}: " . $error->getMessage();
                }
            }
            // Retry failed drops after referencing tables have been removed.
        } while ($progress && $pending !== []);
        return array_values($pending);
    }
```


</details>

## Related types

- [database\creator\interface\ITableRegistry](Internals-Database-Creator-Interface-ITableRegistry)

- [database\creator\interface\ITableSchemaProvider](Internals-Database-Creator-Interface-ITableSchemaProvider)

- [uninstaller\interfaces\IPackageCleanup](Internals-Uninstaller-Interfaces-IPackageCleanup)
