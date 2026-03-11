# Database System - Technical Reference

> **Applies to:** Framework Core · Database Layer · v1.0  
> **Namespace:** `database\`  
> **Last updated:** 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
   - 2.1 [Design Principles](#21-design-principles)
   - 2.2 [Component Map](#22-component-map)
   - 2.3 [Data Flow](#23-data-flow)
3. [Components](#3-components)
   - 3.1 [QueryPayload](#31-querypayload)
   - 3.2 [QueryBuilder](#32-querybuilder)
   - 3.3 [DatabaseProviderInterface](#33-databaseproviderinterface)
   - 3.4 [DatabaseProvider](#34-databaseprovider)
   - 3.5 [CacheInterface](#35-cacheinterface)
   - 3.6 [DbCache](#36-dbcache)
   - 3.7 [DatabaseManager](#37-databasemanager)
4. [Cache System](#4-cache-system)
   - 4.1 [How Cache Keys Work](#41-how-cache-keys-work)
   - 4.2 [Condition Index](#42-condition-index)
   - 4.3 [Invalidation Rules](#43-invalidation-rules)
   - 4.4 [Invalidation Decision Tree](#44-invalidation-decision-tree)
5. [Query Lifecycle](#5-query-lifecycle)
   - 5.1 [SELECT (Read)](#51-select-read)
   - 5.2 [INSERT (Create)](#52-insert-create)
   - 5.3 [UPDATE](#53-update)
   - 5.4 [DELETE](#54-delete)
6. [Usage Guide](#6-usage-guide)
   - 6.1 [Wiring the System](#61-wiring-the-system)
   - 6.2 [Basic CRUD](#62-basic-crud)
   - 6.3 [Joins and Ordering](#63-joins-and-ordering)
   - 6.4 [Pagination](#64-pagination)
7. [Placeholder Collision Prevention](#7-placeholder-collision-prevention)
8. [Error Handling](#8-error-handling)
9. [Extending the System](#9-extending-the-system)
   - 9.1 [Custom Cache Backend](#91-custom-cache-backend)
   - 9.2 [Adding a MongoDB Provider](#92-adding-a-mongodb-provider)
10. [Known Limitations](#10-known-limitations)
11. [Glossary](#11-glossary)

---

## 1. Overview

The database layer provides a fluent, chainable API for executing SQL queries against a relational database. It sits between application code and PDO, adding three capabilities that raw PDO does not provide:

- **Query building** - assemble SQL programmatically without string concatenation
- **Read-through caching** - serve repeated SELECTs from memory rather than the database
- **Condition-aware cache invalidation** - automatically evict stale cache entries when data changes, keyed on the exact column/value conditions that were used to fetch that data

The system is split into seven distinct classes. Each class has a single, clearly bounded responsibility. No class reaches into another's internals; all communication happens through interfaces or immutable value objects.

---

## 2. Architecture

### 2.1 Design Principles

The system is built around the five SOLID principles:

| Principle | How It Is Applied |
|---|---|
| **Single Responsibility** | `QueryBuilder` only builds SQL. `DatabaseProvider` only executes it. `DbCache` only manages caching. None of these overlap. |
| **Open / Closed** | New cache backends or database drivers can be added by implementing `CacheInterface` or `DatabaseProviderInterface` without modifying any existing class. |
| **Liskov Substitution** | Any implementation of `DatabaseProviderInterface` can replace `DatabaseProvider`. Any implementation of `CacheInterface` can replace `DbCache`. The facade does not care which concrete class it receives. |
| **Interface Segregation** | `DatabaseProviderInterface` exposes only `execute()` and `lastInsertId()`. `CacheInterface` exposes only `get()`, `set()`, `invalidate()`, and `invalidateTable()`. No implementation is forced to depend on methods it does not need. |
| **Dependency Inversion** | `DatabaseManager` depends on `DatabaseProviderInterface` and `CacheInterface` - abstractions - not on `DatabaseProvider` or `DbCache` directly. Dependencies are injected via the constructor. |

---

### 2.2 Component Map

```
┌─────────────────────────────────────────────────────────────┐
│                      Application Code                        │
└────────────────────────────┬────────────────────────────────┘
                             │  fluent API
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                     DatabaseManager                          │
│                       (Facade)                               │
│                                                              │
│  Delegates to:                                               │
│    QueryBuilder  ──────────────────────────────────────┐    │
│    DatabaseProviderInterface ──────────────────────┐   │    │
│    CacheInterface  ─────────────────────────────┐  │   │    │
└─────────────────────────────────────────────────│──│───│────┘
                                                  │  │   │
              ┌───────────────────────────────────┘  │   │
              ▼                                       │   │
┌─────────────────────────┐      ┌────────────────────┘   │
│       DbCache           │      │  DatabaseProvider       │
│  (CacheInterface impl.) │      │  (ProviderInterface     │
│                         │      │   impl.)                │
│  vfs Cache              │      │  PDO                    │
│  TransientStorage       │      │                         │
└─────────────────────────┘      └────────────────────────┘
                                                            │
                                                            ▼
                                              ┌─────────────────────┐
                                              │     QueryBuilder     │
                                              │                      │
                                              │  Produces:           │
                                              │  QueryPayload        │
                                              │  (immutable VO)      │
                                              └─────────────────────┘
```

---

### 2.3 Data Flow

Every operation - read or write - passes through the same pipeline:

```
Application
    │
    │  1. Fluent calls: ->table()->where()->select()
    ▼
DatabaseManager (Facade)
    │
    │  2. Delegates chain to QueryBuilder
    ▼
QueryBuilder
    │
    │  3. buildSelect() / buildInsert() / buildUpdate() / buildDelete()
    │     Returns a QueryPayload (immutable: sql, bindings, table, conditions)
    ▼
QueryPayload
    │
    │  4a. On SELECT:  DatabaseManager checks CacheInterface first
    │  4b. On CUD:     DatabaseManager calls DatabaseProviderInterface directly
    ▼
CacheInterface / DatabaseProviderInterface
    │
    │  5. Result returned up the chain to application code
    │     On SELECT miss: result is stored in cache before returning
    │     On CUD:         cache is invalidated for the affected table
    ▼
Application receives array|bool|int
```

---

## 3. Components

### 3.1 QueryPayload

**File:** `QueryPayload.php`  
**Type:** Final class (immutable value object)

Carries everything needed to execute one query. Once constructed, its properties cannot be changed. It is passed between `QueryBuilder`, `DatabaseManager`, `DatabaseProvider`, and `CacheInterface` without any of them needing to know about the others.

```php
final class QueryPayload
{
    public function __construct(
        public readonly string $sql,         // Parameterised SQL
        public readonly array  $bindings,    // Placeholder → value
        public readonly string $table,       // Primary table name
        public readonly array  $conditions,  // Raw WHERE column → value pairs
    ) {}
}
```

**Why `conditions` is separate from `bindings`:**  
`$bindings` uses PDO-style placeholders as keys (`:name => 'Alice'`). `$conditions` uses plain column names as keys (`name => 'Alice'`). The cache layer needs the plain form for its overlap comparison - it does not use PDO and has no concept of placeholders.

---

### 3.2 QueryBuilder

**File:** `QueryBuilder.php`  
**Type:** Stateful builder (reset between operations)

Assembles SQL strings from fluent method calls and emits `QueryPayload` objects. It never opens a connection, never executes anything, and never touches the cache.

**Public API:**

| Method | Purpose |
|---|---|
| `table(string $name)` | Set the target table |
| `insert(array $data)` | Prepare INSERT column/value pairs |
| `select(array $columns)` | Set the SELECT column list |
| `join(string $table, string $on, string $type)` | Append a JOIN clause |
| `where(array $conditions, bool $useNot, string $conjunction)` | Build a WHERE clause |
| `like(array $conditions, bool $useNot)` | Build a WHERE … LIKE clause |
| `orderBy(string $column, string $direction)` | Append an ORDER BY expression |
| `buildSelect(?int $limit, ?int $offset)` | Emit a SELECT `QueryPayload` |
| `buildInsert()` | Emit an INSERT `QueryPayload` |
| `buildUpdate(array $data)` | Emit an UPDATE `QueryPayload` |
| `buildDelete()` | Emit a DELETE `QueryPayload` (throws if no WHERE) |
| `reset()` | Clear all internal state |

**State management:**  
`QueryBuilder` is stateful between calls in the same chain. `DatabaseManager` calls `reset()` immediately after every `build*()` call, ensuring that leftover state from one operation never bleeds into the next.

---

### 3.3 DatabaseProviderInterface

**File:** `DatabaseProviderInterface.php`  
**Type:** Interface

The contract any database driver must fulfil. Deliberately minimal - only two methods.

```php
interface DatabaseProviderInterface
{
    public function execute(string $sql, array $bindings = []): PDOStatement;
    public function lastInsertId(): int;
}
```

`DatabaseManager` depends on this interface, not on any concrete class. Swap the concrete implementation in the constructor and the entire rest of the system is unaffected.

---

### 3.4 DatabaseProvider

**File:** `DatabaseProvider.php`  
**Type:** Concrete class implementing `DatabaseProviderInterface`

Manages the PDO connection and executes statements. It is the **only** class in the system with direct access to the database.

**Connection reuse:**  
The PDO instance is stored in the global `$shared['DBEngine']['PDO']` registry. On the first instantiation within a request, a new PDO connection is created and stored. Every subsequent instantiation within the same request reuses the stored connection. This ensures that no matter how many times `DatabaseManager` is constructed during a request, exactly one connection is opened.

**Correct PDO attribute configuration:**

```php
$pdo->setAttribute(PDO::ATTR_ERRMODE,    PDO::ERRMODE_EXCEPTION);
$pdo->setAttribute(PDO::ATTR_PERSISTENT, true);
```

> **Note:** The original `DatabaseManager` passed `PDO::ERRMODE_EXCEPTION` as the *value* of `PDO::ATTR_PERSISTENT`, which is incorrect. These are now set as two separate `setAttribute()` calls.

**Type-aware binding:**  
Integer values are bound with `PDO::PARAM_INT`; all other values with `PDO::PARAM_STR`. This ensures proper query plan hints in the database engine.

**Error handling:**  
On failure, a `RuntimeException` is thrown rather than calling `die()`, allowing calling code (controllers, middleware, error handlers) to decide how to respond.

---

### 3.5 CacheInterface

**File:** `CacheInterface.php`  
**Type:** Interface

```php
interface CacheInterface
{
    public function get(string $table, string $query): array|false;
    public function set(string $table, string $query, array $result, array $conditions): void;
    public function invalidate(string $table, array $cudConditions): void;
    public function invalidateTable(string $table): void;
}
```

The `$conditions` parameter on `set()` and `$cudConditions` on `invalidate()` are the critical addition over a simple key-value cache. They carry the raw `column => value` WHERE pairs, enabling the overlap-based invalidation logic described in [Section 4](#4-cache-system).

---

### 3.6 DbCache

**File:** `DbCache.php`  
**Type:** Concrete class implementing `CacheInterface`

Backed by the vfs `Cache` (result storage) and `TransientStorage` (condition index). See [Section 4](#4-cache-system) for a full explanation of its invalidation strategy.

---

### 3.7 DatabaseManager

**File:** `DatabaseManager.php`  
**Type:** Facade

The only class application code interacts with directly. Exposes the same fluent API as the original `DatabaseManager` but contains no business logic of its own. Its constructor accepts all three dependencies via injection:

```php
public function __construct(
    private readonly DatabaseProviderInterface $provider,
    private readonly QueryBuilder              $builder,
    private readonly CacheInterface            $cache,
) {}
```

**Responsibilities of the facade:**

- Forward fluent calls to `QueryBuilder`
- On `get()`: check cache first; on miss, execute via provider, store result in cache
- On `executeInsert()`, `update()`, `delete()`: execute via provider, then trigger cache invalidation
- Expose `getLastQuery()` and debug trace output

---

## 4. Cache System

### 4.1 How Cache Keys Work

Each cached entry is identified by two pieces of information:

- **Pool (table name):** Groups all cached queries for one table together, making table-level invalidation efficient.
- **Key (full SQL string):** The exact parameterised SQL string produced by `QueryBuilder`. Two queries with different columns, JOINs, or WHERE clauses produce different keys and are cached independently.

Example:

```
Pool: "users"
Key:  "SELECT id, name FROM users WHERE status = :status ORDER BY name ASC"
```

---

### 4.2 Condition Index

Alongside each cached result, `DbCache` maintains a **condition index** file per table, stored by `TransientStorage` at:

```
cache / {table} / linked_conditions.php
```

The file returns a PHP array mapping each cached SQL key to the raw WHERE conditions that produced it:

```php
<?php return [
    'SELECT * FROM users WHERE status = :status' => [
        'status' => 'active',
    ],
    'SELECT * FROM users WHERE name = :name AND role = :role' => [
        'name' => 'Alice',
        'role' => 'editor',
    ],
    'SELECT * FROM users' => [],   // full-table scan - no WHERE
];
```

The empty array for the full-table scan is significant: see the invalidation rules below.

---

### 4.3 Invalidation Rules

When a CUD operation completes, `DatabaseManager` calls:

```php
$this->cache->invalidate($payload->table, $payload->conditions);
```

`DbCache::invalidate()` iterates the condition index and applies three rules to decide whether each cached query should be evicted:

**Rule 1 - Bulk CUD (no WHERE clause):**  
If `$cudConditions` is empty, the mutation is unscoped. Every cached query for this table is evicted without inspection.

```
UPDATE users SET last_login = NOW()
→ $cudConditions = []
→ All cached users queries evicted
```

**Rule 2 - Full-table scan always evicted:**  
A SELECT that was cached without any WHERE conditions (`$cachedConditions = []`) is always stale after any mutation to the same table, regardless of how narrow the mutation's WHERE clause is.

```
Cached: SELECT * FROM users   (no WHERE → $cachedConditions = [])
CUD:    UPDATE users SET role = 'admin' WHERE id = 5
→ The unscoped SELECT is evicted because it may include the affected row
```

**Rule 3 - Condition overlap:**  
A conditional SELECT is evicted only when at least one `column = value` pair from the CUD's WHERE clause matches a pair in the cached SELECT's conditions.

```
Cached: SELECT * FROM users WHERE name = 'Alice'
CUD:    UPDATE users SET email = '...' WHERE name = 'Alice'
→ 'name' = 'Alice' overlaps → evicted ✓

Cached: SELECT * FROM users WHERE name = 'Bob'
CUD:    UPDATE users SET email = '...' WHERE name = 'Alice'
→ No overlap → not evicted ✓
```

---

### 4.4 Invalidation Decision Tree

```
invalidate(table, cudConditions)
         │
         ├─ cudConditions is empty?
         │        │
         │        └─ YES → evict ALL cached queries for this table
         │
         └─ NO → for each cached query:
                     │
                     ├─ cachedConditions is empty (full-table scan)?
                     │        └─ YES → evict
                     │
                     └─ NO → any column+value overlaps with cudConditions?
                                  ├─ YES → evict
                                  └─ NO  → keep
```

---

## 5. Query Lifecycle

### 5.1 SELECT (Read)

```
->table('users')->select(['id','name'])->where(['status'=>'active'])->get()
```

```
1. DatabaseManager forwards chain to QueryBuilder
2. DatabaseManager calls builder->buildSelect()
   → Returns QueryPayload { sql, bindings, table: 'users', conditions: ['status'=>'active'] }
3. builder->reset()
4. cache->get('users', $sql)
   ├─ HIT  → return cached array immediately (no DB call)
   └─ MISS → continue
5. provider->execute($sql, $bindings)
6. stmt->fetchAll(PDO::FETCH_ASSOC) → $result
7. stmt->closeCursor()
8. cache->set('users', $sql, $result, ['status'=>'active'])
   ├─ Stores rows in vfs Cache pool
   └─ Updates linked_conditions.php index
9. return $result
```

---

### 5.2 INSERT (Create)

```
->table('users')->insert(['name'=>'Bob','role'=>'editor'])->executeInsert()
```

```
1. DatabaseManager forwards chain to QueryBuilder
2. DatabaseManager calls builder->buildInsert()
   → Returns QueryPayload { sql, bindings, table: 'users', conditions: [] }
3. builder->reset()
4. provider->execute($sql, $bindings)
5. provider->lastInsertId() → $id
6. cache->invalidate('users', [])
   → cudConditions is empty → all cached users queries evicted
7. return $id
```

---

### 5.3 UPDATE

```
->table('users')->where(['name'=>'Alice'])->update(['role'=>'admin'])
```

```
1. DatabaseManager forwards chain to QueryBuilder
2. DatabaseManager calls builder->buildUpdate(['role'=>'admin'])
   → SET bindings prefixed: [':set_role' => 'admin']
   → WHERE bindings:        [':name'     => 'Alice']
   → conditions:            ['name'      => 'Alice']
   → Returns QueryPayload
3. builder->reset()
4. provider->execute($sql, $bindings)
5. cache->invalidate('users', ['name' => 'Alice'])
   → Evicts all cached queries whose conditions overlap with name='Alice'
   → Evicts all full-table-scan queries for 'users'
   → Preserves cached queries with no overlap (e.g. WHERE name='Bob')
6. return (rowCount > 0)
```

---

### 5.4 DELETE

```
->table('users')->where(['id'=>42])->delete()
```

```
1. DatabaseManager forwards chain to QueryBuilder
2. DatabaseManager calls builder->buildDelete()
   → Throws LogicException if whereClause is empty (safety guard)
   → Returns QueryPayload { conditions: ['id' => 42] }
3. builder->reset()
4. provider->execute($sql, $bindings)
5. cache->invalidate('users', ['id' => 42])
6. return (rowCount > 0)
```

---

## 6. Usage Guide

### 6.1 Wiring the System

Dependencies are injected manually or via your framework's container:

```php
use database\{DatabaseManager, DatabaseProvider, QueryBuilder, DbCache};

$db = new DatabaseManager(
    provider: new DatabaseProvider(),
    builder:  new QueryBuilder(),
    cache:    new DbCache(),
);
```

With a DI container (e.g. PHP-DI):

```php
$container->bind(DatabaseProviderInterface::class, DatabaseProvider::class);
$container->bind(CacheInterface::class, DbCache::class);
// DatabaseManager is auto-wired
```

---

### 6.2 Basic CRUD

**Select all active users:**
```php
$users = $db->table('users')
    ->select(['id', 'name', 'email'])
    ->where(['status' => 'active'])
    ->get();
```

**Select with OR conjunction:**
```php
$results = $db->table('posts')
    ->select(['*'])
    ->where(['status' => 'draft', 'status' => 'pending'], false, 'OR')
    ->get();
```

**Select with NOT:**
```php
$results = $db->table('users')
    ->select(['id', 'name'])
    ->where(['role' => 'banned'], useNot: true)
    ->get();
```

**Insert a record:**
```php
$newId = $db->table('users')
    ->insert([
        'name'  => 'Alice',
        'email' => 'alice@example.com',
        'role'  => 'editor',
    ])
    ->executeInsert();
```

**Update a record:**
```php
$success = $db->table('users')
    ->where(['name' => 'Alice'])
    ->update(['role' => 'admin']);
```

**Delete a record:**
```php
$success = $db->table('users')
    ->where(['id' => 42])
    ->delete();
```

**LIKE search:**
```php
$results = $db->table('posts')
    ->select(['id', 'title'])
    ->like(['title' => '%database%'])
    ->get();
```

---

### 6.3 Joins and Ordering

```php
$results = $db->table('posts')
    ->select(['posts.id', 'posts.title', 'users.name AS author'])
    ->join('users', 'posts.user_id = users.id', 'LEFT')
    ->where(['posts.status' => 'published'])
    ->orderBy('posts.created_at', 'DESC')
    ->get();
```

---

### 6.4 Pagination

```php
$page     = 3;
$perPage  = 20;
$offset   = ($page - 1) * $perPage;

$results = $db->table('articles')
    ->select(['*'])
    ->where(['category' => 'tech'])
    ->orderBy('published_at', 'DESC')
    ->get(limit: $perPage, offset: $offset);
```

---

## 7. Placeholder Collision Prevention

A subtle but critical issue arises when the same column name appears in both the `SET` and `WHERE` clauses of an UPDATE query. Consider:

```sql
UPDATE users SET name = :name WHERE name = :name
```

Both placeholders are `:name` but must carry different values - the new value and the old value respectively. With a naive implementation both bindings would collide in the array and one would be silently overwritten.

`QueryBuilder::buildUpdate()` prevents this by prefixing all SET bindings with `set_`:

```php
// SET clause bindings:
[':set_name' => 'Bob']

// WHERE clause bindings:
[':name' => 'Alice']
```

The resulting SQL is:

```sql
UPDATE users SET name = :set_name WHERE name = :name
```

Both bindings coexist in the array and are bound to the correct values independently.

---

## 8. Error Handling

| Scenario | Behaviour |
|---|---|
| PDO connection failure | `RuntimeException` thrown with original `PDOException` as previous |
| Query execution failure (DEBUG on) | `RuntimeException` with SQL and error message |
| Query execution failure (DEBUG off) | `PDOException` re-thrown (let framework handle) |
| DELETE without WHERE clause | `LogicException` thrown by `QueryBuilder::buildDelete()` |
| INSERT column/value count mismatch | `InvalidArgumentException` thrown by `QueryBuilder::buildInsert()` |

All exceptions preserve the original exception as their `$previous` argument, so full stack traces are available regardless of whether you catch the outer or inner exception.

---

## 9. Extending the System

### 9.1 Custom Cache Backend

To replace the vfs flat-file cache with Redis (recommended for multi-worker production environments):

```php
use database\CacheInterface;
use Redis;

class RedisCache implements CacheInterface
{
    private Redis $redis;
    private int   $ttl;

    public function __construct(Redis $redis, int $ttl = 300)
    {
        $this->redis = $redis;
        $this->ttl   = $ttl;
    }

    public function get(string $table, string $query): array|false
    {
        $raw = $this->redis->get($this->key($table, $query));
        return $raw !== false ? json_decode($raw, true) : false;
    }

    public function set(string $table, string $query, array $result, array $conditions): void
    {
        $this->redis->setex($this->key($table, $query), $this->ttl, json_encode($result));
        $this->redis->hSet("index:{$table}", $query, json_encode($conditions));
    }

    public function invalidate(string $table, array $cudConditions): void
    {
        $index = $this->redis->hGetAll("index:{$table}");
        foreach ($index as $query => $raw) {
            $cached = json_decode($raw, true);
            if ($this->shouldInvalidate($cached, $cudConditions)) {
                $this->redis->del($this->key($table, $query));
                $this->redis->hDel("index:{$table}", $query);
            }
        }
    }

    public function invalidateTable(string $table): void
    {
        $index = $this->redis->hGetAll("index:{$table}");
        foreach (array_keys($index) as $query) {
            $this->redis->del($this->key($table, $query));
        }
        $this->redis->del("index:{$table}");
    }

    private function key(string $table, string $query): string
    {
        return "dbcache:{$table}:" . md5($query);
    }

    private function shouldInvalidate(array $cached, array $cud): bool
    {
        if (empty($cud) || empty($cached)) return true;
        foreach ($cud as $col => $val) {
            if (isset($cached[$col]) && $cached[$col] == $val) return true;
        }
        return false;
    }
}
```

Wire it in place of `DbCache` with no other changes:

```php
$db = new DatabaseManager(
    provider: new DatabaseProvider(),
    builder:  new QueryBuilder(),
    cache:    new RedisCache($redisInstance, ttl: 600),
);
```

---

### 9.2 Adding a MongoDB Provider

The current `DatabaseProviderInterface` is SQL-coupled (returns `PDOStatement`). To support MongoDB properly, the interface would need to be generalised to neutral operation descriptors, and `QueryBuilder` would need a `MongoQueryBuilder` counterpart that produces filter arrays rather than SQL strings. `CacheInterface` and `DbCache` require **no changes** - they are already fully database-agnostic.

See the architecture discussion for a full migration plan.

---

## 10. Known Limitations

| Limitation | Impact | Workaround |
|---|---|---|
| Flat-file condition index (`linked_conditions.php`) | Read + rewrite on every `set()` and `invalidate()` call; bottleneck on write-heavy tables | Replace `DbCache` with a Redis-backed implementation |
| No transaction support | Multi-step operations cannot be rolled back atomically | Add `beginTransaction()`, `commit()`, `rollback()` to `DatabaseProviderInterface` |
| Single WHERE clause per query | Calling `where()` twice overwrites the first clause | Use the `$conjunction` parameter or build conditions as a single array |
| Cache stampede | Cold cache under high concurrency sends all workers to the DB simultaneously | Add a mutex/lock in `CacheInterface::get()` before `provider->execute()` |
| No per-table TTL configuration | All cached entries share the same expiry policy | Extend `CacheInterface` with a `setTtl(string $table, int $seconds)` method |
| SQL-only | `DatabaseProviderInterface` returns `PDOStatement`; incompatible with NoSQL drivers | Generalise the interface as described in [Section 9.2](#92-adding-a-mongodb-provider) |

---

## 11. Glossary

| Term | Definition |
|---|---|
| **Facade** | A class that provides a simplified interface to a larger body of code, delegating all actual work to its collaborators. `DatabaseManager` is the facade here. |
| **Value Object** | An immutable object whose identity is defined entirely by its values, not by a reference. `QueryPayload` is the value object here. |
| **CUD** | Create, Update, Delete - any operation that mutates data. Used throughout to describe the class of operations that trigger cache invalidation. |
| **Cache condition index** | The per-table file (`linked_conditions.php`) that maps each cached SQL key to the raw WHERE conditions that produced it. |
| **Condition overlap** | The rule by which a cached SELECT is invalidated: if at least one `column = value` pair from the CUD's WHERE clause matches the SELECT's cached conditions, the entry is evicted. |
| **Full-table scan** | A SELECT query with no WHERE clause. It is always evicted after any CUD on the same table because its result set may include any affected row. |
| **Stampede** | A situation where a large number of concurrent requests all miss the cache simultaneously and all hit the database at once, causing a spike in load. |
| **Placeholder collision** | A bug where two different values for the same logical column compete for the same PDO placeholder key, causing one to silently overwrite the other. |
| **Dependency injection** | A technique where a class receives its dependencies from outside (constructor, setter, etc.) rather than creating them itself, enabling substitution and testability. |

---
