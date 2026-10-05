# `model\ModelCollection`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Models guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models)

## Purpose

Eagerly loads a table into typed model objects and exposes iteration/counting through ObjectCollection.

## How it works

Model extends DatabaseManager. fill uses an allowlist; hydrateRow/fromArray serve trusted data. Casts, output hiding, writable attributes, original-state snapshots, and eager relationship definitions govern different stages. ModelCollection loads eagerly.

## Declaration and source

Source: [awt_src/classes/model/ModelCollection.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/model/ModelCollection.php) (declaration near line 8).

```php
abstract class ModelCollection extends DatabaseManager implements \IteratorAggregate, \Countable
```

Related contracts and collaborators (including the parent reference where available):

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`object\ObjectCollection`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectCollection)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$model`

```php
private string $model;
```

Used by `__construct()`, `createModel()`. These operations describe how the state is initialized, read, or changed.

### `$obCollection`

```php
public ObjectCollection $obCollection;
```

Used by `__construct()`, `getIterator()`, `count()`. These operations describe how the state is initialized, read, or changed.

### `$collectionTable`

```php
private string $collectionTable = '';
```

Declared default: `''`.

Used by `__construct()`, `createModel()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $table = "")
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $table = ""` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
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
```

</details>

### `getModel()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
abstract public function getModel(): string
```

Return contract: `string`.

### `createModel()`

Runs the createModel operation. Uses `model()`.

```php
protected function createModel(?array $data = null): Model
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?array $data = null` | See signature for accepted type and optional default. |

Return contract: `Model`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$model = (new $this->model(null))->useConnectionFrom($this);
        if ($data !== null) $model->hydrateRow($data, $this->collectionTable, $model->id_column ?? 'id');
        return $model;
```

</details>

### `getIterator()`

Runs the getIterator operation.

```php
public function getIterator(): \Traversable
```

Return contract: `\Traversable`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
yield from $this->obCollection->toArray();
```

</details>

### `count()`

Returns `count($this->obCollection->toArray())`.

```php
public function count(): int
```

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return count($this->obCollection->toArray());
```

</details>

### `getTable()`

Runs the getTable operation. Uses `createModel()`.

```php
protected function getTable(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$model = $this->createModel();

        return $model->inferTableName();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace model;

use database\DatabaseManager;
use object\ObjectCollection;

// The caller supplies an initialized ModelCollection implementation/instance.
function inspectModelCollection(\model\ModelCollection $component): mixed
{
    return $component->getModel();
}
```

For a complete feature workflow, see [Models guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Database-And-Models).
