# `model\Model`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Models guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Database-backed model with trusted hydration, allowlisted assignment, casts, persistence, change tracking, and eager relationships.

## How it works

Model extends DatabaseManager. fill uses an allowlist; hydrateRow/fromArray serve trusted data. Casts, output hiding, writable attributes, original-state snapshots, and eager relationship definitions govern different stages. ModelCollection loads eagerly.

## Declaration and source

Source: [awt_src/classes/model/Model.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/model/Model.php) (declaration near line 24).

```php
abstract class Model extends DatabaseManager implements \JsonSerializable
```

Related contracts and collaborators (including the parent reference where available):

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`model\exceptions\ModelCRUDException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Exceptions-ModelCRUDException)
- [`model\exceptions\ModelCreationException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Exceptions-ModelCreationException)
- [`model\interfaces\IRelationBelongs`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Interfaces-IRelationBelongs)
- [`model\interfaces\IRelationHasMany`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Interfaces-IRelationHasMany)
- [`model\interfaces\IRelationWith`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Interfaces-IRelationWith)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$model_source`

```php
public ?string $model_source = null;
```

Declared default: `null`.

Used by `selectByID()`, `selectAll()`, `save()`, `saveModel()`, `deleteModel()`, `find()`, `hydrateRow()`, `newQuery()`, `getModels()`. These operations describe how the state is initialized, read, or changed.

### `$model_id`

```php
protected ?int $model_id = null;
```

Declared default: `null`.

Used by `loadHasMany()`, `setModelId()`, `save()`, `saveModel()`, `deleteModel()`, `hydrateRow()`, `clearLoadedAttributes()`, `existsInDatabase()`, `getKey()`. These operations describe how the state is initialized, read, or changed.

### `$id_column`

```php
public ?string $id_column = null;
```

Declared default: `null`.

Used by `selectByID()`, `loadHasMany()`, `save()`, `saveModel()`, `deleteModel()`, `hydrateRow()`, `getModels()`. These operations describe how the state is initialized, read, or changed.

### `$dynamicData`

```php
public array $dynamicData = [];
```

Declared default: `[]`.

Used by `getParam()`, `assignAttribute()`, `clearLoadedAttributes()`, `__toArray()`, `__isset()`, `__get()`. These operations describe how the state is initialized, read, or changed.

### `$paramBlackList`

```php
protected array $paramBlackList = ["tables", "model_source", "id_column"];
```

Declared default: `["tables", "model_source", "id_column"]`.

Used by `paramBlackList()`, `persistenceAttributes()`. These operations describe how the state is initialized, read, or changed.

### `$ormOriginal`

```php
private array $ormOriginal = [];
```

Declared default: `[]`.

Initializes the Model by calling the parent constructor of
DatabaseManager.

### `$ormMissingAttributes`

```php
private array $ormMissingAttributes = [];
```

Declared default: `[]`.

Used by `assignAttribute()`, `clearLoadedAttributes()`, `__toArray()`, `__get()`. These operations describe how the state is initialized, read, or changed.

### `$ormLoadedKeys`

```php
private array $ormLoadedKeys = [];
```

Declared default: `[]`.

Used by `hydrateRow()`, `clearLoadedAttributes()`. These operations describe how the state is initialized, read, or changed.

### `$ormLoading`

```php
private static array $ormLoading = [];
```

Declared default: `[]`.

Used by `hydrateRow()`. These operations describe how the state is initialized, read, or changed.

### `$ormRelationKeys`

```php
private array $ormRelationKeys = [];
```

Declared default: `[]`.

Used by `loadHasMany()`, `loadRelationObject()`, `clearLoadedAttributes()`, `persistenceAttributes()`, `__get()`. These operations describe how the state is initialized, read, or changed.

### `$ormLastChanges`

```php
private array $ormLastChanges = [];
```

Declared default: `[]`.

Used by `save()`, `saveModel()`, `clearLoadedAttributes()`, `getChanges()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(
        ?\database\interface\IProvider $provider = null,
        ?\database\query\QueryBuilder $builder = null,
        ?\database\interface\ICache $cache = null,
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?\database\interface\IProvider $provider = null` | See signature for accepted type and optional default. |
| `?\database\query\QueryBuilder $builder = null` | See signature for accepted type and optional default. |
| `?\database\interface\ICache $cache = null` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
parent::__construct(
            $provider ?? new \database\provider\DatabaseProvider(),
            $builder ?? new \database\query\QueryBuilder(),
            $cache ?? new \database\cache\DatabaseCache(),
        );
```

</details>

### `selectByID()`

Selects a record from the specified table by its ID and populates the object's properties with the data from the selected row. Updates `$this->model_source`, `$this->id_column`. Uses `inferTableName()`, `table()`, `clearLoadedAttributes()`, `hydrateRow()`.

```php
final public function selectByID(?int $id, string $table = '', string $column = ''): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $id` | The ID of the record to be selected. If null, the method returns without performing any operation. |
| `string $table = ''` | Optional. The name of the table to query from. Defaults to an inferred table name if not provided. |
| `string $column = ''` | Optional. The column name used to match the ID. Defaults to 'id' if not provided. |

Return contract: `void`.

Direct exception construction: `ModelCreationException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($id === null) return;

        $table = $table ?: ($this->model_source ?: $this->inferTableName());
        $column = $column ?: ($this->id_column ?: 'id');

        try {
            $result = $this->table($table)->select()->where([$column => $id])->get(1);
            $this->clearLoadedAttributes();
            $this->model_source = $table;
            $this->id_column = $column;
            if ($result === []) return;
            $this->hydrateRow($result[0], $table, $column);
        } catch (Throwable $e) {
            throw new ModelCreationException($e);
        }
```

</details>

### `inferTableName()`

Infers the table name based on the class name of the current object. If the class name is in snake_case, it will be used directly. Otherwise, the class name will be converted from CamelCase to snake_case. Uses `isSnakeCase()`, `camelToSnake()`.

```php
public function inferTableName(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$fullClass = get_class($this);
        $exp = explode("\\", $fullClass);
        $shortClass = end($exp);
        return $this->isSnakeCase($shortClass) ? $shortClass : $this->camelToSnake($shortClass);
```

</details>

### `loadWith()`

Loads a related object based on the specified configuration and data row. Uses `with()`, `loadRelationObject()`.

```php
public function loadWith(array $row): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $row` | The associative array of data used to load the related object. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!($this instanceof IRelationWith)) return;

        $with = $this->with();
        if (empty($with['model']) || empty($with['column'])) return;

        $this->loadRelationObject($with, $row);
```

</details>

### `loadBelongsTo()`

Loads a "Belongs To" relationship object for the current model. Uses `belongsTo()`, `loadRelationObject()`.

```php
public function loadBelongsTo(array $row): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $row` | An associative array representing the data row used to load the related object. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!($this instanceof IRelationBelongs)) return;

        $belongs = $this->belongsTo();
        if (empty($belongs['model']) || empty($belongs['column'])) return;

        $this->loadRelationObject($belongs, $row);
```

</details>

### `loadHasMany()`

Loads and initializes "has many" relationship objects for the current model instance. Updates `$this->ormRelationKeys[]`. Uses `hasMany()`, `find()`.

```php
public function loadHasMany(array $row): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $row` | The row of data representing the current model, containing values needed |

Return contract: `void`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!($this instanceof IRelationHasMany)) return;

        $hasMany = $this->hasMany();
        if (empty($hasMany['model']) || empty($hasMany['column'])) return;

        $models = is_array($hasMany['model']) ? $hasMany['model'] : [$hasMany['model']];

        $initialized = [];
        foreach ($models as $model) {
            $model = ltrim($model, '\\');
            if (!is_subclass_of($model, self::class)) throw new \InvalidArgumentException('Related classes must extend Model.');
            $shortName = $hasMany['as'] ?? (new ReflectionClass($model))->getShortName();
            $this->ormRelationKeys[] = $shortName;
            if (!isset($initialized[$shortName])) {
                $this->{$shortName} = [];
                $initialized[$shortName] = true;
            }
            $prototype = new $model(null);
            $prototype->useConnectionFrom($this);
            $table = $hasMany['table'] ?? $prototype->model_source ?? $prototype->inferTableName();
            $key = $hasMany['key'] ?? $prototype->id_column ?? 'id';
            $localKey = $hasMany['localKey'] ?? $this->id_column ?? 'id';
            $localValue = $row[$localKey] ?? $this->model_id;
            if ($localValue === null) continue;
            $rows = $this->find($hasMany['column'], $localValue, $table);
            foreach ($rows as $relatedRow) {
                if (!empty($hasMany['inConstructor'])) {
                    $related = new $model($relatedRow[$key]);
                    $related->useConnectionFrom($this);
                } else {
                    $related = clone $prototype;
                    $related->useConnectionFrom($this);
                    $related->hydrateRow($relatedRow, $table, $key);
                }
                $this->{$shortName}[] = $related;
            }
        }
```

</details>

### `loadRelationObject()`

Loads and initializes a related object based on the provided relation and row data. Updates `$this->ormRelationKeys[]`. Uses `createRelationObject()`.

```php
protected function loadRelationObject(array $relation, array $row): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $relation` | An associative array defining the relationship, containing details such as the model class and column for foreign key lookup. |
| `array $row` | The data row containing information necessary to resolve the relation, typically including the foreign key value. |

Return contract: `void`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$modelClass = ltrim($relation['model'], '\\');
        if (!is_subclass_of($modelClass, self::class)) throw new \InvalidArgumentException('Related classes must extend Model.');
        $shortName = $relation['as'] ?? (new ReflectionClass($modelClass))->getShortName();
        $this->ormRelationKeys[] = $shortName;
        $this->{$shortName} = $this->createRelationObject($relation, $row);
```

</details>

### `createRelationObject()`

Creates and returns a related object based on the provided relationship definition and optional row data.

```php
protected function createRelationObject(array $relation, array $row = []): ?object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $relation` | An associative array detailing the relationship, including the model class and column for foreign key lookup. |
| `array $row = []` | Optional associative array containing data for resolving the relation, typically with the foreign key value. |

Return contract: `?object`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$modelClass = ltrim($relation['model'], '\\');
        if (!is_subclass_of($modelClass, self::class)) throw new \InvalidArgumentException('Related classes must extend Model.');
        $foreignValue = $row[$relation['column']] ?? null;
        if ($foreignValue === null) return null;
        if (!empty($relation['inConstructor'])) {
            return (new $modelClass($foreignValue))->useConnectionFrom($this);
        }
        $related = (new $modelClass())->useConnectionFrom($this);
        $related->selectByID($foreignValue, $relation['table'] ?? '', $relation['key'] ?? '');
        return $related->existsInDatabase() ? $related : null;
```

</details>

### `selectAll()`

Retrieves all records from the specified table. If no table is provided, it infers the table name from the class name. This method does not populate any properties, as it is intended for fetching data without direct assignment. Uses `inferTableName()`, `table()`.

```php
final protected function selectAll(string $table = ''): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table = ''` | The name of the table to select from. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$table = $table ?: ($this->model_source ?: $this->inferTableName());

        return $this->table($table)->select()->get();
```

</details>

### `getParam()`

Returns the value of the specified property if it exists in the model; otherwise, it returns null. This method is useful for accessing model properties dynamically.

```php
final public function getParam(string $key): mixed
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $key` | The name of the property to retrieve. |

Return contract: `mixed`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (property_exists($this, $key)) {
            $property = new ReflectionProperty($this, $key);
            return $property->isPublic() && $property->isInitialized($this) ? $this->{$key} : null;
        }
        return $this->dynamicData[$key] ?? null;
```

</details>

### `setModelId()`

Runs the setModelId operation. Updates `$this->model_id`.

```php
public function setModelId(int $id): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->model_id = $id;
```

</details>

### `save()`

Saves the current state of the model to the database by updating the record associated with the model's identifier column.
 The method converts the model's properties into an array, applies necessary transformations (such as setting an updated timestamp, if applicable), and removes blacklisted parameters from the update data. It then performs an update operation on the corresponding database table. Updates `$this->model_id`, `$this->model_source`, `$this->id_column`, `$this->ormLastChanges`. Uses `inferTableName()`, `persistenceAttributes()`, `checkColumn()`, `getDirty()`, `table()`, `syncOriginal()`.

```php
public function save(): bool
```

Return contract: `bool`.

Direct exception construction: `\LogicException`, `ModelCRUDException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
try {
            if ($this->model_id === null) throw new \LogicException('Cannot update a model without a primary key.');
            $table = $this->model_source ?: $this->inferTableName();
            $column = $this->id_column ?: 'id';
            $update = $this->persistenceAttributes();
            unset($update[$column]);
            if ($this->checkColumn($table, 'updated_on')) {
                $update['updated_on'] = new \database\query\SqlExpression('CURRENT_TIMESTAMP');
            }
            if ($update === []) return false;
            $changes = $this->getDirty();
            foreach ($update as $attribute => $value) {
                if ($value === 'DEFAULT') $update[$attribute] = new \database\query\BoundValue($value);
            }
            $result = $this->table($table)->where([$column => $this->model_id])->update($update);
            if ($result) {
                $this->model_source = $table;
                $this->id_column = $column;
                $this->ormLastChanges = $changes;
                $this->syncOriginal();
            }
            return $result;
        } catch (Throwable $e) {
            throw new ModelCRUDException($e);
        }
```

</details>

### `saveModel()`

Saves the current model to the database by converting it to an array, removing blacklisted parameters, and inserting it into the specified table. Updates `$this->model_source`, `$this->id_column`, `$this->model_id`, `$this->ormLastChanges`. Uses `inferTableName()`, `persistenceAttributes()`, `table()`, `assignAttribute()`, `syncOriginal()`.

```php
public function saveModel(): int|null
```

Return contract: `int&#124;null`.

Direct exception construction: `ModelCRUDException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
try {
            $this->model_source ??= $this->inferTableName();
            $this->id_column ??= 'id';
            $save = $this->persistenceAttributes();
            $id = $this->table($this->model_source)->insert($save)->executeInsert();
            if ($id !== null) {
                $this->model_id = $id;
                $this->assignAttribute($this->id_column, $id);
                $this->ormLastChanges = $save;
                $this->syncOriginal();
            }
            return $id;
        } catch (Throwable $e) {
            throw new ModelCRUDException($e);
        }
```

</details>

### `deleteModel()`

Deletes the current model from the data source (database) based on the defined identifier column and its value. The identifier column is determined by $id_column, defaulting to "id" if not set. Updates `$this->id_column`, `$this->id_column`, `$this->model_source`, `$this->model_id`, `$this->model_id`. Uses `inferTableName()`, `table()`.

```php
public function deleteModel(): bool
```

Return contract: `bool`.

Direct exception construction: `\LogicException`, `ModelCRUDException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->id_column === null)
            $this->id_column = "id";

        $where = [$this->id_column => $this->model_id];

        if($this->model_source === null)
            $this->model_source = $this->inferTableName();

        try {
          if ($this->model_id === null) throw new \LogicException('Cannot delete a model without a primary key.');
          $deleted = $this->table($this->model_source)->where($where)->delete();
          if ($deleted) $this->model_id = null;
          return $deleted;
        } catch (Throwable $e) {
            throw new ModelCRUDException($e);
        }
```

</details>

### `find()`

Runs the find operation. Uses `inferTableName()`, `table()`.

```php
public function find(string $column, mixed $value, ?string $source = null): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $column` | See signature for accepted type and optional default. |
| `mixed $value` | See signature for accepted type and optional default. |
| `?string $source = null` | See signature for accepted type and optional default. |

Return contract: `array`.

Direct exception construction: `ModelCRUDException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$source ??= $this->model_source ?: $this->inferTableName();

        try {
            return $this->table($source)->select()->where([$column => $value])->get();
        } catch (Throwable $e) {
            throw new ModelCRUDException($e);
        }
```

</details>

### `paramBlackList()`

Adds a given key to the blacklist of parameters. Updates `$this->paramBlackList[]`.

```php
public function paramBlackList(string $key): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $key` | The key to be added to the parameter blacklist. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->paramBlackList[] = $key;
```

</details>

### `camelToSnake()`

Converts a given string to snake case. Uses `isSnakeCase()`.

```php
protected function camelToSnake(string $input): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $input` | string for conversion |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->isSnakeCase($input)) {
            return $input;
        }

        $snake = preg_replace('/(?<!^)[A-Z]/', '_$0', $input);
        return strtolower($snake);
```

</details>

### `isSnakeCase()`

Returns `(bool)preg_match('/^[a-z0-9]+(?:_[a-z0-9]+)*$/', $input)`.

```php
private function isSnakeCase(string $input): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $input` | * @return bool |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return (bool)preg_match('/^[a-z0-9]+(?:_[a-z0-9]+)*$/', $input);
```

</details>

### `fromArray()`

Legacy trusted-data assignment. Use fill() for request input. Uses `assignAttribute()`.

```php
public function fromArray(array $data): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($data as $key => $value) $this->assignAttribute((string) $key, $value);
```

</details>

### `fill()`

Only explicitly allowlisted attributes may be filled from untrusted data. Uses `fillableAttributes()`, `assignAttribute()`. Returns this instance for chaining on the successful path.

```php
public function fill(array $data): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$allowed = array_flip($this->fillableAttributes());
        foreach ($data as $key => $value) {
            if (isset($allowed[$key]) && !in_array($key, ['model_source', 'id_column', 'tables', 'dynamicData'], true)) {
                $this->assignAttribute((string) $key, $value);
            }
        }
        return $this;
```

</details>

### `fillableAttributes()`

Returns `[]`.

```php
protected function fillableAttributes(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return [];
```

</details>

### `hiddenAttributes()`

Returns `[]`.

```php
protected function hiddenAttributes(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return [];
```

</details>

### `attributeCasts()`

Returns `[]`.

```php
protected function attributeCasts(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return [];
```

</details>

### `writableAttributes()`

Returns `null`.

```php
protected function writableAttributes(): ?array
```

Return contract: `?array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return null;
```

</details>

### `assignAttribute()`

Runs the assignAttribute operation. Updates `$this->dynamicData[$key]`. Uses `attributeCasts()`.

```php
private function assignAttribute(string $key, mixed $value): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $key` | See signature for accepted type and optional default. |
| `mixed $value` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (property_exists($this, $key)) {
            $property = new ReflectionProperty($this, $key);
            if (!$property->isPublic() || $property->isStatic()) {
                throw new \InvalidArgumentException("Cannot assign internal model property: {$key}");
            }
        }
        $cast = $this->attributeCasts()[$key] ?? null;
        if ($value !== null && $cast !== null) {
            $value = match ($cast) {
                'int', 'integer' => (int) $value,
                'float' => (float) $value,
                'string' => (string) $value,
                'bool', 'boolean' => filter_var($value, FILTER_VALIDATE_BOOLEAN, FILTER_NULL_ON_FAILURE)
                    ?? throw new \InvalidArgumentException("Invalid boolean attribute: {$key}"),
                'json', 'array' => is_string($value) ? json_decode($value, true, 512, JSON_THROW_ON_ERROR) : $value,
                default => throw new \InvalidArgumentException("Unsupported attribute cast: {$cast}"),
            };
        }
        unset($this->ormMissingAttributes[$key]);
        if (property_exists($this, $key)) $this->{$key} = $value;
        else $this->dynamicData[$key] = $value;
```

</details>

### `hydrateRow()`

Hydrate an already fetched row without executing a constructor lookup. Updates `$this->ormLoadedKeys`, `$this->model_source`, `$this->id_column`, `$this->model_id`. Uses `clearLoadedAttributes()`, `fromArray()`, `inferTableName()`, `loadWith()`, `loadBelongsTo()`, `loadHasMany()`, `syncOriginal()`. Returns this instance for chaining on the successful path.

```php
public function hydrateRow(array $row, ?string $table = null, ?string $key = null): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $row` | See signature for accepted type and optional default. |
| `?string $table = null` | See signature for accepted type and optional default. |
| `?string $key = null` | See signature for accepted type and optional default. |

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->clearLoadedAttributes();
        $this->fromArray($row);
        $this->ormLoadedKeys = array_keys($row);
        $this->model_source = $table ?? $this->model_source ?? $this->inferTableName();
        $this->id_column = $key ?? $this->id_column ?? 'id';
        $this->model_id = isset($row[$this->id_column]) ? (int) $row[$this->id_column] : null;
        $identity = static::class . ':' . $this->model_source . ':' . $this->id_column . ':' . $this->model_id;
        if (!isset(self::$ormLoading[$identity])) {
            self::$ormLoading[$identity] = true;
            try {
                $this->loadWith($row);
                $this->loadBelongsTo($row);
                $this->loadHasMany($row);
            } finally { unset(self::$ormLoading[$identity]); }
        }
        $this->syncOriginal();
        return $this;
```

</details>

### `clearLoadedAttributes()`

Runs the clearLoadedAttributes operation. Updates `$this->dynamicData`, `$this->model_id`, `$this->ormOriginal`, `$this->ormRelationKeys`, `$this->ormLastChanges`, `$this->ormMissingAttributes`, `$this->ormLoadedKeys`.

```php
private function clearLoadedAttributes(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$defaults = (new ReflectionClass($this))->getDefaultProperties();
        foreach (array_unique([...$this->ormLoadedKeys, ...array_keys($this->ormOriginal)]) as $key) {
            if (in_array($key, ['model_source', 'id_column', 'tables', 'dynamicData'], true)) continue;
            if (property_exists($this, $key)) {
                $property = new ReflectionProperty($this, $key);
                if (!$property->isPublic() || $property->isReadOnly()) continue;
                if (array_key_exists($key, $defaults)) $this->{$key} = $defaults[$key];
                elseif ($property->getType()?->allowsNull()) $this->{$key} = null;
                else unset($this->{$key});
            }
        }
        $this->dynamicData = [];
        $this->model_id = null;
        $this->ormOriginal = [];
        foreach ($this->ormRelationKeys as $key) unset($this->{$key});
        $this->ormRelationKeys = [];
        $this->ormLastChanges = [];
        $this->ormMissingAttributes = [];
        $this->ormLoadedKeys = [];
```

</details>

### `persistenceAttributes()`

Runs the persistenceAttributes operation. Uses `__toArray()`, `writableAttributes()`, `attributeCasts()`.

```php
private function persistenceAttributes(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$attributes = array_diff_key($this->__toArray(), array_flip([
            ...$this->paramBlackList, 'tables', 'model_source', 'id_column', ...$this->ormRelationKeys,
        ]));
        $writable = $this->writableAttributes();
        if ($writable !== null) $attributes = array_intersect_key($attributes, array_flip($writable));
        foreach ($attributes as $key => $value) {
            $cast = $this->attributeCasts()[$key] ?? null;
            if ($value !== null && in_array($cast, ['json', 'array'], true)) {
                $attributes[$key] = json_encode($value, JSON_THROW_ON_ERROR);
            } elseif ($value instanceof \BackedEnum) $attributes[$key] = $value->value;
        }
        return $attributes;
```

</details>

### `newQuery()`

Start an independent SELECT using this model's configured table and connection. Uses `inferTableName()`.

```php
public function newQuery(): static
```

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$query = clone $this;
        $query->useConnectionFrom($this);
        $query->clearLoadedAttributes();
        $query->table($this->model_source ?: $this->inferTableName())->select();
        return $query;
```

</details>

### `getModels()`

Hydrated results from the current fluent query; legacy get() still returns rows. Uses `queryTable()`, `inferTableName()`, `get()`.

```php
public function getModels(?int $limit = null, ?int $offset = null): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $limit = null` | See signature for accepted type and optional default. |
| `?int $offset = null` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$table = $this->queryTable() ?: ($this->model_source ?: $this->inferTableName());
        $key = $this->id_column ?: 'id';
        return array_map(function (array $row) use ($table, $key) {
            $model = clone $this;
            $model->useConnectionFrom($this);
            return $model->hydrateRow($row, $table, $key);
        }, $this->get($limit, $offset));
```

</details>

### `firstModel()`

Returns `$this->getModels(1)[0] ?? null`.

```php
public function firstModel(): ?static
```

Return contract: `?static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->getModels(1)[0] ?? null;
```

</details>

### `firstModelOrFail()`

Returns `$this->firstModel() ?? throw new \OutOfBoundsException('Model record not found.')`.

```php
public function firstModelOrFail(): static
```

Return contract: `static`.

Direct exception construction: `\OutOfBoundsException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->firstModel() ?? throw new \OutOfBoundsException('Model record not found.');
```

</details>

### `syncOriginal()`

Runs the syncOriginal operation. Updates `$this->ormOriginal`. Uses `persistenceAttributes()`. Returns this instance for chaining on the successful path.

```php
public function syncOriginal(): static
```

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->ormOriginal = $this->persistenceAttributes(); return $this;
```

</details>

### `getDirty()`

Returns `array_filter($this->persistenceAttributes(), fn($value, $key) => !array_key_exists($key, $this->ormOriginal) &#124;&#124; $this->ormOriginal[$key] !== $value, ARRAY_FILTER_USE_BOTH)`.

```php
public function getDirty(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return array_filter($this->persistenceAttributes(), fn($value, $key) =>
            !array_key_exists($key, $this->ormOriginal) || $this->ormOriginal[$key] !== $value, ARRAY_FILTER_USE_BOTH);
```

</details>

### `isDirty()`

Runs the isDirty operation. Uses `getDirty()`.

```php
public function isDirty(?string $attribute = null): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $attribute = null` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$dirty = $this->getDirty();
        return $attribute === null ? $dirty !== [] : array_key_exists($attribute, $dirty);
```

</details>

### `getChanges()`

Returns `$this->ormLastChanges`.

```php
public function getChanges(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->ormLastChanges;
```

</details>

### `existsInDatabase()`

Returns `$this->model_id !== null`.

```php
public function existsInDatabase(): bool
```

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->model_id !== null;
```

</details>

### `getKey()`

Returns `$this->model_id`.

```php
public function getKey(): ?int
```

Return contract: `?int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->model_id;
```

</details>

### `toArray()`

Returns `array_diff_key($this->__toArray(), array_flip(['tables', 'model_source', 'id_column', ...$this->hiddenAttributes()]))`.

```php
public function toArray(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return array_diff_key($this->__toArray(), array_flip(['tables', 'model_source', 'id_column', ...$this->hiddenAttributes()]));
```

</details>

### `jsonSerialize()`

Returns `$this->toArray()`.

```php
public function jsonSerialize(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->toArray();
```

</details>

### `__toString()`

Returns `json_encode($this->toArray(), JSON_THROW_ON_ERROR &#124; JSON_PRETTY_PRINT &#124; JSON_UNESCAPED_SLASHES)`.

```php
public function __toString(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return json_encode($this->toArray(), JSON_THROW_ON_ERROR | JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES);
```

</details>

### `__toArray()`

Converts the object's public properties into an associative array. Only includes properties that are publicly accessible.

```php
public function __toArray(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$reflect = new ReflectionClass($this);
        $vars = $reflect->getProperties(ReflectionProperty::IS_PUBLIC);

        $result = [];

        foreach ($vars as $property) {
            if (!$property->isStatic() && $property->isInitialized($this)) {

                $result[$property->getName()] = $property->getValue($this);

            }
        }

        foreach($this->dynamicData as $key => $value) {
            if ($value === null && isset($this->ormMissingAttributes[$key])) continue;
            $result[$key] = $value;
        }

        unset($result['dynamicData']);


        return $result;
```

</details>

### `__isset()`

Retrieves the value of a requested property. Checks for both declared properties and dynamic data.

```php
public function __isset(string $name): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | Name of the property to retrieve. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (property_exists($this, $name)) {
            $property = new ReflectionProperty($this, $name);
            return $property->isPublic() && $property->isInitialized($this) && $this->{$name} !== null;
        }
        return isset($this->dynamicData[$name]);
```

</details>

### `__get()`

Runs the __get operation. Updates `$this->ormRelationKeys[]`, `$this->dynamicData[$name]`, `$this->ormMissingAttributes[$name]`, `$this->dynamicData[$name]`. Uses `with()`, `createRelationObject()`, `__toArray()`.

```php
public function &__get(string $name): mixed
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `mixed`.

Direct exception construction: `\LogicException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (property_exists($this, $name)) {
            throw new \LogicException("Model property is internal or uninitialized: {$name}");
        }

        if (array_key_exists($name, $this->dynamicData)) {
            return $this->dynamicData[$name];
        }

        if ($this instanceof IRelationWith) {
            $with = $this->with();
            $modelClass = $with['model'] ?? null;

            if ($modelClass) {
                $parts = explode('\\', $modelClass);
                $shortName = end($parts);
                $alias = $with['as'] ?? $shortName;

                if ($alias === $name) {
                    $this->ormRelationKeys[] = $name;
                    $this->dynamicData[$name] = $this->createRelationObject($with, $this->__toArray());
                    return $this->dynamicData[$name];
                }
            }
        }

        // Initialize null if nothing found
        $this->ormMissingAttributes[$name] = true;
        $this->dynamicData[$name] = null;
        return $this->dynamicData[$name];
```

</details>

### `__set()`

Dynamically sets a value to a property. Updates an existing property if it exists, otherwise adds it to dynamic data. Uses `assignAttribute()`.

```php
public function __set(string $name, mixed $value): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The name of the property to set. |
| `mixed $value` | The value to assign to the property. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->assignAttribute($name, $value);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace model;

use database\DatabaseManager;
use model\exceptions\ModelCreationException;
use model\exceptions\ModelCRUDException;
use model\interfaces\IRelationBelongs;
use model\interfaces\IRelationHasMany;
use model\interfaces\IRelationWith;
use ReflectionClass;
use ReflectionProperty;
use Throwable;

// The caller supplies an initialized Model implementation/instance.
function inspectModel(\model\Model $component): mixed
{
    return $component->inferTableName();
}
```

For a complete feature workflow, see [Models guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
