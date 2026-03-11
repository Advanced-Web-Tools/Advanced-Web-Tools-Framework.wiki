# AWT Model Layer — Technical Reference

> **Applies to:** AWT Framework · Data Model Layer · v1.0
> **Namespace(s):** `model`, `model\interfaces`
> **Last updated:** 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
   - 2.1 [Design Principles](#21-design-principles)
   - 2.2 [Class Hierarchy](#22-class-hierarchy)
   - 2.3 [Component Map](#23-component-map)
3. [Data Model — `Model`](#3-data-model--model)
   - 3.1 [Class: `Model`](#31-class-model)
4. [Collection Layer — `ModelCollection`](#4-collection-layer--modelcollection)
   - 4.1 [Class: `ModelCollection`](#41-class-modelcollection)
5. [Relation Interfaces](#5-relation-interfaces)
   - 5.1 [Interface: `IRelationWith`](#51-interface-irelationwith)
   - 5.2 [Interface: `IRelationBelongs`](#52-interface-irelationbelongs)
   - 5.3 [Interface: `IRelationHasMany`](#53-interface-irelationhasmany)
6. [Relation Loading Lifecycle](#6-relation-loading-lifecycle)
   - 6.1 [Phase 1: `loadWith()`](#61-phase-1-loadwith)
   - 6.2 [Phase 2: `loadBelongsTo()`](#62-phase-2-loadbelongsto)
   - 6.3 [Phase 3: `loadHasMany()`](#63-phase-3-loadhasmany)
   - 6.4 [Full Lifecycle Trace](#64-full-lifecycle-trace)
7. [Error Handling](#7-error-handling)
8. [Known Limitations](#8-known-limitations)
9. [Usage Guide](#9-usage-guide)
   - 9.1 [Defining a Simple Model](#91-defining-a-simple-model)
   - 9.2 [Adding Relations](#92-adding-relations)
   - 9.3 [Defining a Collection](#93-defining-a-collection)
   - 9.4 [CRUD Operations](#94-crud-operations)
   - 9.5 [Choosing Between `IRelationWith` and `IRelationBelongs`](#95-choosing-between-irelationwith-and-irelationbelongs)
10. [Glossary](#10-glossary)

---

## 1. Overview

The AWT Model Layer provides the base infrastructure for mapping database rows to PHP objects, persisting changes back to the database, and resolving related models through a lightweight relation system. It eliminates the need for concrete model classes to write any query logic by delegating all SQL construction to the underlying `DatabaseManager`.

A concrete model class extends `Model`, declares its database columns as public properties, and optionally implements one or more relation interfaces. Loading a model by ID, persisting changes, and navigating to related objects are all handled by the base class with no further boilerplate. The `ModelCollection` counterpart bulk-loads every row from a table into a typed, sortable `ObjectCollection` in a single constructor call.

The layer's core responsibilities are: loading a single record by primary or alternate key (`selectByID`); persisting changes to an existing row (`save`) or inserting a new one (`saveModel`); deleting a row (`deleteModel`); resolving single-object relations (`IRelationWith`, `IRelationBelongs`) and one-to-many relations (`IRelationHasMany`) during load; and hydrating an entire table into a collection of typed model objects (`ModelCollection`).

---

## 2. Architecture

### 2.1 Design Principles

| **Principle** | **How It Is Applied** |
|---|---|
| Single Responsibility | `Model` handles only a single row's state and persistence. `ModelCollection` handles only bulk hydration of a table into an `ObjectCollection`. Relation resolution is split across three discrete interfaces so each concerns exactly one cardinality pattern. |
| Open/Closed | Concrete models extend `Model` without modifying it. Relation behaviour is added by implementing `IRelationWith`, `IRelationBelongs`, or `IRelationHasMany`, not by altering `Model::selectByID()`. |
| Liskov Substitution | `ModelCollection::createModel()` enforces that every instantiated object is a subclass of `Model` via `instanceof` check, calling `die()` if the contract is violated. `ObjectCollection::setStrictType(Model::class)` enforces the same constraint at the collection level. |
| Interface Segregation | Relation behaviour is separated into three narrow interfaces (`IRelationWith`, `IRelationBelongs`, `IRelationHasMany`) rather than a single bloated relation interface. A model only implements the interface that matches its actual relation type. |
| Dependency Inversion | `Model::loadRelationObject()` and `Model::loadHasMany()` construct related objects through `ObjectFactory`, not with `new ClassName()` directly, decoupling relation loading from concrete class instantiation. |

### 2.2 Class Hierarchy

```
DatabaseManager  (base query layer — external)
├── Model  (abstract, base data model)
└── ModelCollection  (abstract, bulk collection loader)

model\interfaces
├── IRelationWith  (interface, single-object eager relation)
├── IRelationBelongs  (interface, single-object belongs-to relation)
└── IRelationHasMany  (interface, one-to-many relation)

ObjectFactory  (external, object instantiation utility)
ObjectCollection  (external, typed sortable collection)
```

### 2.3 Component Map

```
┌─────────────────────────────────┐
│  Concrete Model Class           │
│  extends Model                  │
│  implements IRelationWith?      │
│          IRelationBelongs?      │
│          IRelationHasMany?      │
└────────────────┬────────────────┘
                 │ extends
                 ▼
┌─────────────────────────────────┐
│  Model  (abstract)              │
│  + selectByID($id)              │
│  + save() / saveModel()         │
│  + deleteModel()                │
│  + loadWith($row)               │
│  + loadBelongsTo($row)          │
│  + loadHasMany($row)            │
│  + loadRelationObject(...)      │
│  + createRelationObject(...)    │
└────────┬─────────────┬──────────┘
         │ extends     │ uses
         ▼             ▼
┌────────────────┐  ┌──────────────────────────────┐
│DatabaseManager │  │  ObjectFactory               │
│+ table()       │  │  setClassName($class)         │
│+ select()      │  │  setMethodCalls(['selectByID'])│
│+ where()       │  │  setConstructorArgs([$id])    │
│+ get()         │  │  create() → Model instance   │
│+ update()      │  └──────────────┬───────────────┘
│+ insert()      │                 │ create()
│+ delete()      │                 ▼
└────────────────┘  ┌──────────────────────────────┐
                    │  Related Model Instance       │
                    │  (resolved and assigned to    │
                    │   $this->{$shortName})        │
                    └──────────────────────────────┘

┌─────────────────────────────────┐
│  Concrete ModelCollection Class │
│  extends ModelCollection        │
│  implements getModel(): string  │
└────────────────┬────────────────┘
                 │ extends
                 ▼
┌─────────────────────────────────┐
│  ModelCollection  (abstract)    │
│  + __construct($table)          │
│  + createModel($data) → Model   │
│  + getTable() → string          │
│  + getModel(): string (abstract)│
└────────┬─────────────┬──────────┘
         │ extends     │ populates
         ▼             ▼
┌────────────────┐  ┌──────────────────────────────┐
│DatabaseManager │  │  ObjectCollection            │
│+ table()       │  │  setKey("id")                │
│+ select()      │  │  setStrictType(Model::class) │
│+ where()       │  │  add($model)                 │
│+ get()         │  │  sortByKey()                 │
└────────────────┘  └──────────────────────────────┘
```

---

## 3. Data Model — `Model`

### 3.1 Class: `Model`

**File:** `Model.php`
**Namespace:** `model`

`Model` is the abstract base class for every database-backed entity in AWT. It wraps a single database row's lifecycle: loading by ID, reading and writing properties, persisting changes, and resolving related model objects at load time. It does not manage collections of records, does not implement caching, and does not define any schema. All SQL execution is delegated to `DatabaseManager`.

**Properties**

| **Property** | **Type** | **Description** |
|---|---|---|
| `$model_source` | `?string` | The table name this model was loaded from. Set by `selectByID()`, `saveModel()`, and `deleteModel()` when not already present. Null until the model has been loaded or saved. |
| `$model_id` | `?int` | The primary key value of the loaded row. Set by `selectByID()` and `setModelId()`. Used by `save()`, `deleteModel()`, and relation loaders. |
| `$id_column` | `?string` | The column name used as the primary key. Defaults to `"id"` when not set explicitly. |
| `$dynamicData` | `array` | Stores properties set at runtime that are not declared on the class. Accessed and written through `__get()` and `__set()`. |
| `$paramBlackList` | `array` | Column names excluded from `save()` and `saveModel()` serialisation. Pre-seeded with `"tables"`, `"model_source"`, and `"id_column"`. Extended via `paramBlackList(string $key)`. |

**Methods**

| **Method** | **Visibility** | **Returns** | **Description** |
|---|---|---|---|
| `selectByID(?int $id, string $table, string $column)` | `public final` | `void` | Queries the given table (inferred if omitted) for a row where `$column` equals `$id`. Assigns every returned column as a property, sets `$model_source`, `$id_column`, and `$model_id`, then calls `loadWith()`, `loadBelongsTo()`, and `loadHasMany()`. Returns silently if `$id` is null or the result is empty. |
| `inferTableName()` | `public` | `string` | Derives the database table name from the concrete class's short name. Returns the name unchanged if it is already snake_case; otherwise converts CamelCase to snake_case using `camelToSnake()`. |
| `selectAll(string $table)` | `protected final` | `array` | Returns all rows from the given table (or the inferred table if omitted) as a raw array. Does not populate any properties on the calling instance. |
| `getParam(string $key)` | `public final` | `mixed` | Returns `$this->{$key}` if set, or null. Provides a safe dynamic property accessor that does not trigger `__get()`. |
| `setModelId(int $id)` | `public` | `void` | Directly assigns `$model_id`. Used by `ModelCollection::createModel()` after hydrating a row from a bulk query. |
| `save()` | `public` | `bool` | Serialises the model's public properties via `__toArray()`, strips blacklisted keys, optionally appends `updated_on => DEFAULT` if the column exists, and executes an UPDATE on `$model_source` scoped to `$id_column = $model_id`. Returns true on success. |
| `saveModel()` | `public` | `int\|null` | Serialises the model via `__toArray()`, strips blacklisted keys, infers `$model_source` if null, and executes an INSERT. Returns the new auto-increment ID, or null on failure. |
| `deleteModel()` | `public` | `bool` | Deletes the row identified by `$id_column = $model_id`. Infers both `$id_column` and `$model_source` if not set. Returns true on success. |
| `find(string $column, mixed $value, ?string $source)` | `public` | `array` | Queries `$source` (or `$model_source` if null) for all rows where `$column` equals `$value`. Returns a raw array of result rows. Used internally by `loadHasMany()`. |
| `loadWith(array $row)` | `public` | `void` | Checks whether the model implements `IRelationWith`. If so, reads the `with()` config and delegates to `loadRelationObject()`. No-ops when the interface is not implemented or the config is incomplete. |
| `loadBelongsTo(array $row)` | `public` | `void` | Checks whether the model implements `IRelationBelongs`. If so, reads the `belongsTo()` config and delegates to `loadRelationObject()`. No-ops when the interface is not implemented or the config is incomplete. |
| `loadHasMany(array $row)` | `public` | `void` | Checks whether the model implements `IRelationHasMany`. If so, reads the `hasMany()` config, iterates over every model class in `hasMany['model']`, queries rows via `find()`, constructs each related model through `ObjectFactory`, and appends them to `$this->{$shortName}` as an array. Supports an `'as'` alias key to override the property name. |
| `loadRelationObject(array $relation, array $row)` | `protected` | `void` | Resolves and assigns a single related model object to `$this->{$shortName}`. Constructs the object via `ObjectFactory`, calling `selectByID()` on it unless `inConstructor` is true, in which case the foreign key value is passed as a constructor argument. Supports an `'as'` alias key. |
| `createRelationObject(array $relation, array $row)` | `protected` | `?object` | Same resolution logic as `loadRelationObject()` but returns the created object instead of assigning it. Returns null if the model class does not exist. Called lazily by `__get()` for `IRelationWith` relations. |
| `paramBlackList(string $key)` | `public` | `void` | Appends `$key` to `$paramBlackList`, preventing that property from being included in `save()` or `saveModel()` serialisation. |
| `fromArray(array $data)` | `public` | `void` | Assigns each key-value pair in `$data` directly as a property on the model. Used by `ModelCollection::createModel()` to hydrate from a raw query result. |
| `__toArray()` | `public` | `array` | Returns an associative array of all public properties using reflection, merged with `$dynamicData`. The `dynamicData` key itself is excluded from the result. |
| `__toString()` | `public` | `string` | Returns a pretty-printed JSON encoding of `__toArray()`. Slashes are not escaped. |
| `__get(string $name)` | `public` | `mixed` | Returns the value of a declared property, a `$dynamicData` entry, or — if the model implements `IRelationWith` and `$name` matches the `with` relation alias — lazily resolves and caches the related object via `createRelationObject()`. Falls back to storing null in `$dynamicData` if nothing matches. Returns by reference. |
| `__set(string $name, mixed $value)` | `public` | `void` | Sets a declared property directly, or stores the value in `$dynamicData` if no declared property with that name exists. |
| `camelToSnake(string $input)` | `protected` | `string` | Converts a CamelCase string to snake_case. Returns the input unchanged if it is already snake_case as determined by `isSnakeCase()`. |

**Non-obvious behaviour and ordering constraints**

`selectByID()` wraps its entire body in a `try/catch(Throwable)`. When `DEBUG` is not defined or is false, any exception is silently swallowed and the model is left in a partially-populated state with no indication of failure. This is a silent failure; see the [Error Handling](#7-error-handling) section.

`save()` calls `checkColumn()` (defined on `DatabaseManager`) to detect the presence of an `updated_on` column and injects `'DEFAULT'` as its value, relying on the database default expression to set the timestamp. The `paramBlackList` loop uses `unset($update[$value])` where `$value` is the column name string (not the index), which is the correct access pattern for an associative array.

`__get()` stores null in `$dynamicData` for unknown property names. Any subsequent call to `__toArray()` will include those null entries in the result, which may cause unintended columns to appear in `save()` or `saveModel()` payloads if the property name is not blacklisted.

`loadHasMany()` strips a leading backslash from class names with `ltrim($model, '\\')` before calling `class_exists()`. This is necessary because fully-qualified class names in PHP do not begin with a backslash at runtime, but developers may write them that way in their `hasMany()` return value.

---

## 4. Collection Layer — `ModelCollection`

### 4.1 Class: `ModelCollection`

**File:** `ModelCollection.php`
**Namespace:** `model`

`ModelCollection` bulk-loads every row from a database table into a typed, key-sorted `ObjectCollection` of `Model` instances. It is the entry point for scenarios where an entire table's contents are needed at once. It does not support filtering, pagination, or lazy loading; it always selects all rows with `WHERE 1 = 1` at construction time.

**Properties**

| **Property** | **Type** | **Description** |
|---|---|---|
| `$model` | `string` (private) | The fully qualified class name of the concrete `Model` subclass this collection instantiates. Set from `getModel()` during construction when no explicit table is provided. |
| `$obCollection` | `ObjectCollection` (public) | The populated, key-sorted collection of model objects. Available after construction completes. Typed to `Model::class`. |

**Methods**

| **Method** | **Visibility** | **Returns** | **Description** |
|---|---|---|---|
| `__construct(string $table)` | `public` | — | Calls `getModel()` and `getTable()` when `$table` is empty, executes a full-table SELECT, initialises `$obCollection` with `"id"` as the sort key and `Model::class` as the strict type, iterates over all result rows by calling `createModel()` for each, and sorts the collection on completion. |
| `getModel()` | `public abstract` | `string` | Implementors return the fully qualified class name of the `Model` subclass that this collection manages. Called once during construction. |
| `createModel(?array $data)` | `protected` | `Model` | Instantiates `$this->model` with a null constructor argument. If `$data` is null, returns the bare instance. If `$data` is provided, calls `fromArray()`, `setModelId()`, assigns `id_column = "id"` and `model_source`, then calls `loadWith()`, `loadBelongsTo()`, and `loadHasMany()`. Calls `die()` with a backtrace if the instantiated object is not a `Model`. |
| `getTable()` | `protected` | `string` | Instantiates a bare model via `createModel(null)` and calls `inferTableName()` on it to derive the table name. |

> **Warning:** `createModel()` calls `die()` if the class returned by `getModel()` is not a subclass of `Model`. This terminates the request with a raw HTML backtrace. There is no recoverable exception path.

---

## 5. Relation Interfaces

### 5.1 Interface: `IRelationWith`

**File:** `IRelationWith.php`
**Namespace:** `model\interfaces`

`IRelationWith` marks a model as having a single associated object loaded alongside it. The implementing model declares the foreign key column and the target model class. `Model::loadWith()` checks for this interface and loads the object at the end of `selectByID()`. `Model::__get()` also checks for this interface to perform lazy resolution when the relation was not loaded at construction time.

**Contract for `with(): array`**

| **Key** | **Type** | **Required** | **Description** |
|---|---|---|---|
| `"column"` | `string` | Yes | The foreign key column in the implementing model's table whose value is passed to the related model. |
| `"model"` | `string` | Yes | The fully qualified class name of the related model. Leading backslash is stripped at load time. |
| `"inConstructor"` | `bool` | No | When true, the foreign key value is passed as a constructor argument instead of calling `selectByID()` on the related instance. |
| `"as"` | `string` | No | Overrides the property name used to store the loaded object. Defaults to the short class name of the related model. |

### 5.2 Interface: `IRelationBelongs`

**File:** `IRelationBelongs.php`
**Namespace:** `model\interfaces`

`IRelationBelongs` marks a model as belonging to another model through a foreign key in its own table. The implementing model declares the foreign key column and the owning model class. `Model::loadBelongsTo()` checks for this interface and resolves the parent object during `selectByID()`. This interface uses the same loading mechanism as `IRelationWith` via `loadRelationObject()`.

**Contract for `belongsTo(): array`**

| **Key** | **Type** | **Required** | **Description** |
|---|---|---|---|
| `"column"` | `string` | Yes | The foreign key column in the implementing model's table. |
| `"model"` | `string` | Yes | The fully qualified class name of the parent model. |
| `"inConstructor"` | `bool` | No | When true, the foreign key value is passed as a constructor argument. |
| `"as"` | `string` | No | Overrides the property name used to store the loaded parent. Defaults to the parent model's short class name. |

### 5.3 Interface: `IRelationHasMany`

**File:** `IRelationHasMany.php`
**Namespace:** `model\interfaces`

`IRelationHasMany` marks a model as owning a one-to-many relationship with one or more other model classes. The implementing model declares the local key column (typically the primary key) and an array of related model class names. `Model::loadHasMany()` checks for this interface during `selectByID()`, queries each related table using `find()`, and constructs an array of related objects per model class.

**Contract for `hasMany(): array`**

| **Key** | **Type** | **Required** | **Description** |
|---|---|---|---|
| `"column"` | `string` | Yes | The column in the related model's table that holds the foreign key pointing back to this model. |
| `"model"` | `string\|array` | Yes | A single fully qualified class name, or an array of class names, for the related models. |
| `"inConstructor"` | `bool` | No | When true, the related row's `id` is passed as a constructor argument instead of calling `selectByID()`. |
| `"as"` | `string` | No | Overrides the property name used to store the resulting array. Applied uniformly to all model classes in the `"model"` array. |

---

## 6. Relation Loading Lifecycle

When `selectByID()` successfully retrieves a row, or when `ModelCollection::createModel()` hydrates a model from a bulk result, the model runs a fixed three-phase relation loading sequence.

### 6.1 Phase 1: `loadWith()`

`Model::selectByID()` (or `ModelCollection::createModel()`) calls `loadWith($row)`. At this point the model's own properties are fully populated from the row data. `loadWith()` checks `$this instanceof IRelationWith`; if false it returns immediately. If true, it calls `$this->with()` to retrieve the config array, validates that both `"column"` and `"model"` keys are present, then calls `loadRelationObject()`. `loadRelationObject()` instantiates the related model via `ObjectFactory` and assigns it to `$this->{$shortName}` (or the `"as"` alias). The implementor must return a valid config array from `with()`. It must not trigger any further persistence operations during this phase.

### 6.2 Phase 2: `loadBelongsTo()`

Called immediately after `loadWith()`. The model must implement `IRelationBelongs` for any action to occur. The mechanism is identical to Phase 1: `loadBelongsTo()` calls `$this->belongsTo()`, validates the config, and delegates to `loadRelationObject()`. The parent object is assigned to `$this->{$shortName}`.

### 6.3 Phase 3: `loadHasMany()`

Called immediately after `loadBelongsTo()`. The model must implement `IRelationHasMany`. `loadHasMany()` calls `$this->hasMany()`, normalises `"model"` to an array if it is a string, then iterates. For each model class it calls `$this->find()` using `$hasMany['column']` and `$this->model_id` to retrieve matching rows from the related table (the table name is derived from the related class's short name via `camelToSnake()`). For each matching row it constructs the related model via `ObjectFactory` and appends it to `$this->{$shortName}`. At the end of iteration, `$this->{$shortName}` is a populated array of model objects. The implementor must not modify `$this->model_id` during this phase, as it is used as the foreign key value in the lookup query.

### 6.4 Full Lifecycle Trace

```
selectByID($id)
  → DatabaseManager::table()->select()->where()->get()   // fetch raw row
  → foreach $row: $this->{$key} = $value                // populate properties
  → $this->model_source = $table
  → $this->id_column    = $column
  → $this->model_id     = $id
  → loadWith($row)
      → instanceof IRelationWith?                        // guard check
      → $this->with()                                    // implementor returns config
      → loadRelationObject($with, $row)
          → ObjectFactory::setClassName($modelClass)
          → ObjectFactory::setMethodCalls(['selectByID'])    // OR setConstructorArgs
          → ObjectFactory::create()                          // returns Model subclass
          → $this->{$shortName} = $createdObject
  → loadBelongsTo($row)
      → instanceof IRelationBelongs?                     // guard check
      → $this->belongsTo()                               // implementor returns config
      → loadRelationObject($belongs, $row)               // same as above
  → loadHasMany($row)
      → instanceof IRelationHasMany?                     // guard check
      → $this->hasMany()                                 // implementor returns config
      → foreach $models as $model
          → find($hasMany['column'], $model_id, $table)  // query related table
          → foreach $rows as $r
              → ObjectFactory::setClassName($model)
              → ObjectFactory::setMethodCalls(['selectByID'])   // OR setConstructorArgs
              → ObjectFactory::create()
              → $this->{$shortName}[] = $createdObject
```

For `ModelCollection`, the sequence differs only at the entry point:

```
ModelCollection::__construct()
  → DatabaseManager::table()->select()->where(['1'=>'1'])->get()  // full table fetch
  → foreach $results as $result
      → createModel($result)
          → new $this->model(null)
          → instanceof Model? or die()
          → $model->fromArray($data)
          → $model->setModelId($data['id'])
          → $model->id_column = "id"
          → $model->model_source = $table
          → $model->loadWith($data)       // Phase 1
          → $model->loadBelongsTo($data)  // Phase 2
          → $model->loadHasMany($data)    // Phase 3
      → $obCollection->add($model)
  → $obCollection->sortByKey()
```

---

## 7. Error Handling

| **Scenario** | **Behaviour** | **Notes** |
|---|---|---|
| `selectByID()` called with `$id = null` | Returns immediately, no query is executed and no properties are changed. | Intentional guard. Allows constructors to pass null and handle the empty state themselves. |
| `selectByID()` query returns no rows or malformed result | Returns silently without populating properties or setting `$model_id`. | Silent failure. The caller has no way to distinguish a successful load from a failed one. Add a return value or a loaded-flag property to surface this. |
| Any `Throwable` thrown inside `selectByID()` | Caught by the `try/catch` block. If `DEBUG` is defined and truthy, `die($e->getMessage())` is called. Otherwise the exception is silently discarded. | Silent failure in production. The model is left in a partially-hydrated state. Consider logging the exception before swallowing it. |
| `loadRelationObject()` or `createRelationObject()` called with a non-existent class | Returns early or returns null. No exception is thrown. | Silent failure. The relation property is never set, so `$this->{$shortName}` will be null (or trigger `__get()` which returns null from `$dynamicData`). Verify class names in relation configs. |
| `loadHasMany()` finds a non-existent class in the `"model"` array | `continue`s to the next model in the iteration. No error is reported. | Silent failure. The array for that relation is never populated. |
| `ModelCollection::createModel()` receives an object that is not a `Model` subclass | Prints a raw HTML backtrace using `debug_backtrace()` and calls `die()` with a message. | Hard failure. Not catchable by a caller. Replace with a thrown exception to allow proper error handling. |
| `save()` called when `$model_source` or `$model_id` is null | `DatabaseManager::table(null)->where([null => null])->update()` is executed with null values. Behaviour depends on `DatabaseManager` implementation, likely a query error. | No guard in `Model`. Add null checks for `$model_source` and `$model_id` before the update call. |
| `deleteModel()` called when `$model_id` is null | A DELETE with `WHERE id_column = null` is sent to the database. No rows will match in standard SQL. | Silent no-op at the PHP level. May produce a database warning. Add an explicit null guard. |

---

## 8. Known Limitations

### Architecture

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `selectByID()` has no boolean return value | Callers cannot determine whether a load succeeded or produced an empty result. Code that acts on a model after construction may silently operate on a default-state object. | Add a `bool $loaded` flag set to true only when a non-empty row is returned, or change the return type to `bool`. |
| `save()` serialises all public properties | Any public property added to a concrete model for non-column purposes (display helpers, computed values) will be included in the UPDATE unless explicitly blacklisted. | Require developers to call `paramBlackList()` for every non-column property, or invert the pattern to an opt-in column list. |
| `IRelationWith` and `IRelationBelongs` are structurally identical | Both interfaces declare the same config shape and both delegate to `loadRelationObject()`. The semantic distinction between "associated with" and "belongs to" is not enforced by the type system. | Document the intended distinction clearly, or merge the two interfaces and use a `"type"` key in the config array. |
| `ModelCollection` always loads the entire table | There is no way to load a filtered or paginated subset through the collection abstraction. Large tables will cause memory exhaustion. | Add an optional `$where` parameter to `__construct()` and `createModel()`, or provide a separate `ModelQuery` class for partial loads. |
| `__get()` stores null in `$dynamicData` for unknown keys | Accessing a typo'd property name silently inserts a null entry into `$dynamicData`, which then appears in `__toArray()` output and may pollute `save()` payloads. | Return null without storing to `$dynamicData` when no property matches, or add explicit `isset()` checks before `unset()` in `save()`. |

### Testing

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `Model` extends `DatabaseManager` directly | Unit testing any model method requires a live database connection or a complex mock of `DatabaseManager`. There is no way to inject a query stub. | Introduce a repository interface that `Model` can delegate to, or accept a `DatabaseManager` via constructor injection. |
| `createModel()` in `ModelCollection` calls `die()` | Any test that exercises the invalid-model code path terminates the test process rather than throwing a catchable exception. | Replace `die()` with `throw new \RuntimeException(...)`. |

### Scalability

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `loadHasMany()` executes one query per related model class per loaded parent | On a page that loads N parents each with M has-many relation types, this produces N × M additional queries. | Batch the `find()` calls by collecting all parent IDs first and using a WHERE IN clause. |
| `ModelCollection` runs relation loading for every row in the table | For a table with 10,000 rows each having three relation types, the constructor issues 30,000+ additional queries. | Add a lazy-load flag or a `$withRelations = false` default to `__construct()`. |

### Feature Gaps

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| No many-to-many relation interface | Pivot-table relationships require custom implementation in each model. | Add an `IRelationBelongsToMany` interface following the same config-array pattern. |
| `inferTableName()` always uses the short class name | Two models in different namespaces with the same short class name will infer the same table. | Allow models to declare a `$table` property that `inferTableName()` checks first before deriving from the class name. |
| `paramBlackList` is not inherited cleanly | A concrete model that adds to `$paramBlackList` in its constructor must merge with the parent list manually or risk overwriting the base entries. | Change `$paramBlackList` population in subclasses to use `$this->paramBlackList('key')` exclusively; document this requirement. |

---

## 9. Usage Guide

### 9.1 Defining a Simple Model

```php
// app/models/Product.php
namespace app\models;

use model\Model;

class Product extends Model
{
    public int $category_id;
    public string $name;
    public float $price;
    public ?string $description = null;

    public function __construct(?int $id = null)
    {
        parent::__construct();
        $this->selectByID($id);
    }
}
```

Calling `new Product(42)` executes `SELECT * FROM product WHERE id = 42`, populates all public properties, and sets `$model_source`, `$id_column`, and `$model_id`. The table name `product` is derived from `Product` via `inferTableName()`.

### 9.2 Adding Relations

```php
// app/models/Order.php
namespace app\models;

use model\Model;
use model\interfaces\IRelationBelongs;
use model\interfaces\IRelationHasMany;

class Order extends Model implements IRelationBelongs, IRelationHasMany
{
    public int $customer_id;
    public string $status;

    public function __construct(?int $id = null)
    {
        parent::__construct();
        $this->selectByID($id);
    }

    public function belongsTo(): array
    {
        return [
            "column" => "customer_id",
            "model"  => \app\models\Customer::class,
        ];
    }

    public function hasMany(): array
    {
        return [
            "column" => "order_id",
            "model"  => [\app\models\OrderLine::class],
        ];
    }
}
```

After `new Order(7)`, `$order->Customer` holds the loaded `Customer` instance and `$order->OrderLine` holds an array of `OrderLine` instances whose `order_id` equals 7.

To pass the foreign key value directly to a constructor instead of calling `selectByID()` on the related model:

```php
// app/models/Invoice.php — fragment
public function belongsTo(): array
{
    return [
        "column"        => "company_id",
        "model"         => \app\models\Company::class,
        "inConstructor" => true,
    ];
}
```

### 9.3 Defining a Collection

```php
// app/collections/ProductCollection.php
namespace app\collections;

use model\ModelCollection;

class ProductCollection extends ModelCollection
{
    public function getModel(): string
    {
        return \app\models\Product::class;
    }
}
```

```php
// Instantiation — loads all rows from the `product` table
$products = new ProductCollection();

foreach ($products->obCollection as $product) {
    echo $product->name . PHP_EOL;
}
```

To target a different table than the one inferred from the model class name:

```php
// Pass the table name explicitly
$archived = new ProductCollection('product_archive');
```

### 9.4 CRUD Operations

```php
// Update an existing record
$product = new \app\models\Product(42);
$product->price = 19.99;
$product->save(); // executes UPDATE product SET price = 19.99 WHERE id = 42

// Insert a new record
$product = new \app\models\Product(null);
$product->name        = 'New Widget';
$product->price       = 9.99;
$product->category_id = 3;
$newId = $product->saveModel(); // executes INSERT; returns new auto-increment ID

// Delete a record
$product = new \app\models\Product(42);
$product->deleteModel(); // executes DELETE FROM product WHERE id = 42
```

To exclude a property from serialisation:

```php
// app/models/Product.php — constructor fragment
$this->paramBlackList('computed_margin');
```

### 9.5 Choosing Between `IRelationWith` and `IRelationBelongs`

Both interfaces produce the same runtime behaviour: a single related object is loaded via `loadRelationObject()` and assigned to the model. The distinction is semantic:

| **Interface** | **Intended use** | **Config shape** |
|---|---|---|
| `IRelationWith` | Load a loosely associated object that the current model references but does not strictly "belong to". Also supports lazy resolution via `__get()`. | Same as `IRelationBelongs` |
| `IRelationBelongs` | Express a classic parent-child ownership relationship where the current model holds the foreign key. | Same as `IRelationWith` |

Use `IRelationWith` when you want lazy resolution through property access (`$model->RelatedClass` without having called `selectByID()` first). Use `IRelationBelongs` to communicate ownership intent clearly to other developers; the two are interchangeable at runtime.

---

## 10. Glossary

| **Term** | **Definition** |
|---|---|
| `Model` | The abstract base class in the `model` namespace that maps a single database row to a PHP object and provides load, persist, and delete operations. |
| `ModelCollection` | The abstract base class in the `model` namespace that bulk-loads all rows from a table into a typed `ObjectCollection` of `Model` instances during construction. |
| `IRelationWith` | An interface a model implements to declare a single associated object loaded alongside it. The foreign key lives on the implementing model's table. |
| `IRelationBelongs` | An interface a model implements to declare a classic belongs-to parent relationship. Structurally identical to `IRelationWith`; the distinction is semantic. |
| `IRelationHasMany` | An interface a model implements to declare a one-to-many relationship. The related model's table holds the foreign key pointing back to this model. |
| `ObjectFactory` | An external AWT utility class that constructs a model instance either by calling a named method (`selectByID`) with given arguments, or by passing arguments directly to the constructor. |
| `ObjectCollection` | An external AWT typed collection class that stores objects of a declared type, keyed and sorted by a specified property (typically `id`). |
| `DatabaseManager` | The external AWT base class that provides chainable query-building methods (`table()`, `select()`, `where()`, `get()`, `update()`, `insert()`, `delete()`). Both `Model` and `ModelCollection` extend it. |
| `$model_source` | The database table name from which the current model instance was loaded or into which it will be written. Set automatically by `selectByID()` and inferred by `saveModel()`/`deleteModel()` when null. |
| `$model_id` | The integer primary key value of the loaded row. Used as the WHERE clause value in `save()` and `deleteModel()`, and as the foreign key value in `loadHasMany()` queries. |
| `$paramBlackList` | The list of property names excluded from the associative array passed to UPDATE or INSERT. Prevents internal bookkeeping properties from being written as columns. |
| `$dynamicData` | An associative array that stores properties set at runtime that have no declared class property. Written and read via `__set()` and `__get()`. Merged into `__toArray()` output. |
| `inConstructor` | A boolean key in a relation config array. When true, the foreign key value is passed as a constructor argument to the related model class instead of calling `selectByID()` post-construction. |
| `"as"` key | An optional key in a relation config array that overrides the property name used to store a resolved relation on the parent model. Defaults to the short class name of the related model. |
| `inferTableName` | The method on `Model` that converts the concrete class's short name from CamelCase to snake_case to derive the expected database table name. |
| Relation loading | The three-phase process (`loadWith`, `loadBelongsTo`, `loadHasMany`) that runs at the end of `selectByID()` and `ModelCollection::createModel()` to populate related model objects on the parent. |
| Snake_case table convention | The AWT convention that each model's database table is named after the model's short class name in lowercase snake_case. `inferTableName()` enforces this by converting CamelCase class names automatically. |

---

