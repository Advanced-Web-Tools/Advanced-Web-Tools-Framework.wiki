# model\Model

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Models) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/model/Model.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php) · Snapshot `8411f4287706`.

Models add hydration, persistence, relations, casts and attribute controls to DatabaseManager. Collections hydrate already fetched rows and provide iteration/counting.

## Imports and dependencies

```php
use database\DatabaseManager;
use model\exceptions\ModelCreationException;
use model\exceptions\ModelCRUDException;
use model\interfaces\IRelationBelongs;
use model\interfaces\IRelationHasMany;
use model\interfaces\IRelationWith;
use ReflectionClass;
use ReflectionProperty;
use Throwable;
```


## Model

### Declaration and architectural role

```php
abstract class Model extends DatabaseManager implements \JsonSerializable
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Model Class

This abstract class extends the DatabaseManager to provide common
functionality for all models, including methods for retrieving
records from the database by ID or retrieving all records from a table.
It serves as a base class for specific models that represent database
entities.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $model_source | `public ?string $model_source = null;` | Used by `selectByID()`, `loadHasMany()`, `selectAll()`, `save()`, `saveModel()`, `deleteModel()`, `find()`, `hydrateRow()`, `newQuery()`, `getModels()`. |
| $model_id | `protected ?int $model_id = null;` | Used by `loadHasMany()`, `setModelId()`, `save()`, `saveModel()`, `deleteModel()`, `hydrateRow()`, `clearLoadedAttributes()`, `existsInDatabase()`, `getKey()`. |
| $id_column | `public ?string $id_column = null;` | Used by `selectByID()`, `loadHasMany()`, `save()`, `saveModel()`, `deleteModel()`, `hydrateRow()`, `getModels()`. |
| $dynamicData | `public array $dynamicData = [];` | Used by `getParam()`, `assignAttribute()`, `clearLoadedAttributes()`, `__toArray()`, `__isset()`, `__get()`. |
| $paramBlackList | `protected array $paramBlackList = ["tables", "model_source", "id_column"];` | Used by `paramBlackList()`, `persistenceAttributes()`. |
| $ormOriginal | `private array $ormOriginal = [];` | Initializes the Model by calling the parent constructor of DatabaseManager. |
| $ormMissingAttributes | `private array $ormMissingAttributes = [];` | Used by `assignAttribute()`, `clearLoadedAttributes()`, `__toArray()`, `__get()`. |
| $ormLoadedKeys | `private array $ormLoadedKeys = [];` | Used by `hydrateRow()`, `clearLoadedAttributes()`. |
| $ormLoading | `private static array $ormLoading = [];` | Used by `hydrateRow()`. |
| $ormRelationKeys | `private array $ormRelationKeys = [];` | Used by `loadHasMany()`, `loadRelationObject()`, `clearLoadedAttributes()`, `persistenceAttributes()`, `__get()`. |
| $ormLastChanges | `private array $ormLastChanges = [];` | Used by `save()`, `saveModel()`, `clearLoadedAttributes()`, `getChanges()`. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( ?\database\interface\IProvider $provider = null, ?\database\query\QueryBuilder $builder = null, ?\database\interface\ICache $cache = null, )` |
| [selectByID](#method-selectbyid) | `final public function selectByID(?int $id, string $table = '', string $column = ''): void` |
| [inferTableName](#method-infertablename) | `public function inferTableName(): string` |
| [loadWith](#method-loadwith) | `public function loadWith(array $row): void` |
| [loadBelongsTo](#method-loadbelongsto) | `public function loadBelongsTo(array $row): void` |
| [loadHasMany](#method-loadhasmany) | `public function loadHasMany(array $row): void` |
| [loadRelationObject](#method-loadrelationobject) | `protected function loadRelationObject(array $relation, array $row): void` |
| [createRelationObject](#method-createrelationobject) | `protected function createRelationObject(array $relation, array $row = []): ?object` |
| [selectAll](#method-selectall) | `final protected function selectAll(string $table = ''): array` |
| [getParam](#method-getparam) | `final public function getParam(string $key): mixed` |
| [setModelId](#method-setmodelid) | `public function setModelId(int $id): void` |
| [save](#method-save) | `public function save(): bool` |
| [saveModel](#method-savemodel) | `public function saveModel(): int\|null` |
| [deleteModel](#method-deletemodel) | `public function deleteModel(): bool` |
| [find](#method-find) | `public function find(string $column, mixed $value, ?string $source = null): array` |
| [paramBlackList](#method-paramblacklist) | `public function paramBlackList(string $key): void` |
| [camelToSnake](#method-cameltosnake) | `protected function camelToSnake(string $input): string` |
| [isSnakeCase](#method-issnakecase) | `private function isSnakeCase(string $input): bool` |
| [fromArray](#method-fromarray) | `public function fromArray(array $data): void` |
| [fill](#method-fill) | `public function fill(array $data): static` |
| [fillableAttributes](#method-fillableattributes) | `protected function fillableAttributes(): array` |
| [hiddenAttributes](#method-hiddenattributes) | `protected function hiddenAttributes(): array` |
| [attributeCasts](#method-attributecasts) | `protected function attributeCasts(): array` |
| [writableAttributes](#method-writableattributes) | `protected function writableAttributes(): ?array` |
| [assignAttribute](#method-assignattribute) | `private function assignAttribute(string $key, mixed $value): void` |
| [hydrateRow](#method-hydraterow) | `public function hydrateRow(array $row, ?string $table = null, ?string $key = null): static` |
| [clearLoadedAttributes](#method-clearloadedattributes) | `private function clearLoadedAttributes(): void` |
| [persistenceAttributes](#method-persistenceattributes) | `private function persistenceAttributes(): array` |
| [newQuery](#method-newquery) | `public function newQuery(): static` |
| [getModels](#method-getmodels) | `public function getModels(?int $limit = null, ?int $offset = null): array` |
| [firstModel](#method-firstmodel) | `public function firstModel(): ?static` |
| [firstModelOrFail](#method-firstmodelorfail) | `public function firstModelOrFail(): static` |
| [syncOriginal](#method-syncoriginal) | `public function syncOriginal(): static` |
| [getDirty](#method-getdirty) | `public function getDirty(): array` |
| [isDirty](#method-isdirty) | `public function isDirty(?string $attribute = null): bool` |
| [getChanges](#method-getchanges) | `public function getChanges(): array` |
| [existsInDatabase](#method-existsindatabase) | `public function existsInDatabase(): bool` |
| [getKey](#method-getkey) | `public function getKey(): ?int` |
| [toArray](#method-toarray) | `public function toArray(): array` |
| [jsonSerialize](#method-jsonserialize) | `public function jsonSerialize(): array` |
| [__toString](#method-__tostring) | `public function __toString(): string` |
| [__toArray](#method-toarray) | `public function __toArray(): array` |
| [__isset](#method-__isset) | `public function __isset(string $name): bool` |
| [__get](#method-__get) | `public function &__get(string $name): mixed` |
| [__set](#method-__set) | `public function __set(string $name, mixed $value): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 45](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L45)

```php
public function __construct(
        ?\database\interface\IProvider $provider = null,
        ?\database\query\QueryBuilder $builder = null,
        ?\database\interface\ICache $cache = null,
    )
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$provider` | `?\database\interface\IProvider $provider = null` | Database execution collaborator; transactions require ITransactionalProvider. |
| `$builder` | `?\database\query\QueryBuilder $builder = null` | SQL-building collaborator; mutable query state is local to this instance. |
| `$cache` | `?\database\interface\ICache $cache = null` | Result-cache collaborator; reads/writes follow the owning manager policy. |


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(
        ?\database\interface\IProvider $provider = null,
        ?\database\query\QueryBuilder $builder = null,
        ?\database\interface\ICache $cache = null,
    ) {
        parent::__construct(
            $provider ?? new \database\provider\DatabaseProvider(),
            $builder ?? new \database\query\QueryBuilder(),
            $cache ?? new \database\cache\DatabaseCache(),
        );
    }
```


</details>

<a id="method-selectbyid"></a>

### `selectByID`

[Source line 68](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L68)

```php
final public function selectByID(?int $id, string $table = '', string $column = ''): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `?int $id` | The ID of the record to be selected. If null, the method returns without performing any operation. |
| `$table` | `string $table = ''` | Optional. The name of the table to query from. Defaults to an inferred table name if not provided. |
| `$column` | `string $column = ''` | Optional. The column name used to match the ID. Defaults to 'id' if not provided. |


Selects a record from the specified table by its ID and populates the object's properties
with the data from the selected row.

@param int|null $id The ID of the record to be selected. If null, the method returns without performing any operation.
@param string $table Optional. The name of the table to query from. Defaults to an inferred table name if not provided.
@param string $column Optional. The column name used to match the ID. Defaults to 'id' if not provided.

@return void
@throws ModelCreationException

State writes: `$this->model_source`, `$this->id_column`.

Explicit exceptions: `ModelCreationException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Selects a record from the specified table by its ID and populates the object's properties
     * with the data from the selected row.
     *
     * @param int|null $id The ID of the record to be selected. If null, the method returns without performing any operation.
     * @param string $table Optional. The name of the table to query from. Defaults to an inferred table name if not provided.
     * @param string $column Optional. The column name used to match the ID. Defaults to 'id' if not provided.
     *
     * @return void
     * @throws ModelCreationException
     */
    final public function selectByID(?int $id, string $table = '', string $column = ''): void
    {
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
    }
```


</details>

<a id="method-infertablename"></a>

### `inferTableName`

[Source line 94](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L94)

```php
public function inferTableName(): string
```


Infers the table name based on the class name of the current object.
If the class name is in snake_case, it will be used directly.
Otherwise, the class name will be converted from CamelCase to snake_case.

@return string The inferred table name in snake_case format.

Return expressions (including local callbacks): `$this->isSnakeCase($shortClass) ? $shortClass : $this->camelToSnake($shortClass)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Infers the table name based on the class name of the current object.
     * If the class name is in snake_case, it will be used directly.
     * Otherwise, the class name will be converted from CamelCase to snake_case.
     *
     * @return string The inferred table name in snake_case format.
     */
    public function inferTableName(): string
    {
        $fullClass = get_class($this);
        $exp = explode("\\", $fullClass);
        $shortClass = end($exp);
        return $this->isSnakeCase($shortClass) ? $shortClass : $this->camelToSnake($shortClass);
    }
```


</details>

<a id="method-loadwith"></a>

### `loadWith`

[Source line 109](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L109)

```php
public function loadWith(array $row): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$row` | `array $row` | The associative array of data used to load the related object. |


Loads a related object based on the specified configuration and data row.

@param array $row The associative array of data used to load the related object.
@return void

Delegates to `with()`, `loadRelationObject()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Loads a related object based on the specified configuration and data row.
     *
     * @param array $row The associative array of data used to load the related object.
     * @return void
     */
    public function loadWith(array $row): void
    {
        if (!($this instanceof IRelationWith)) return;

        $with = $this->with();
        if (empty($with['model']) || empty($with['column'])) return;

        $this->loadRelationObject($with, $row);
    }
```


</details>

<a id="method-loadbelongsto"></a>

### `loadBelongsTo`

[Source line 126](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L126)

```php
public function loadBelongsTo(array $row): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$row` | `array $row` | An associative array representing the data row used to load the related object. |


Loads a "Belongs To" relationship object for the current model.

@param array $row An associative array representing the data row used to load the related object.
@return void

Delegates to `belongsTo()`, `loadRelationObject()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Loads a "Belongs To" relationship object for the current model.
     *
     * @param array $row An associative array representing the data row used to load the related object.
     * @return void
     */
    public function loadBelongsTo(array $row): void
    {
        if (!($this instanceof IRelationBelongs)) return;

        $belongs = $this->belongsTo();
        if (empty($belongs['model']) || empty($belongs['column'])) return;

        $this->loadRelationObject($belongs, $row);
    }
```


</details>

<a id="method-loadhasmany"></a>

### `loadHasMany`

[Source line 144](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L144)

```php
public function loadHasMany(array $row): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$row` | `array $row` | The row of data representing the current model, containing values needed |


Loads and initializes "has many" relationship objects for the current model instance.

@param array $row The row of data representing the current model, containing values needed
                  to establish relationships.
@return void

State writes: `$this->ormRelationKeys[]`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Loads and initializes "has many" relationship objects for the current model instance.
     *
     * @param array $row The row of data representing the current model, containing values needed
     *                   to establish relationships.
     * @return void
     */
    public function loadHasMany(array $row): void
    {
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
    }
```


</details>

<a id="method-loadrelationobject"></a>

### `loadRelationObject`

[Source line 192](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L192)

```php
protected function loadRelationObject(array $relation, array $row): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$relation` | `array $relation` | An associative array defining the relationship, containing details such as the model class and column for foreign key lookup. |
| `$row` | `array $row` | The data row containing information necessary to resolve the relation, typically including the foreign key value. |


Loads and initializes a related object based on the provided relation and row data.

@param array $relation An associative array defining the relationship, containing details such as the model class and column for foreign key lookup.
@param array $row The data row containing information necessary to resolve the relation, typically including the foreign key value.
@return void

State writes: `$this->ormRelationKeys[]`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Loads and initializes a related object based on the provided relation and row data.
     *
     * @param array $relation An associative array defining the relationship, containing details such as the model class and column for foreign key lookup.
     * @param array $row The data row containing information necessary to resolve the relation, typically including the foreign key value.
     * @return void
     */
    protected function loadRelationObject(array $relation, array $row): void
    {
        $modelClass = ltrim($relation['model'], '\\');
        if (!is_subclass_of($modelClass, self::class)) throw new \InvalidArgumentException('Related classes must extend Model.');
        $shortName = $relation['as'] ?? (new ReflectionClass($modelClass))->getShortName();
        $this->ormRelationKeys[] = $shortName;
        $this->{$shortName} = $this->createRelationObject($relation, $row);
    }
```


</details>

<a id="method-createrelationobject"></a>

### `createRelationObject`

[Source line 208](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L208)

```php
protected function createRelationObject(array $relation, array $row = []): ?object
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$relation` | `array $relation` | An associative array detailing the relationship, including the model class and column for foreign key lookup. |
| `$row` | `array $row = []` | Optional associative array containing data for resolving the relation, typically with the foreign key value. |


Creates and returns a related object based on the provided relationship definition and optional row data.

@param array $relation An associative array detailing the relationship, including the model class and column for foreign key lookup.
@param array $row Optional associative array containing data for resolving the relation, typically with the foreign key value.
@return object|null The created related object if successful, or null if the related model class does not exist.

Return expressions (including local callbacks): `null`; `(new $modelClass($foreignValue))->useConnectionFrom($this)`; `$related->existsInDatabase() ? $related : null`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Creates and returns a related object based on the provided relationship definition and optional row data.
     *
     * @param array $relation An associative array detailing the relationship, including the model class and column for foreign key lookup.
     * @param array $row Optional associative array containing data for resolving the relation, typically with the foreign key value.
     * @return object|null The created related object if successful, or null if the related model class does not exist.
     */
    protected function createRelationObject(array $relation, array $row = []): ?object
    {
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
    }
```


</details>

<a id="method-selectall"></a>

### `selectAll`

[Source line 231](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L231)

```php
final protected function selectAll(string $table = ''): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table = ''` | The name of the table to select from. |


Retrieves all records from the specified table. If no table
is provided, it infers the table name from the class name.
This method does not populate any properties, as it is
intended for fetching data without direct assignment.

@param string $table The name of the table to select from.
@return array Returns the array of query result;

Return expressions (including local callbacks): `$this->table($table)->select()->get()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Retrieves all records from the specified table. If no table
     * is provided, it infers the table name from the class name.
     * This method does not populate any properties, as it is
     * intended for fetching data without direct assignment.
     *
     * @param string $table The name of the table to select from.
     * @return array Returns the array of query result;
     */
    final protected function selectAll(string $table = ''): array
    {
        $table = $table ?: ($this->model_source ?: $this->inferTableName());

        return $this->table($table)->select()->get();
    }
```


</details>

<a id="method-getparam"></a>

### `getParam`

[Source line 246](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L246)

```php
final public function getParam(string $key): mixed
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$key` | `string $key` | The name of the property to retrieve. |


Returns the value of the specified property if it exists in
the model; otherwise, it returns null. This method is useful
for accessing model properties dynamically.

@param string $key The name of the property to retrieve.
@return mixed The value of the property or null if it does not exist.

Return expressions (including local callbacks): `$property->isPublic() && $property->isInitialized($this) ? $this->{$key} : null`; `$this->dynamicData[$key] ?? null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Returns the value of the specified property if it exists in
     * the model; otherwise, it returns null. This method is useful
     * for accessing model properties dynamically.
     *
     * @param string $key The name of the property to retrieve.
     * @return mixed The value of the property or null if it does not exist.
     */
    final public function getParam(string $key): mixed
    {
        if (property_exists($this, $key)) {
            $property = new ReflectionProperty($this, $key);
            return $property->isPublic() && $property->isInitialized($this) ? $this->{$key} : null;
        }
        return $this->dynamicData[$key] ?? null;
    }
```


</details>

<a id="method-setmodelid"></a>

### `setModelId`

[Source line 256](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L256)

```php
public function setModelId(int $id): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


State writes: `$this->model_id`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setModelId(int $id): void
    {
        $this->model_id = $id;
    }
```


</details>

<a id="method-save"></a>

### `save`

[Source line 275](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L275)

```php
public function save(): bool
```


Saves the current state of the model to the database by updating the record
associated with the model's identifier column.

The method converts the model's properties into an array, applies necessary
transformations (such as setting an updated timestamp, if applicable), and
removes blacklisted parameters from the update data. It then performs an
update operation on the corresponding database table.

@return bool True if the update operation was successful, false otherwise.
@throws ModelCRUDException

State writes: `$this->model_source`, `$this->id_column`, `$this->ormLastChanges`.

Return expressions (including local callbacks): `false`; `$result`.

Explicit exceptions: `\LogicException`, `ModelCRUDException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Saves the current state of the model to the database by updating the record
     * associated with the model's identifier column.
     *
     * The method converts the model's properties into an array, applies necessary
     * transformations (such as setting an updated timestamp, if applicable), and
     * removes blacklisted parameters from the update data. It then performs an
     * update operation on the corresponding database table.
     *
     * @return bool True if the update operation was successful, false otherwise.
     * @throws ModelCRUDException
     */

    public function save(): bool
    {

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
    }
```


</details>

<a id="method-savemodel"></a>

### `saveModel`

[Source line 312](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L312)

```php
public function saveModel(): int|null
```


Saves the current model to the database by converting it to an array,
removing blacklisted parameters, and inserting it into the specified table.

@return bool True if the model was successfully saved, false otherwise.
@throws ModelCRUDException

State writes: `$this->model_source`, `$this->id_column`, `$this->model_id`, `$this->ormLastChanges`.

Return expressions (including local callbacks): `$id`.

Explicit exceptions: `ModelCRUDException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Saves the current model to the database by converting it to an array,
     * removing blacklisted parameters, and inserting it into the specified table.
     *
     * @return bool True if the model was successfully saved, false otherwise.
     * @throws ModelCRUDException
     */
    public function saveModel(): int|null
    {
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
    }
```


</details>

<a id="method-deletemodel"></a>

### `deleteModel`

[Source line 338](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L338)

```php
public function deleteModel(): bool
```


Deletes the current model from the data source (database) based on the defined identifier column and its value.
The identifier column is determined by $id_column, defaulting to "id" if not set.

@return bool True if the model was successfully deleted, false otherwise.
@throws ModelCRUDException

State writes: `$this->id_column`, `$this->model_source`, `$this->model_id`.

Return expressions (including local callbacks): `$deleted`.

Explicit exceptions: `\LogicException`, `ModelCRUDException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Deletes the current model from the data source (database) based on the defined identifier column and its value.
     * The identifier column is determined by $id_column, defaulting to "id" if not set.
     *
     * @return bool True if the model was successfully deleted, false otherwise.
     * @throws ModelCRUDException
     */
    public function deleteModel(): bool
    {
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
    }
```


</details>

<a id="method-find"></a>

### `find`

[Source line 362](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L362)

```php
public function find(string $column, mixed $value, ?string $source = null): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$column` | `string $column` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$value` | `mixed $value` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$source` | `?string $source = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


@throws ModelCRUDException

Return expressions (including local callbacks): `$this->table($source)->select()->where([$column => $value])->get()`.

Explicit exceptions: `ModelCRUDException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @throws ModelCRUDException
     */
    public function find(string $column, mixed $value, ?string $source = null): array
    {
        $source ??= $this->model_source ?: $this->inferTableName();

        try {
            return $this->table($source)->select()->where([$column => $value])->get();
        } catch (Throwable $e) {
            throw new ModelCRUDException($e);
        }
    }
```


</details>

<a id="method-paramblacklist"></a>

### `paramBlackList`

[Source line 380](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L380)

```php
public function paramBlackList(string $key): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$key` | `string $key` | The key to be added to the parameter blacklist. |


Adds a given key to the blacklist of parameters.

@param string $key The key to be added to the parameter blacklist.
@return void

State writes: `$this->paramBlackList[]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Adds a given key to the blacklist of parameters.
     *
     * @param string $key The key to be added to the parameter blacklist.
     * @return void
     */
    public function paramBlackList(string $key): void
    {
        $this->paramBlackList[] = $key;
    }
```


</details>

<a id="method-cameltosnake"></a>

### `camelToSnake`

[Source line 392](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L392)

```php
protected function camelToSnake(string $input): string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$input` | `string $input` | string for conversion |


Converts a given string to snake case.

@param string $input string for conversion
@return string

Return expressions (including local callbacks): `$input`; `strtolower($snake)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Converts a given string to snake case.
     *
     * @param string $input string for conversion
     * @return string
     */
    protected function camelToSnake(string $input): string
    {
        if ($this->isSnakeCase($input)) {
            return $input;
        }

        $snake = preg_replace('/(?<!^)[A-Z]/', '_$0', $input);
        return strtolower($snake);
    }
```


</details>

<a id="method-issnakecase"></a>

### `isSnakeCase`

[Source line 408](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L408)

```php
private function isSnakeCase(string $input): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$input` | `string $input` | * @return bool |


Helper function to determine if classname is snake cased
@param string $input
@return bool

Return expressions (including local callbacks): `(bool)preg_match('/^[a-z0-9]+(?:_[a-z0-9]+)*$/', $input)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Helper function to determine if classname is snake cased
     * @param string $input
     * @return bool
     */
    private function isSnakeCase(string $input): bool
    {
        return (bool)preg_match('/^[a-z0-9]+(?:_[a-z0-9]+)*$/', $input);
    }
```


</details>

<a id="method-fromarray"></a>

### `fromArray`

[Source line 415](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L415)

```php
public function fromArray(array $data): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Legacy trusted-data assignment. Use fill() for request input.

Delegates to `assignAttribute()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Legacy trusted-data assignment. Use fill() for request input. */
    public function fromArray(array $data): void
    {
        foreach ($data as $key => $value) $this->assignAttribute((string) $key, $value);
    }
```


</details>

<a id="method-fill"></a>

### `fill`

[Source line 421](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L421)

```php
public function fill(array $data): static
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Only explicitly allowlisted attributes may be filled from untrusted data.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Only explicitly allowlisted attributes may be filled from untrusted data. */
    public function fill(array $data): static
    {
        $allowed = array_flip($this->fillableAttributes());
        foreach ($data as $key => $value) {
            if (isset($allowed[$key]) && !in_array($key, ['model_source', 'id_column', 'tables', 'dynamicData'], true)) {
                $this->assignAttribute((string) $key, $value);
            }
        }
        return $this;
    }
```


</details>

<a id="method-fillableattributes"></a>

### `fillableAttributes`

[Source line 432](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L432)

```php
protected function fillableAttributes(): array
```


Return expressions (including local callbacks): `[]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
protected function fillableAttributes(): array { return []; }
```


</details>

<a id="method-hiddenattributes"></a>

### `hiddenAttributes`

[Source line 433](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L433)

```php
protected function hiddenAttributes(): array
```


Return expressions (including local callbacks): `[]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
protected function hiddenAttributes(): array { return []; }
```


</details>

<a id="method-attributecasts"></a>

### `attributeCasts`

[Source line 434](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L434)

```php
protected function attributeCasts(): array
```


Return expressions (including local callbacks): `[]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
protected function attributeCasts(): array { return []; }
```


</details>

<a id="method-writableattributes"></a>

### `writableAttributes`

[Source line 436](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L436)

```php
protected function writableAttributes(): ?array
```


null preserves the legacy blacklist-based persistence contract.

Return expressions (including local callbacks): `null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** null preserves the legacy blacklist-based persistence contract. */
    protected function writableAttributes(): ?array { return null; }
```


</details>

<a id="method-assignattribute"></a>

### `assignAttribute`

[Source line 438](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L438)

```php
private function assignAttribute(string $key, mixed $value): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$key` | `string $key` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$value` | `mixed $value` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->dynamicData[$key]`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function assignAttribute(string $key, mixed $value): void
    {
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
    }
```


</details>

<a id="method-hydraterow"></a>

### `hydrateRow`

[Source line 464](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L464)

```php
public function hydrateRow(array $row, ?string $table = null, ?string $key = null): static
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$row` | `array $row` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$table` | `?string $table = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$key` | `?string $key = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Hydrate an already fetched row without executing a constructor lookup.

State writes: `$this->ormLoadedKeys`, `$this->model_source`, `$this->id_column`, `$this->model_id`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Hydrate an already fetched row without executing a constructor lookup. */
    public function hydrateRow(array $row, ?string $table = null, ?string $key = null): static
    {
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
    }
```


</details>

<a id="method-clearloadedattributes"></a>

### `clearLoadedAttributes`

[Source line 485](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L485)

```php
private function clearLoadedAttributes(): void
```


State writes: `$this->dynamicData`, `$this->model_id`, `$this->ormOriginal`, `$this->ormRelationKeys`, `$this->ormLastChanges`, `$this->ormMissingAttributes`, `$this->ormLoadedKeys`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function clearLoadedAttributes(): void
    {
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
    }
```


</details>

<a id="method-persistenceattributes"></a>

### `persistenceAttributes`

[Source line 508](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L508)

```php
private function persistenceAttributes(): array
```


Return expressions (including local callbacks): `$attributes`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function persistenceAttributes(): array
    {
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
    }
```


</details>

<a id="method-newquery"></a>

### `newQuery`

[Source line 525](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L525)

```php
public function newQuery(): static
```


Start an independent SELECT using this model's configured table and connection.

Return expressions (including local callbacks): `$query`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Start an independent SELECT using this model's configured table and connection. */
    public function newQuery(): static
    {
        $query = clone $this;
        $query->useConnectionFrom($this);
        $query->clearLoadedAttributes();
        $query->table($this->model_source ?: $this->inferTableName())->select();
        return $query;
    }
```


</details>

<a id="method-getmodels"></a>

### `getModels`

[Source line 535](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L535)

```php
public function getModels(?int $limit = null, ?int $offset = null): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$limit` | `?int $limit = null` | Maximum result count; query pagination rejects negative values. |
| `$offset` | `?int $offset = null` | Skipped row count; SQL offset is emitted only when a limit is set. |


Hydrated results from the current fluent query; legacy get() still returns rows.

Return expressions (including local callbacks): `array_map(function (array $row) use ($table, $key) { $model = clone $this`; `$model->hydrateRow($row, $table, $key)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Hydrated results from the current fluent query; legacy get() still returns rows. */
    public function getModels(?int $limit = null, ?int $offset = null): array
    {
        $table = $this->queryTable() ?: ($this->model_source ?: $this->inferTableName());
        $key = $this->id_column ?: 'id';
        return array_map(function (array $row) use ($table, $key) {
            $model = clone $this;
            $model->useConnectionFrom($this);
            return $model->hydrateRow($row, $table, $key);
        }, $this->get($limit, $offset));
    }
```


</details>

<a id="method-firstmodel"></a>

### `firstModel`

[Source line 546](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L546)

```php
public function firstModel(): ?static
```


Return expressions (including local callbacks): `$this->getModels(1)[0] ?? null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function firstModel(): ?static { return $this->getModels(1)[0] ?? null; }
```


</details>

<a id="method-firstmodelorfail"></a>

### `firstModelOrFail`

[Source line 547](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L547)

```php
public function firstModelOrFail(): static
```


Return expressions (including local callbacks): `$this->firstModel() ?? throw new \OutOfBoundsException('Model record not found.')`.

Explicit exceptions: `\OutOfBoundsException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function firstModelOrFail(): static
    {
        return $this->firstModel() ?? throw new \OutOfBoundsException('Model record not found.');
    }
```


</details>

<a id="method-syncoriginal"></a>

### `syncOriginal`

[Source line 552](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L552)

```php
public function syncOriginal(): static
```


State writes: `$this->ormOriginal`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function syncOriginal(): static { $this->ormOriginal = $this->persistenceAttributes(); return $this; }
```


</details>

<a id="method-getdirty"></a>

### `getDirty`

[Source line 553](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L553)

```php
public function getDirty(): array
```


Return expressions (including local callbacks): `array_filter($this->persistenceAttributes(), fn($value, $key) => !array_key_exists($key, $this->ormOriginal) || $this->ormOriginal[$key] !== $value, ARRAY_FILTER_USE_BOTH)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getDirty(): array
    {
        return array_filter($this->persistenceAttributes(), fn($value, $key) =>
            !array_key_exists($key, $this->ormOriginal) || $this->ormOriginal[$key] !== $value, ARRAY_FILTER_USE_BOTH);
    }
```


</details>

<a id="method-isdirty"></a>

### `isDirty`

[Source line 558](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L558)

```php
public function isDirty(?string $attribute = null): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$attribute` | `?string $attribute = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$attribute === null ? $dirty !== [] : array_key_exists($attribute, $dirty)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function isDirty(?string $attribute = null): bool
    {
        $dirty = $this->getDirty();
        return $attribute === null ? $dirty !== [] : array_key_exists($attribute, $dirty);
    }
```


</details>

<a id="method-getchanges"></a>

### `getChanges`

[Source line 563](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L563)

```php
public function getChanges(): array
```


Return expressions (including local callbacks): `$this->ormLastChanges`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getChanges(): array { return $this->ormLastChanges; }
```


</details>

<a id="method-existsindatabase"></a>

### `existsInDatabase`

[Source line 564](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L564)

```php
public function existsInDatabase(): bool
```


Return expressions (including local callbacks): `$this->model_id !== null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function existsInDatabase(): bool { return $this->model_id !== null; }
```


</details>

<a id="method-getkey"></a>

### `getKey`

[Source line 565](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L565)

```php
public function getKey(): ?int
```


Return expressions (including local callbacks): `$this->model_id`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getKey(): ?int { return $this->model_id; }
```


</details>

<a id="method-toarray"></a>

### `toArray`

[Source line 566](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L566)

```php
public function toArray(): array
```


Return expressions (including local callbacks): `array_diff_key($this->__toArray(), array_flip(['tables', 'model_source', 'id_column', ...$this->hiddenAttributes()]))`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function toArray(): array
    {
        return array_diff_key($this->__toArray(), array_flip(['tables', 'model_source', 'id_column', ...$this->hiddenAttributes()]));
    }
```


</details>

<a id="method-jsonserialize"></a>

### `jsonSerialize`

[Source line 570](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L570)

```php
public function jsonSerialize(): array
```


Return expressions (including local callbacks): `$this->toArray()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function jsonSerialize(): array { return $this->toArray(); }
```


</details>

<a id="method-__tostring"></a>

### `__toString`

[Source line 578](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L578)

```php
public function __toString(): string
```


Generates a string representation of the object by creating a JSON-encoded
string of its public properties and their values.

@return string A JSON-formatted string representing the public properties of the object.

Return expressions (including local callbacks): `json_encode($this->toArray(), JSON_THROW_ON_ERROR | JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Generates a string representation of the object by creating a JSON-encoded
     * string of its public properties and their values.
     *
     * @return string A JSON-formatted string representing the public properties of the object.
     */
    public function __toString(): string
    {
        return json_encode($this->toArray(), JSON_THROW_ON_ERROR | JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES);
    }
```


</details>

<a id="method-__toarray"></a>

### `__toArray`

[Source line 590](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L590)

```php
public function __toArray(): array
```


Converts the object's public properties into an associative array.
Only includes properties that are publicly accessible.

@return array Returns an associative array of the object's public properties.

Return expressions (including local callbacks): `$result`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Converts the object's public properties into an associative array.
     * Only includes properties that are publicly accessible.
     *
     * @return array Returns an associative array of the object's public properties.
     */
    public function __toArray(): array
    {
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
    }
```


</details>

<a id="method-__isset"></a>

### `__isset`

[Source line 623](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L623)

```php
public function __isset(string $name): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Name of the property to retrieve. |


Retrieves the value of a requested property.
Checks for both declared properties and dynamic data.

@param string $name Name of the property to retrieve.
@return mixed Returns the value of the property if it exists, or null if not found.

Return expressions (including local callbacks): `$property->isPublic() && $property->isInitialized($this) && $this->{$name} !== null`; `isset($this->dynamicData[$name])`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Retrieves the value of a requested property.
     * Checks for both declared properties and dynamic data.
     *
     * @param string $name Name of the property to retrieve.
     * @return mixed Returns the value of the property if it exists, or null if not found.
     */
    public function __isset(string $name): bool
    {
        if (property_exists($this, $name)) {
            $property = new ReflectionProperty($this, $name);
            return $property->isPublic() && $property->isInitialized($this) && $this->{$name} !== null;
        }
        return isset($this->dynamicData[$name]);
    }
```


</details>

<a id="method-__get"></a>

### `__get`

[Source line 632](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L632)

```php
public function &__get(string $name): mixed
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


State writes: `$this->ormRelationKeys[]`, `$this->dynamicData[$name]`, `$this->ormMissingAttributes[$name]`.

Return expressions (including local callbacks): `$this->dynamicData[$name]`.

Explicit exceptions: `\LogicException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function &__get(string $name): mixed
    {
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
    }
```


</details>

<a id="method-__set"></a>

### `__set`

[Source line 675](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/Model.php#L675)

```php
public function __set(string $name, mixed $value): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | The name of the property to set. |
| `$value` | `mixed $value` | The value to assign to the property. |


Dynamically sets a value to a property.
Updates an existing property if it exists, otherwise adds it to dynamic data.

@param string $name The name of the property to set.
@param mixed $value The value to assign to the property.

@return void

Delegates to `assignAttribute()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Dynamically sets a value to a property.
     * Updates an existing property if it exists, otherwise adds it to dynamic data.
     *
     * @param string $name The name of the property to set.
     * @param mixed $value The value to assign to the property.
     *
     * @return void
     */
    public function __set(string $name, mixed $value): void
    {
        $this->assignAttribute($name, $value);
    }
```


</details>

## Related types

- [database\DatabaseManager](Internals-Database-DatabaseManager)

- [database\cache\DatabaseCache](Internals-Database-Cache-DatabaseCache)

- [database\interface\ICache](Internals-Database-Interface-ICache)

- [database\interface\IProvider](Internals-Database-Interface-IProvider)

- [database\provider\DatabaseProvider](Internals-Database-Provider-DatabaseProvider)

- [database\query\BoundValue](Internals-Database-Query-BoundValue)

- [database\query\QueryBuilder](Internals-Database-Query-QueryBuilder)

- [database\query\SqlExpression](Internals-Database-Query-SqlExpression)

- [model\exceptions\ModelCRUDException](Internals-Model-Exceptions-ModelCRUDException)

- [model\exceptions\ModelCreationException](Internals-Model-Exceptions-ModelCreationException)

- [model\interfaces\IRelationBelongs](Internals-Model-Interfaces-IRelationBelongs)

- [model\interfaces\IRelationHasMany](Internals-Model-Interfaces-IRelationHasMany)

- [model\interfaces\IRelationWith](Internals-Model-Interfaces-IRelationWith)
