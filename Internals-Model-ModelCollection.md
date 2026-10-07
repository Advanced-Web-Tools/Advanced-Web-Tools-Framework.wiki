# model\ModelCollection

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Models) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/model/ModelCollection.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/ModelCollection.php) · Snapshot `8411f4287706`.

Models add hydration, persistence, relations, casts and attribute controls to DatabaseManager. Collections hydrate already fetched rows and provide iteration/counting.

## Imports and dependencies

```php
use database\DatabaseManager;
use object\ObjectCollection;
```


## ModelCollection

### Declaration and architectural role

```php
abstract class ModelCollection extends DatabaseManager implements \IteratorAggregate, \Countable
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $model | `private string $model;` | Used by `__construct()`, `createModel()`. |
| $obCollection | `public ObjectCollection $obCollection;` | Used by `__construct()`, `getIterator()`, `count()`. |
| $collectionTable | `private string $collectionTable = '';` | Used by `__construct()`, `createModel()`. |
| Constructor-promoted | `public function __construct(string $table = "")` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(string $table = "")` |
| [getModel](#method-getmodel) | `abstract public function getModel(): string` |
| [createModel](#method-createmodel) | `protected function createModel(?array $data = null): Model` |
| [getIterator](#method-getiterator) | `public function getIterator(): \Traversable` |
| [count](#method-count) | `public function count(): int` |
| [getTable](#method-gettable) | `protected function getTable(): string` |

<a id="method-__construct"></a>

### `__construct`

[Source line 13](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/ModelCollection.php#L13)

```php
public function __construct(string $table = "")
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$table` | `string $table = ""` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->model`, `$this->collectionTable`, `$this->obCollection`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(string $table = "")
    {
        parent::__construct();

        $this->model = $this->getModel();
        if (!is_subclass_of($this->model, Model::class)) throw new \InvalidArgumentException('Collection model must extend Model.');
        if ($table === "") {
            $table = $this->getTable();
        }

        $this->collectionTable = $table;
        $results = $this->table($table)->select()->get();

        $this->obCollection = new ObjectCollection();
        $key = $this->createModel()->id_column ?? 'id';
        $this->obCollection->setKey($key)->setStrictType(Model::class);

        foreach ($results as $result) {
            $model = $this->createModel($result);
            $model->model_source = $table;
            $this->obCollection->add($model);
        }

        $this->obCollection->sortByKey();

    }
```


</details>

<a id="method-getmodel"></a>

### `getModel`

[Source line 40](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/ModelCollection.php#L40)

```php
abstract public function getModel(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-createmodel"></a>

### `createModel`

[Source line 42](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/ModelCollection.php#L42)

```php
protected function createModel(?array $data = null): Model
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `?array $data = null` | Input data array or payload; see allowed fields and validation guards below. |


Return expressions (including local callbacks): `$model`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
protected function createModel(?array $data = null): Model
    {
        $model = (new $this->model(null))->useConnectionFrom($this);
        if ($data !== null) $model->hydrateRow($data, $this->collectionTable, $model->id_column ?? 'id');
        return $model;
    }
```


</details>

<a id="method-getiterator"></a>

### `getIterator`

[Source line 50](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/ModelCollection.php#L50)

```php
public function getIterator(): \Traversable
```


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getIterator(): \Traversable { yield from $this->obCollection->toArray(); }
```


</details>

<a id="method-count"></a>

### `count`

[Source line 51](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/ModelCollection.php#L51)

```php
public function count(): int
```


Return expressions (including local callbacks): `count($this->obCollection->toArray())`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function count(): int { return count($this->obCollection->toArray()); }
```


</details>

<a id="method-gettable"></a>

### `getTable`

[Source line 53](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/ModelCollection.php#L53)

```php
protected function getTable(): string
```


Return expressions (including local callbacks): `$model->inferTableName()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
protected function getTable(): string
    {
        $model = $this->createModel();

        return $model->inferTableName();
    }
```


</details>

## Related types

- [database\DatabaseManager](Internals-Database-DatabaseManager)

- [object\ObjectCollection](Internals-Object-ObjectCollection)
