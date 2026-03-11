# Object Layer — Technical Reference

> **Applies to:** AWT Framework · Object Instantiation and Collection Layer · v1.0
> **Namespace(s):** `object`
> **Last updated:** 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
   - 2.1 [Design Principles](#21-design-principles)
   - 2.2 [Class Hierarchy](#22-class-hierarchy)
   - 2.3 [Component Map](#23-component-map)
3. [Object Instantiation — `ObjectFactory`](#3-object-instantiation--objectfactory)
   - 3.1 [Class: `ObjectFactory`](#31-class-objectfactory)
4. [Static Instantiation Utility — `ObjectHandler`](#4-static-instantiation-utility--objecthandler)
   - 4.1 [Class: `ObjectHandler`](#41-class-objecthandler)
5. [Typed Collection — `ObjectCollection`](#5-typed-collection--objectcollection)
   - 5.1 [Class: `ObjectCollection`](#51-class-objectcollection)
6. [ObjectFactory Build Lifecycle](#6-objectfactory-build-lifecycle)
   - 6.1 [Phase 1: Configuration](#61-phase-1-configuration)
   - 6.2 [Phase 2: `create()`](#62-phase-2-create)
   - 6.3 [Full Lifecycle Trace](#63-full-lifecycle-trace)
7. [Error Handling](#7-error-handling)
8. [Known Limitations](#8-known-limitations)
9. [Usage Guide](#9-usage-guide)
   - 9.1 [Basic Object Creation by Class Name](#91-basic-object-creation-by-class-name)
   - 9.2 [Creating an Object from a File Path](#92-creating-an-object-from-a-file-path)
   - 9.3 [Type Checking at Creation Time](#93-type-checking-at-creation-time)
   - 9.4 [Calling Methods and Setting Properties After Construction](#94-calling-methods-and-setting-properties-after-construction)
   - 9.5 [Using `ObjectCollection`](#95-using-objectcollection)
   - 9.6 [Sorting and Binary Search](#96-sorting-and-binary-search)
   - 9.7 [Choosing Between `ObjectFactory` and `ObjectHandler`](#97-choosing-between-objectfactory-and-objecthandler)
10. [Glossary](#10-glossary)

---

## 1. Overview

The AWT Object Layer provides centralised infrastructure for dynamic object instantiation and in-memory typed collection management. It removes the need for calling `new ClassName()` directly in framework code, replacing it with a configurable, verifiable build process that supports constructor injection, post-construction method calls, property assignment, and optional type enforcement.

`ObjectFactory` solves the problem of constructing objects whose class names are not known until runtime, whether supplied as a string or discovered by loading a PHP file. `ObjectHandler` provides a one-call static shortcut for the simpler variant of the same task: instantiate the first concrete class found in a given file with no further configuration. `ObjectCollection` provides a general-purpose, optionally strict-typed container for objects with pluggable single-property and multi-property sorting, binary search, and custom value-to-priority mapping for domain-specific orderings.

The layer's core responsibilities are: resolving a class to instantiate from a name or a file path; constructing it with the correct arguments; applying post-construction configuration (properties and method calls); optionally verifying the resulting object against a declared type; and storing, sorting, and searching collections of objects with predictable, configurable comparison semantics.

---

## 2. Architecture

### 2.1 Design Principles

| **Principle** | **How It Is Applied** |
|---|---|
| Single Responsibility | `ObjectFactory` handles only the construction and configuration of one object per `create()` call. `ObjectHandler` handles only the one-shot file-to-instance operation. `ObjectCollection` handles only storage, ordering, and lookup of objects. |
| Open/Closed | `ObjectCollection` is extended without modification by supplying `setPropertyAccessor()`, `setValueOrder()`, and `setSortProperties()`. Callers add domain-specific sort logic without altering the class source. |
| Interface Segregation | `ObjectFactory` separates configuration into discrete fluent setters (`setConstructorArgs()`, `setMethodCalls()`, `setProperties()`, etc.) so callers compose only the steps they need rather than passing a single monolithic configuration block. |
| Dependency Inversion | `ObjectFactory::create()` instantiates classes via `ReflectionClass::newInstanceArgs()` rather than direct `new` calls, allowing the class name to be a runtime string rather than a compile-time dependency. Consumers such as `Model::loadRelationObject()` depend on `ObjectFactory` as an abstraction over concrete model types. |

### 2.2 Class Hierarchy

```
object
├── ObjectFactory    (concrete, stateful fluent builder)
├── ObjectHandler    (concrete, static utility)
└── ObjectCollection (concrete, stateful generic collection)
```

All three classes are independent; none inherits from another. No interfaces or abstract classes exist within this layer.

### 2.3 Component Map

```
┌──────────────────────────────────────────────────────┐
│  Caller (e.g. Model::loadRelationObject())            │
└──────────────────────────┬───────────────────────────┘
                           │ new ObjectFactory()
                           ▼
┌──────────────────────────────────────────────────────┐
│  ObjectFactory                                        │
│                                                       │
│  setClassName($class)        ─────────────────────►  │
│  setClassPath($path)         ─────────────────────►  │  configuration
│  setConstructorArgs($args)   ─────────────────────►  │  (fluent setters,
│  setMethodCalls($methods)    ─────────────────────►  │   any order)
│  setMethodArgs($m, $args)    ─────────────────────►  │
│  setProperties($props)       ─────────────────────►  │
│  setType($type)              ─────────────────────►  │
│                                                       │
│  create()                                             │
│    ├─► include_once $classPath (path only, no name)   │
│    ├─► ReflectionClass::newInstanceArgs($args)        │
│    │        ▼ object                                  │
│    ├─► checkType($object, $type)──mismatch──► null    │
│    ├─► setProperty($object)                           │
│    ├─► callMethods($object)                           │
│    └─► __destruct() → reset all state                 │
└──────────────────────────┬───────────────────────────┘
                           │ returns ?object
                           ▼
┌──────────────────────────────────────────────────────┐
│  Caller stores the constructed object                 │
│  (e.g. $this->{$shortName} = $obj in Model)          │
└──────────────────────────────────────────────────────┘


┌──────────────────────────────────────────────────────┐
│  Caller (one-shot, file path known)                   │
└──────────────────────────┬───────────────────────────┘
                           │ createObjectFromFile($path)
                           ▼
┌──────────────────────────────────────────────────────┐
│  ObjectHandler (static)                               │
│  file_exists() → throw if missing                     │
│  include_once $filename                               │
│  array_diff(get_declared_classes()) → class diff      │
│  ReflectionClass::newInstance() ──────────► ?object   │
└──────────────────────────────────────────────────────┘


┌──────────────────────────────────────────────────────┐
│  Caller builds a collection                           │
└──────────────────────────┬───────────────────────────┘
                           │ new ObjectCollection()
                           ▼
┌──────────────────────────────────────────────────────┐
│  ObjectCollection                                     │
│                                                       │
│  setStrictType($type)     ─────────────────────────► │
│  setKey($key)             ─────────────────────────► │  configuration
│  setOrder($order)         ─────────────────────────► │
│  setSortProperties($p)    ─────────────────────────► │
│  setValueOrder($maps)     ─────────────────────────► │
│  setPropertyAccessor($fn) ─────────────────────────► │
│                                                       │
│  add($obj)     → strict type check → append           │
│  sortByKey()   → array_multisort (single property)    │
│  sortByValue() → usort (multi-property + maps)        │
│  find($k, $v)                                         │
│    ├─ isSortedByValue=false → array index access      │
│    └─ isSortedByValue=true  → binary search           │
│  toArray()     → raw array                            │
└──────────────────────────────────────────────────────┘
```

---

## 3. Object Instantiation — `ObjectFactory`

### 3.1 Class: `ObjectFactory`

**File:** `ObjectFactory.php`
**Namespace:** `object`

`ObjectFactory` constructs a single object instance from a class name or a file path, applies optional constructor arguments, post-construction property assignments and method calls, optionally verifies the result against a declared type, then resets all internal state. It does not cache constructed objects, does not manage object lifetimes, and does not resolve dependency graphs. Each `create()` call produces exactly one object or returns null.

`ObjectFactory` is stateful. All configuration methods accumulate state. Calling `create()` consumes that state: `__destruct()` is called explicitly at the end of `create()`, resetting every field to its zero value so the same factory instance can be reused for a subsequent build without constructing a new one.

**Properties**

| **Property** | **Type** | **Description** |
|---|---|---|
| `$type` | `?string` | The fully qualified class or interface name used to verify the constructed object via `instanceof`. Public; readable after construction if needed. Null means no type check is performed. |

All other properties (`$classPath`, `$className`, `$constructorArgs`, `$methodCalls`, `$methodArgs`, `$properties`) are private and reset to null or empty after each `create()` call.

**Public configuration methods**

| **Method** | **Returns** | **Description** |
|---|---|---|
| `setClassPath(string $classPath)` | `self` | Stores a filesystem path to the PHP file containing the class to instantiate. Throws `\Exception` immediately if the file does not exist, regardless of `DEBUG`. Used when the class is not yet loaded into the PHP runtime. |
| `setClassName(string $class)` | `self` | Stores the fully qualified class name to instantiate. When both a class name and a class path are set, the factory uses the class name directly and only includes the file if `class_exists()` returns false at the time `create()` runs. |
| `setType(string $type)` | `self` | Declares the expected type. After construction, `create()` calls `checkType()` and returns null (or throws in debug mode) if the object is not an instance of this type. |
| `setConstructorArgs(array $constructorArgs)` | `self` | Replaces the constructor arguments array. Must be a flat ordered array matching the target constructor's parameter list: `["arg1", "arg2"]`. |
| `setProperties(array $properties)` | `self` | Replaces the properties map entirely. Format: `["propertyName" => value]`. |
| `addProperty(string $name, string $value)` | `self` | Appends a single property entry without replacing the existing map. |
| `setMethodCalls(array $methodCalls)` | `self` | Replaces the ordered list of method names to call after construction. Methods are dispatched in array order. |
| `addMethodCall(string $name)` | `self` | Appends a single method name to the end of the method calls list. |
| `setMethodArgs(array $methodArgs)` | `self` | Replaces the method arguments map. Format: `["methodName" => ["arg1", "arg2"]]`. |
| `addMethodArgs(string $method, array $args)` | `self` | Sets the argument list for a specific method, leaving all other entries in the map untouched. |
| `checkType(object $object, string $type)` | `bool` | Returns true if `$object instanceof $type`. Called internally by `create()` but also accessible to callers verifying an externally obtained object. |
| `create()` | `?object` | Resolves the class, constructs it via `ReflectionClass`, applies the type check, sets properties, calls methods, resets all state via `__destruct()`, and returns the configured object. Returns null on any failure when `DEBUG` is false or undefined; throws `\Exception` on failure when `DEBUG` is true. |
| `__destruct()` | `void` | Resets all configuration fields to their zero values. Called explicitly at the end of `create()` and by PHP on garbage collection. Explicit invocation inside `create()` allows the same factory instance to be reused immediately after a build. |

**Protected methods**

| **Method** | **Returns** | **Description** |
|---|---|---|
| `setProperty(object $object)` | `object` | Iterates `$this->properties` and assigns each key-value pair to the object. For objects that are not `Model` instances, assignment is skipped silently in production (or throws in debug mode) when the property does not exist. Returns the same object reference. |
| `callMethods(object $object)` | `object` | Iterates `$this->methodCalls` in order. For each method name, spreads any registered arguments from `$this->methodArgs` into the call via `$object->{$method}(...$args)`. Skips silently in production (or throws in debug mode) when the method does not exist. Returns the same object reference. |

**Non-obvious behaviour and ordering constraints**

When both `$className` and `$classPath` are set, `$className` takes precedence. The file is included only if `class_exists($className)` returns false at the moment `create()` runs, avoiding redundant file loads.

When only `$classPath` is set, `create()` snapshots `get_declared_classes()` before and after `include_once`, diffs the two arrays, and selects the first non-abstract class from the diff via `ReflectionClass::isAbstract()`. If the file declares multiple classes, only the first non-abstract one is instantiated.

`callMethods()` treats each entry in `$methodArgs` as an ordered argument list. If a value in `$methodArgs` is a scalar rather than an array, it is wrapped in a single-element array before spreading.

`create()` calls `__destruct()` explicitly before returning. If `create()` throws in debug mode before reaching that explicit call, `__destruct()` is not invoked and stale configuration persists on the instance until PHP garbage-collects it. Reusing the factory after a thrown exception without constructing a new instance reuses that stale state.

> **Warning:** `DEBUG` is a global constant, not an injected parameter. If it is not defined in the `awt_config.php`, all `if (DEBUG)` guards evaluate to false and every factory error fails silently with a null return. Define `DEBUG` before any factory is used.

---

## 4. Static Instantiation Utility — `ObjectHandler`

### 4.1 Class: `ObjectHandler`

**File:** `ObjectHandler.php`
**Namespace:** `object`

`ObjectHandler` provides a single static method for instantiating the first concrete class declared in a given PHP file. It exists for one-shot scenarios where a file path is known but the class name is not, and no post-construction configuration is needed. It does not support constructor arguments, method calls, type checking, or property assignment. For any of those requirements, use `ObjectFactory`.

**Methods**

| **Method**                               | **Visibility**  | **Returns** | **Description**                                                                                                                                                                                                                                                                                                                                                                           |
| ---------------------------------------- | --------------- | ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `createObjectFromFile(string $filename)` | `public static` | `?object`   | Verifies the file exists (throws `\Exception` on failure), includes it with `include_once`, diffs `get_declared_classes()` before and after to identify newly declared classes, skips abstract classes via `ReflectionClass::isAbstract()`, and returns `ReflectionClass::newInstance()` on the first concrete class found. Returns null if no concrete class is produced by the include. |

**Non-obvious behaviour**

`createObjectFromFile()` calls `ReflectionClass::newInstance()` with no arguments. The target class must have a constructor that requires no arguments, or a constructor where all parameters have defaults. A class with required constructor parameters cannot be loaded via this method.

Because `include_once` is used, calling `createObjectFromFile()` with the same file path twice in the same request returns null on the second call: the file is not re-included, no new classes appear in the diff, and the method finds nothing to instantiate.

> **Warning:** `createObjectFromFile()` always throws `\Exception` on a missing file, regardless of the `DEBUG` constant. Unlike `ObjectFactory`, there is no null-return path for a missing file.

---

## 5. Typed Collection — `ObjectCollection`

### 5.1 Class: `ObjectCollection`

**File:** `ObjectCollection.php`
**Namespace:** `object`

`ObjectCollection` stores an ordered list of objects, enforces an optional strict type constraint on additions, and provides two sorting strategies plus a find operation whose algorithm adapts to the current sort state. It does not persist data, does not query any external source, and does not manage object lifetimes. All state is in-memory and scoped to the instance.

**Configuration state**

All internal properties are private. The collection's configuration is controlled entirely through fluent setter methods.

| **State** | **Set By** | **Default** | **Description** |
|---|---|---|---|
| Sort key | `setKey(string $key)` | `"id"` | The property name used by `sortByKey()` and by `sortByValue()` when no `sortProperties` are defined. |
| Sort order | `setOrder(string $order)` | `"asc"` | Either `"asc"` or `"desc"`. Applied by both sort methods and respected during binary search in `find()`. |
| Sort properties | `setSortProperties(array $properties)` | `[]` | Ordered list of property names for multi-property `sortByValue()`. First element has highest priority. When empty, `sortByValue()` falls back to the key set by `setKey()`. |
| Value order maps | `setValueOrder(array $maps)` | `[]` | Per-property maps of value to integer priority used by `sortByValue()` and `find()` to impose domain-specific orderings. |
| Strict type | `setStrictType(string $type)` | Disabled | When enabled, `add()` throws `\InvalidArgumentException` if the object is not an `instanceof` the declared type. |
| Property accessor | `setPropertyAccessor(callable $accessor)` | `null` | A callable `(object $obj, string $prop): mixed` that replaces the default direct-property-then-getter resolution during sort and find operations. |

**Methods**

| **Method** | **Returns** | **Description** |
|---|---|---|
| `setStrictType(string $type)` | `self` | Enables strict typing. Every subsequent `add()` call enforces `instanceof $type`. |
| `setOrder(string $order)` | `self` | Sets the sort direction. Throws `\InvalidArgumentException` for any value other than `"asc"` or `"desc"` (case-insensitive). |
| `setKey(string $key)` | `self` | Sets the primary sort key property name. |
| `setSortProperties(array $properties)` | `self` | Replaces the multi-property sort priority list. Index 0 is the highest-priority criterion. |
| `setValueOrder(array $maps)` | `self` | Replaces the value-to-priority map registry. Each key in `$maps` is a property name; each value is an array mapping property values to integer priorities. |
| `setPropertyAccessor(callable $accessor)` | `self` | Registers a custom property resolver used in place of the built-in direct-property-then-getter resolution. |
| `add(object $object)` | `self` | Appends `$object` to the collection. Throws `\InvalidArgumentException` if strict typing is enabled and the type check fails. Records the class name of the first added object in `$className`. Resets `$isSortedByValue` to false. |
| `toArray()` | `object[]` | Returns the raw internal `$collection` array. Mutations to the returned array affect the collection's internal state directly. |
| `sortByKey()` | `void` | Sorts the collection by a single property using `array_multisort` over a precomputed values array. Sets `$isSortedByValue` to false, meaning subsequent `find()` calls use index access rather than binary search. |
| `sortByValue()` | `void` | Sorts the collection using `usort` with a comparator that applies value maps, null handling, numeric coercion, and string comparison in that order of precedence. Sets `$isSortedByValue` to true, enabling binary search in `find()`. |
| `find(string $key, string $value)` | `?object` | When `$isSortedByValue` is false, returns `$this->collection[$key] ?? null` treating `$key` as a raw PHP array index. When `$isSortedByValue` is true, performs a binary search comparing object properties using the same rules as `sortByValue()`, returning the matching object or null. |

**Property value resolution**

When no custom accessor is registered, `ObjectCollection` resolves a property value from an object in this order: direct public property via `property_exists()`, then a getter method named `get{Prop}` (e.g. `getName()` for property `"name"`), then null. The custom accessor registered via `setPropertyAccessor()` replaces this entire chain when present.

**Sorting comparison rules applied by `sortByValue()` and binary search in `find()`**

Comparisons proceed in this order of precedence:

1. If a value map exists for the property in `$valueOrder`, both values are converted to integer priorities via `mapPriority()` and compared numerically. Values absent from the map receive `PHP_INT_MAX`, placing them last under ascending order.
2. Equal values cause the comparator to advance to the next property in `$sortProperties`.
3. Null ranks lower than any non-null value under `"asc"` order (and higher under `"desc"`).
4. If both values are integers or digit-only strings, they are cast to `int` and compared numerically.
5. All remaining values are compared with `strcmp()`.

**Non-obvious behaviour**

`find()` operates in two fundamentally different modes controlled by the private `$isSortedByValue` flag. When the collection has not been sorted by `sortByValue()`, `find()` treats `$key` as a raw integer or string PHP array index, not as a property name. This legacy behaviour is preserved for backward compatibility but is almost never the intended use. Any call to `add()` resets `$isSortedByValue` to false, silently switching `find()` back to index-access mode until `sortByValue()` is called again.

`sortByKey()` also resets `$isSortedByValue` to false even though it produces a sorted result. This is correct: the binary search in `find()` uses the multi-property comparison logic of `sortByValue()`, which may not match the ordering produced by `sortByKey()`.

`toArray()` returns the internal array directly, not a copy. Callers that mutate the returned array corrupt the internal collection state for all subsequent operations.

> **Warning:** `$propertyAccessor` is declared as `private ?string $propertyAccessor = null` but `setPropertyAccessor(callable $accessor)` assigns a callable to it. PHP stores the callable correctly at runtime, but static analysis tools and IDEs report a type error on every reference to this property. The declaration should be changed to `private mixed $propertyAccessor = null` or annotated with `/** @var callable|null */`.

---

## 6. ObjectFactory Build Lifecycle

`ObjectFactory` follows a two-phase lifecycle: a configuration phase where the caller accumulates build parameters via fluent setters, and an execution phase where `create()` resolves, constructs, validates, and configures the object.

### 6.1 Phase 1: Configuration

The caller chains any combination of configuration methods before calling `create()`. No file is loaded and no class is instantiated during this phase. The only side effect is that `setClassPath()` checks file existence immediately and throws if the file is missing. All other setters simply store values and may be called in any order. Configuration is cumulative: `addMethodCall()` and `addProperty()` append to existing lists; the bulk setters (`setMethodCalls()`, `setProperties()`) replace the entire list.

The caller must not invoke `create()` from within a configured method call and must not call `__destruct()` manually before `create()` completes.

### 6.2 Phase 2: `create()`

`ObjectFactory::create()` is the sole executor of the build sequence. By the time it runs, all configuration setters have been applied. `create()` performs these steps in order:

1. Resolve the class name: use `$className` if set (including the file only if the class is not yet loaded), otherwise diff `get_declared_classes()` around `include_once $classPath` and pick the first non-abstract class from the diff.
2. Reflect the resolved class via `ReflectionClass`. Return null (or throw) if the class is abstract or reflection fails.
3. Construct the object: call `ReflectionClass::newInstanceArgs($constructorArgs)` if constructor args are present, otherwise `ReflectionClass::newInstance()`.
4. Verify the type: if `$type` is set, call `checkType($object, $type)`. Return null (or throw) on mismatch.
5. Apply properties via `setProperty($object)`.
6. Call methods via `callMethods($object)`, dispatching each entry in `$methodCalls` in order with its registered arguments.
7. Reset all state by calling `__destruct()` explicitly.
8. Return the fully configured object.

The implementor must not modify the factory's configuration from within any method dispatched during step 6. Changes made to the factory during a dispatched method call modify state that is erased by `__destruct()` before those changes could have any effect.

### 6.3 Full Lifecycle Trace

```
// Phase 1: Configuration (caller chains setters)
$factory = new ObjectFactory()
  → setClassName(\app\models\User::class)             // store class name
  → setConstructorArgs([null])                        // pass null to User::__construct
  → setMethodCalls(['selectByID'])                    // call selectByID post-construction
  → setMethodArgs(['selectByID' => [42]])             // pass 42 to selectByID
  → setType(\model\Model::class)                      // enforce Model subtype

// Phase 2: Execution
create()
  → $classToInstantiate = 'app\models\User'           // className set; skip class diff
  → class_exists('app\models\User') → true            // no include needed
  → new ReflectionClass('app\models\User')
  → $reflection->isAbstract() → false                 // concrete class; proceed
  → $reflection->newInstanceArgs([null])              // construct: new User(null)
  → checkType($object, \model\Model::class)
      → $object instanceof Model → true               // type verified
  → setProperty($object)                              // $properties is empty; no-op
  → callMethods($object)
      → method_exists($object, 'selectByID') → true
      → $object->selectByID(42)                       // dispatch with args [42]
  → __destruct()                                      // all fields reset to zero
  → return $object                                    // User loaded with id=42
```

---

## 7. Error Handling

| **Scenario** | **Behaviour** | **Notes** |
|---|---|---|
| `setClassPath()` receives a path to a non-existent file | Throws `\Exception` immediately, regardless of `DEBUG`. | The only factory error that always throws; occurs before `create()` is reached. |
| `create()` called with neither `$className` nor `$classPath` set | Returns null; throws `\Exception("Could not determine class to instantiate...")` when `DEBUG` is true. | Silent failure in production. Ensure at least one of `setClassName()` or `setClassPath()` is called. |
| `$classPath` is set but the file declares only abstract classes | Returns null; throws `\Exception("No new class was declared in the file: ...")` when `DEBUG` is true. | Silent failure in production. The file was included but no concrete class was found in the class diff. |
| `ReflectionClass` fails to reflect the resolved class name | Returns null; throws a wrapped `\Exception` when `DEBUG` is true. | Occurs when the class name is malformed or not autoloaded after the include. |
| Resolved class is abstract (class-name path) | Returns null; throws `\Exception("Cannot create an instance of abstract class...")` when `DEBUG` is true. | Guards against an uncontrolled error from `ReflectionClass::newInstance()`. |
| Type check fails after construction | Returns null; throws `\Exception` when `DEBUG` is true. | The object has already been fully constructed, had properties set, and had methods called before the mismatch is discovered. |
| `setProperty()` targets a property that does not exist on a non-`Model` object | Skips the property silently; throws `\Exception` when `DEBUG` is true. | Silent failure in production. Verify property names before calling `setProperties()`. |
| `callMethods()` targets a method that does not exist on the object | Skips the method silently; throws `\Exception` when `DEBUG` is true. | Silent failure in production. Verify method names before calling `setMethodCalls()`. |
| `create()` throws before reaching the explicit `__destruct()` call | State is not cleared until PHP garbage-collects the instance. | Reusing the factory after a throw reuses stale configuration. Wrap the `create()` body in `try/finally` to guarantee cleanup. |
| `ObjectHandler::createObjectFromFile()` receives a path to a non-existent file | Always throws `\Exception("File not found: $filename")`. | No null-return path; `DEBUG` does not gate this throw, unlike `ObjectFactory` errors. |
| `ObjectHandler::createObjectFromFile()` file contains only abstract classes | Returns null silently. | Silent failure. The file was included successfully but produced no concrete class. |
| `ObjectHandler::createObjectFromFile()` called twice with the same path | Returns null on the second call because `include_once` skips re-include and the class diff is empty. | Silent failure. Use `ObjectFactory` with `setClassName()` for classes already in memory. |
| `ObjectCollection::add()` receives an object failing the strict type check | Throws `\InvalidArgumentException("Object must be an instance of {$type}.")`. | Always throws, regardless of `DEBUG`. |
| `ObjectCollection::setOrder()` receives a value other than `"asc"` or `"desc"` | Throws `\InvalidArgumentException('Order must be "asc" or "desc".')`. | Always throws, regardless of `DEBUG`. |
| `ObjectCollection::find()` called after `sortByKey()` rather than `sortByValue()` | Returns `$this->collection[$key] ?? null` using `$key` as a raw PHP array index, not a property name. | Almost certainly not the intended behaviour. Call `sortByValue()` before `find()` when searching by property value. |
| Property not found on object during sort or find | `getPropertyValue()` returns null silently. | Null propagates into comparisons where it is treated as lowest priority under `"asc"` order. Verify property names passed to `setKey()` and `setSortProperties()`. |

---

## 8. Known Limitations

### Architecture

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `$propertyAccessor` is declared as `?string` but stores a `callable` | Static analysis tools report a type error on every `setPropertyAccessor()` call and every `($accessor)(...)` invocation. IDE autocomplete and refactoring tools break for code paths touching this property. | Change the declaration to `private mixed $propertyAccessor = null` (PHP 8.0+) or use `/** @var callable|null */ private $propertyAccessor = null`. |
| `DEBUG` is a global constant rather than an injected dependency | There is no way to enable exception-throwing mode for a single factory call without affecting the entire application. Testing error paths in a production-configured environment is impossible. | Accept a `bool $debug = false` constructor parameter in `ObjectFactory` and use it alongside or instead of the global constant. |
| `create()` does not use `try/finally` to guarantee `__destruct()` runs | If `create()` throws before reaching the explicit `__destruct()` call, stale configuration persists on the instance until PHP garbage-collects it. Reusing the factory after a throw produces undefined behaviour. | Wrap the execution body in `try { ... } finally { $this->__destruct(); }`. |
| `ObjectHandler` accepts no constructor arguments | Any class with required constructor parameters cannot be instantiated via `ObjectHandler`. Callers must switch to `ObjectFactory` mid-implementation when requirements change. | Extend `createObjectFromFile(string $filename, mixed ...$args)` and forward `$args` to `ReflectionClass::newInstanceArgs()`. |

### Testing

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `ObjectFactory` uses `ReflectionClass` directly with no seam for substitution | Unit testing code that calls `ObjectFactory::create()` requires real class files present on disk. There is no interface to substitute a factory stub. | Extract an `IObjectFactory` interface and type-hint against it in consumers such as `Model::loadRelationObject()`. |
| `ObjectCollection::toArray()` returns the internal array by reference | Tests that call `toArray()` and mutate the returned array corrupt the collection's internal state for subsequent assertions in the same test. | Change `toArray()` to return a copy: `return array_values($this->collection)`. |

### Scalability

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `sortByValue()` uses `usort()` with a per-comparison closure | On collections of tens of thousands of objects the closure dispatch overhead is measurable. The precomputed `$values` map reduces property-lookup cost but not comparison dispatch cost. | For large collections, materialise a composite sort key per object and use `array_multisort`, matching the approach used by `sortByKey()`. |
| `add()` resets `$isSortedByValue` to false | A collection built incrementally and searched frequently must re-sort before every `find()` call, or falls back silently to index-access mode. | Maintain a secondary hash index keyed by a declared unique property for O(1) lookup without requiring a re-sort after every add. |

### Feature Gaps

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `ObjectCollection` has no `remove()` method | Removing an object requires calling `toArray()`, filtering externally, and rebuilding the collection from scratch, which loses all sort state and `$className` tracking. | Add `remove(object $object): self` using `array_filter` with `spl_object_id` comparison and resetting `$isSortedByValue`. |
| `ObjectCollection` has no `count()` method | Callers must write `count($collection->toArray())`, which unnecessarily exposes the internal array. | Add `count(): int` returning `count($this->collection)`. |
| `ObjectFactory` resets all state after every `create()` call | Building several objects of the same class requires re-configuring class name and type on every iteration. | Add a `reset(bool $keepClass = true): self` method that selectively clears only per-instance state (constructor args, method calls, properties) while retaining the class name and type. |

---

## 9. Usage Guide

### 9.1 Basic Object Creation by Class Name

```php
// Usage in any AWT service class

use object\ObjectFactory;
use app\models\User;

$factory = new ObjectFactory();
$user = $factory
    ->setClassName(User::class)
    ->setConstructorArgs([null])  // User::__construct(?int $id)
    ->create();

// $user is a User instance constructed with id=null
```

### 9.2 Creating an Object from a File Path

```php
// Usage when the class name is not known at compile time

use object\ObjectFactory;

$factory = new ObjectFactory();
$object = $factory
    ->setClassPath('/path/to/plugins/MyPlugin.php')
    ->create();

// First non-abstract class in MyPlugin.php is instantiated with no constructor args
```

When both a path and a name are needed because the class is not yet autoloaded:

```php
// Explicit class name takes precedence; file is included only if class is not yet in memory

use object\ObjectFactory;

$factory = new ObjectFactory();
$object = $factory
    ->setClassPath('/path/to/plugins/MyPlugin.php')
    ->setClassName('plugins\MyPlugin')
    ->create();
```

For the one-shot case with no configuration requirements:

```php
// Usage in a simple plugin loader

use object\ObjectHandler;

$plugin = ObjectHandler::createObjectFromFile('/path/to/plugins/MyPlugin.php');
// Returns first non-abstract class instance, constructed with no arguments
```

### 9.3 Type Checking at Creation Time

```php
// Enforce that the created object extends Model

use object\ObjectFactory;
use model\Model;

$factory = new ObjectFactory();
$model = $factory
    ->setClassName(\app\models\Product::class)
    ->setConstructorArgs([null])
    ->setType(Model::class)
    ->create();

if ($model === null) {
    // create() returned null: class does not extend Model, or instantiation failed.
    // Define DEBUG=true to receive an exception with the exact reason.
}
```

### 9.4 Calling Methods and Setting Properties After Construction

```php
// Load a model by ID using a post-construction method call

use object\ObjectFactory;
use model\Model;

$factory = new ObjectFactory();
$user = $factory
    ->setClassName(\app\models\User::class)
    ->setConstructorArgs([null])
    ->setMethodCalls(['selectByID'])
    ->setMethodArgs(['selectByID' => [42]])
    ->setType(Model::class)
    ->create();

// Equivalent to: $u = new User(null); $u->selectByID(42);
```

Setting multiple properties on the constructed object:

```php
// Assign public properties immediately after construction

use object\ObjectFactory;

$factory = new ObjectFactory();
$product = $factory
    ->setClassName(\app\models\Product::class)
    ->setConstructorArgs([null])
    ->setProperties(['name' => 'Widget', 'price' => 9.99])
    ->create();
```

### 9.5 Using `ObjectCollection`

```php
// Build a typed, sorted collection of User objects

use object\ObjectCollection;
use app\models\User;

$collection = new ObjectCollection();
$collection
    ->setStrictType(User::class)
    ->setKey('id')
    ->setOrder('asc');

foreach ($userRows as $row) {
    $user = new User(null);
    $user->fromArray($row);
    $collection->add($user);
}

$collection->sortByKey();

foreach ($collection->toArray() as $user) {
    echo $user->name . PHP_EOL;
}
```

### 9.6 Sorting and Binary Search

Single-property sort with binary search via `find()`:

```php
// Sort by username ascending, then find by value

use object\ObjectCollection;

$collection = new ObjectCollection();
// ... add objects ...

$collection
    ->setKey('username')
    ->setOrder('asc')
    ->sortByValue();  // must be sortByValue(), not sortByKey(), to enable binary search

$user = $collection->find('username', 'alice');
// Returns the object whose username === 'alice', or null
```

Multi-property sort with a domain-specific value map:

```php
// Sort tasks: open first, then in_progress, then closed; within each group by created_at asc

use object\ObjectCollection;

$collection = new ObjectCollection();
// ... add Task objects ...

$collection
    ->setSortProperties(['status', 'created_at'])
    ->setValueOrder([
        'status' => ['open' => 1, 'in_progress' => 2, 'closed' => 3],
    ])
    ->setOrder('asc')
    ->sortByValue();
```

Custom property accessor for objects without direct public properties:

```php
// Access properties stored inside a getData() return value

use object\ObjectCollection;

$collection = new ObjectCollection();
$collection->setPropertyAccessor(fn($obj, $prop) => $obj->getData()[$prop] ?? null);
// ... add objects, sort, find ...
```

### 9.7 Choosing Between `ObjectFactory` and `ObjectHandler`

| **Criterion** | **Use `ObjectFactory`** | **Use `ObjectHandler`** |
|---|---|---|
| Class name known at call time | Yes (`setClassName()`) | Not required |
| Constructor arguments needed | Yes | No (no-arg constructor only) |
| Post-construction method calls needed | Yes | No |
| Type verification needed | Yes | No |
| One-shot instantiation, no configuration | Possible but verbose | Yes |
| Class already in memory (autoloaded) | `setClassName()` alone | Not suitable; relies on class diff |
| Class available only in a specific file | `setClassPath()` + optionally `setClassName()` | `createObjectFromFile()` |

---

## 10. Glossary

| **Term** | **Definition** |
|---|---|
| `ObjectFactory` | The stateful fluent builder class in the `object` namespace that constructs, configures, and type-checks a single object per `create()` call, then resets its own state. |
| `ObjectHandler` | The static utility class in the `object` namespace that loads a PHP file and returns an instance of the first non-abstract class declared in it, with no constructor arguments and no post-construction configuration. |
| `ObjectCollection` | The general-purpose typed collection class in the `object` namespace that stores objects, enforces an optional strict type on additions, and provides single-property and multi-property sorting with configurable binary search. |
| Build lifecycle | The two-phase sequence of `ObjectFactory` usage: a configuration phase where fluent setters accumulate parameters, followed by an execution phase where `create()` resolves, constructs, validates, and configures the object. |
| Class diff | The technique used by `ObjectFactory::create()` and `ObjectHandler::createObjectFromFile()` to identify newly declared classes by comparing `get_declared_classes()` before and after an `include_once` call. |
| `DEBUG` constant | A global PHP boolean constant that gates whether factory errors throw `\Exception` (when true) or return null silently (when false or undefined). Must be defined in the application bootstrap. |
| Strict type | An `ObjectCollection` mode, enabled by `setStrictType(string $type)`, that causes `add()` to throw `\InvalidArgumentException` if the added object is not an `instanceof` the declared type. |
| `$isSortedByValue` | A private boolean flag on `ObjectCollection` set to true only by `sortByValue()`. Controls whether `find()` uses binary search (true) or legacy array-index access (false). Any call to `add()` resets it to false. |
| Value map | A per-property array supplied to `ObjectCollection::setValueOrder()` that maps property values to integer sort priorities, enabling domain-specific orderings independent of alphabetical or numeric comparison. |
| Property accessor | A callable registered via `ObjectCollection::setPropertyAccessor()` that replaces the built-in direct-property-then-getter resolution used during sorting and binary search. |
| `mapPriority` | The private `ObjectCollection` method that converts a property value to its integer sort priority using a registered value map. Returns `PHP_INT_MAX` for unmapped values, placing them last under ascending order. |
| Constructor args | The ordered array passed to `ObjectFactory::setConstructorArgs()` and forwarded to `ReflectionClass::newInstanceArgs()` at construction time. |
| Method args | The per-method argument map passed to `ObjectFactory::setMethodArgs()` and spread into each method call during `callMethods()`. Keyed by method name; values are ordered argument arrays. |

---

*End of document.*
