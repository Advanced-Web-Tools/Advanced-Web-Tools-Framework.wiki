# Schema Creator System — Technical Reference

> **Applies to:** Framework Core · Schema Management Layer · v1.0  
> **Namespace:** `database\creator\`  
> **Depends on:** Database System (DatabaseManager, IProvider, DatabaseProvider)  
> **Last updated:** 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
   - 2.1 [Design Principles](#21-design-principles)
   - 2.2 [Component Map](#22-component-map)
   - 2.3 [Separation of DDL and DML](#23-separation-of-ddl-and-dml)
3. [Components](#3-components)
   - 3.1 [ColumnDefinition](#31-columndefinition)
   - 3.2 [ColumnSQLBuilder](#32-columnsqlbuilder)
   - 3.3 [ColumnCreator](#33-columncreator)
   - 3.4 [ITableSchemaProvider](#34-itableschemaprovider)
   - 3.5 [TableSchemaProvider](#35-tableschemaprovider)
   - 3.6 [ITableRegistry](#36-itableregistry)
   - 3.7 [TableRegistry](#37-tableregistry)
   - 3.8 [TableWizard](#38-tablewizard)
4. [Column Types Reference](#4-column-types-reference)
   - 4.1 [Numeric Types](#41-numeric-types)
   - 4.2 [String Types](#42-string-types)
   - 4.3 [Date and Time Types](#43-date-and-time-types)
   - 4.4 [Special Types](#44-special-types)
5. [Column Modifiers Reference](#5-column-modifiers-reference)
6. [SQL Generation](#6-sql-generation)
   - 6.1 [Column Definition Clause](#61-column-definition-clause)
   - 6.2 [Foreign Key Clause](#62-foreign-key-clause)
   - 6.3 [Index Statement](#63-index-statement)
   - 6.4 [DEFAULT Value Quoting](#64-default-value-quoting)
7. [Operation Lifecycles](#7-operation-lifecycles)
   - 7.1 [createTable()](#71-createtable)
   - 7.2 [addColumnToTable()](#72-addcolumntotable)
   - 7.3 [modifyColumn()](#73-modifycolumn)
   - 7.4 [renameColumn()](#74-renamecolumn)
   - 7.5 [dropColumn()](#75-dropcolumn)
   - 7.6 [dropTable()](#76-droptable)
   - 7.7 [renameTable()](#77-renametable)
8. [The Schema Registry](#8-the-schema-registry)
   - 8.1 [Why It Exists](#81-why-it-exists)
   - 8.2 [Registry Tables](#82-registry-tables)
   - 8.3 [Registry and the Cache](#83-registry-and-the-cache)
9. [Usage Guide](#9-usage-guide)
   - 9.1 [Wiring the System](#91-wiring-the-system)
   - 9.2 [Creating a Table](#92-creating-a-table)
   - 9.3 [Altering an Existing Table](#93-altering-an-existing-table)
   - 9.4 [Indexes](#94-indexes)
   - 9.5 [Foreign Keys](#95-foreign-keys)
   - 9.6 [Dropping Schema Objects](#96-dropping-schema-objects)
10. [Foreign Key Correctness](#10-foreign-key-correctness)
11. [Error Handling](#11-error-handling)
12. [Extending the System](#12-extending-the-system)
    - 12.1 [Custom Schema Provider](#121-custom-schema-provider)
    - 12.2 [Custom Registry Backend](#122-custom-registry-backend)
13. [Known Limitations](#13-known-limitations)
14. [Glossary](#14-glossary)

---

## 1. Overview

The Schema Creator system provides a fluent, type-safe API for defining and managing database schema objects — tables, columns, indexes, and foreign key constraints — at runtime.

It is used by framework packages and plugins during their installation and upgrade routines to provision the tables they require, and by the framework core to manage its own internal schema.

Three capabilities distinguish it from issuing raw DDL strings:

- **Fluent column definitions** — column types, constraints, and modifiers are expressed in PHP method calls rather than SQL strings, preventing syntax errors and making definitions readable.
- **Registry synchronisation** — every schema change is reflected in the `awt_table` and `awt_table_structure` registry tables automatically, keeping the framework's internal schema map in sync with the real database.
- **Correct multi-statement DDL** — operations that naively appear to be one SQL statement (adding a column with a foreign key) are automatically split into the correct sequence of separate statements.

---

## 2. Architecture

### 2.1 Design Principles

| Principle | How It Is Applied |
|---|---|
| **Single Responsibility** | `ColumnDefinition` holds state. `ColumnSQLBuilder` generates SQL. `ColumnCreator` provides the fluent API. `TableSchemaProvider` executes DDL. `TableRegistry` manages registry data. `TableWizard` orchestrates them. No class does more than one of these things. |
| **Open / Closed** | New DDL backends or registry backends can be added by implementing `ITableSchemaProvider` or `ITableRegistry` without modifying any existing class. |
| **Liskov Substitution** | Any implementation of `ITableSchemaProvider` can replace `TableSchemaProvider`. Any implementation of `ITableRegistry` can replace `TableRegistry`. `TableWizard` is unaffected by the swap. |
| **Interface Segregation** | `ITableSchemaProvider` exposes only `executeDDL()`. `ITableRegistry` covers only registry reads and writes. Neither interface is burdened with methods its implementors do not need. |
| **Dependency Inversion** | `TableWizard` depends on `ITableSchemaProvider` and `ITableRegistry` — abstractions — not on the concrete classes. All dependencies are injected via the constructor. |

---

### 2.2 Component Map

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Application Code                            │
│                    (packages, plugins, migrations)                   │
└─────────────────────────────────┬───────────────────────────────────┘
                                  │  fluent API
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                           TableWizard                                │
│                            (Facade)                                  │
│                                                                      │
│   Delegates to:                                                      │
│     ITableSchemaProvider  ─────────────────────────────────────┐    │
│     ITableRegistry        ──────────────────────────────────┐  │    │
│     ColumnSQLBuilder      ───────────────────────────────┐  │  │    │
└──────────────────────────────────────────────────────────│──│──│────┘
                                                           │  │  │
              ┌────────────────────────────────────────────┘  │  │
              ▼                                                │  │
┌──────────────────────────┐     ┌──────────────────────────┐ │  │
│    ColumnSQLBuilder      │     │    TableSchemaProvider   │ │  │
│                          │     │  (ITableSchemaProvider)  │ │  │
│  buildColumnSQL()        │     │                          │ │  │
│  buildForeignKeySQL()    │     │  executeDDL()            │ │  │
│  buildIndexSQL()         │     │    └── IProvider         │ │  │
└──────────────────────────┘     │         └── PDO          │ │  │
              ▲                  └──────────────────────────┘ │  │
              │                                               │  │
┌─────────────────────────┐      ┌──────────────────────────┐ │  │
│     ColumnCreator        │      │      TableRegistry       │◄┘  │
│      (Facade)            │      │    (ITableRegistry)      │    │
│                          │      │                          │    │
│  Fluent type factories   │      │  awt_table               │    │
│  Modifier chain          │      │  awt_table_structure     │    │
│  build() → ColumnDefinition│   │    └── DatabaseManager   │◄───┘
└─────────────────────────┘      └──────────────────────────┘
              │ build()
              ▼
┌─────────────────────────┐
│    ColumnDefinition     │
│   (Immutable Value Object)│
└─────────────────────────┘
```

---

### 2.3 Separation of DDL and DML

The database layer uses two entirely separate execution paths:

**DML** (SELECT, INSERT, UPDATE, DELETE) flows through `IProvider::execute()`, which accepts a parameterised SQL string and a bindings array, and returns a `PDOStatement`.

**DDL** (CREATE TABLE, ALTER TABLE, DROP TABLE, CREATE INDEX) flows through `ITableSchemaProvider::executeDDL()`, which accepts a complete SQL string with no bindings. DDL statements cannot be parameterised — table and column names are not bindable placeholders in PDO.

This separation means `TableWizard` never touches `IProvider` directly. DDL execution is fully encapsulated in `TableSchemaProvider`.

---

## 3. Components

### 3.1 ColumnDefinition

**File:** `ColumnDefinition.php`  
**Type:** Final class (immutable value object)

Carries the complete specification of a single column after the fluent chain on `ColumnCreator` has been finalised. All properties are `readonly` — once constructed, the object cannot be changed.

`ColumnDefinition` is the contract between `ColumnCreator` (which builds it) and `ColumnSQLBuilder` (which reads it). No other class should construct instances directly.

**Properties:**

| Property | Type | Description |
|---|---|---|
| `$name` | `string` | Column name. |
| `$type` | `string` | SQL type keyword: INT, VARCHAR, TEXT, etc. |
| `$length` | `string` | Length/precision qualifier. Empty when the type does not accept one. |
| `$nullable` | `bool` | When true, emits NULL; when false, emits NOT NULL. |
| `$default` | `string` | Default value expression. Empty means no DEFAULT clause. |
| `$defaultAsDefined` | `bool` | When true, the default is emitted verbatim without quoting. |
| `$autoIncrement` | `bool` | Adds AUTO_INCREMENT to the column definition. |
| `$unsigned` | `bool` | Adds UNSIGNED to numeric type definitions. |
| `$index` | `string` | Inline index type: PRIMARY, UNIQUE, INDEX, or empty. |
| `$comment` | `string` | Column comment stored in the schema. Empty means no COMMENT clause. |
| `$after` | `string` | When set, appends AFTER \`column\` for ALTER TABLE positioning. |
| `$enumValues` | `array` | Ordered list of allowed values for ENUM and SET columns. |
| `$foreignKeyTable` | `?string` | Target table for a FOREIGN KEY constraint, or null. |
| `$foreignKeyColumn` | `?string` | Target column for a FOREIGN KEY constraint, or null. |
| `$onDelete` | `?string` | ON DELETE action. |
| `$onUpdate` | `?string` | ON UPDATE action. |

---

### 3.2 ColumnSQLBuilder

**File:** `ColumnSQLBuilder.php`  
**Type:** Stateless service class

Generates SQL fragments from `ColumnDefinition` objects. It holds no state of its own — every method is a pure transformation of the definition it receives. The same instance can safely generate SQL for many definitions in sequence.

**Public API:**

| Method | Returns | Description |
|---|---|---|
| `buildColumnSQL(ColumnDefinition $def)` | `string` | The column clause for CREATE TABLE or ALTER TABLE ADD/MODIFY COLUMN. |
| `buildForeignKeySQL(ColumnDefinition $def)` | `?string` | The FOREIGN KEY … REFERENCES … clause, or null when no FK is defined. |
| `buildIndexSQL(string $table, ColumnDefinition $def)` | `?string` | A standalone CREATE INDEX statement for INDEX-typed columns, or null. |

`ColumnCreator` holds a `ColumnSQLBuilder` instance and delegates `generateColumnSQL()` and `generateForeignKeySQL()` to it. `TableWizard` holds its own instance and uses all three methods during table and column operations.

---

### 3.3 ColumnCreator

**File:** `ColumnCreator.php`  
**Type:** Stateful fluent builder (facade)

Exposes the public API for defining columns. Every static factory method returns a new `ColumnCreator` instance pre-configured with the chosen type. Modifier methods chain onto that instance to add constraints, defaults, indexes, and foreign keys.

All internal state is mutable during the chain. Calling `build()` seals the state into an immutable `ColumnDefinition`. SQL generation delegates to `ColumnSQLBuilder` via `generateColumnSQL()` and `generateForeignKeySQL()`. No SQL logic lives in `ColumnCreator` itself.

**Static factory methods:** See [Section 4 — Column Types Reference](#4-column-types-reference).

**Modifier methods:** See [Section 5 — Column Modifiers Reference](#5-column-modifiers-reference).

---

### 3.4 ITableSchemaProvider

**File:** `interface/ITableSchemaProvider.php`  
**Type:** Interface

Contract for executing DDL statements. Deliberately minimal — one method.

```php
interface ITableSchemaProvider
{
    public function executeDDL(string $sql): bool;
}
```

`TableWizard` depends on this interface, not on `TableSchemaProvider` directly. Replace the concrete implementation in the constructor and `TableWizard` is entirely unaffected.

---

### 3.5 TableSchemaProvider

**File:** `TableSchemaProvider.php`  
**Type:** Concrete class implementing `ITableSchemaProvider`

Receives a complete DDL string from `TableWizard` and executes it via `IProvider::execute()` with an empty bindings array. It never constructs SQL itself; that responsibility belongs to `TableWizard` and `ColumnSQLBuilder`.

```php
public function executeDDL(string $sql): bool
{
    $stmt = $this->provider->execute($sql, []);
    $stmt->closeCursor();
    return true;
}
```

The empty bindings array is intentional and correct. DDL statements use no PDO placeholders because table and column names cannot be bound as values.

---

### 3.6 ITableRegistry

**File:** `interface/ITableRegistry.php`  
**Type:** Interface

Contract for reading and writing the `awt_table` and `awt_table_structure` registry tables.

**Full method surface:**

| Method | Description |
|---|---|
| `tableExists(string $name)` | Check whether a table is registered. |
| `columnExists(string $table, string $column)` | Check whether a column is registered under a table. |
| `getTableId(string $name)` | Return the registry ID for a table, or null. |
| `registerTable(string $name, int $creatorId)` | Insert a table entry and return the new ID. |
| `registerColumn(int $tableId, string $column, string $type)` | Insert a column entry under a table. |
| `unregisterTable(string $name)` | Remove a table and all its column entries. |
| `unregisterColumn(string $table, string $column)` | Remove a single column entry. |
| `updateColumnType(string $table, string $column, string $newType)` | Update a column's registered type after MODIFY COLUMN. |
| `renameColumn(string $table, string $old, string $new)` | Update a column's registered name after RENAME COLUMN. |

---

### 3.7 TableRegistry

**File:** `TableRegistry.php`  
**Type:** Concrete class implementing `ITableRegistry`

All reads and writes go through `DatabaseManager`, meaning registry queries participate in the same read-through cache and condition-aware invalidation as the rest of the application. When a column is registered after a successful `ALTER TABLE`, the resulting INSERT invalidates cached queries on `awt_table_structure` — keeping any code that inspects the schema through `DatabaseManager` automatically up to date.

`TableRegistry` never issues DDL. It handles only the `awt_*` bookkeeping rows.

---

### 3.8 TableWizard

**File:** `TableWizard.php`  
**Type:** Facade

The only class application code interacts with for schema management. Orchestrates the other collaborators:

1. Receives column definitions via the fluent chain.
2. Calls `ColumnSQLBuilder` to generate SQL fragments from those definitions.
3. Calls `ITableSchemaProvider` to execute the resulting DDL.
4. Calls `ITableRegistry` to record every change in the framework schema registry.

`TableWizard` never extends `DatabaseManager`. It uses `DatabaseManager` indirectly through `TableRegistry`. No class in the creator layer accesses PDO directly.

**Full operation list:**

| Method | Description |
|---|---|
| `addColumn(ColumnCreator $column)` | Queue a column for the next `createTable()` call. |
| `createTable(string $name)` | Create a new table from the queued columns. |
| `dropTable(string $name)` | Drop a table and remove its registry entries. |
| `renameTable(string $from, string $to)` | Rename a table and update the registry. |
| `addColumnToTable(string $table, ColumnCreator $column)` | Add a column to an existing table. |
| `dropColumn(string $table, string $column)` | Remove a column from an existing table. |
| `modifyColumn(string $table, ColumnCreator $column)` | Change the definition of an existing column. |
| `renameColumn(string $table, string $from, string $to)` | Rename a column (requires MySQL 8+ or MariaDB 10.5+). |
| `addIndex(string $table, string $column, string $type, string $name)` | Add a named index to an existing column. |
| `dropIndex(string $table, string $index)` | Drop a named index. |
| `tableExists(string $name)` | Check whether a table is registered. |
| `columnExists(string $table, string $column)` | Check whether a column is registered. |

---

## 4. Column Types Reference

### 4.1 Numeric Types

| Factory Method | SQL Type | Notes |
|---|---|---|
| `INT(name, length='11')` | `INT(n)` | Standard signed integer. Add `->unsigned()` for the unsigned variant. |
| `TINYINT(name, length='1')` | `TINYINT(n)` | 1-byte integer. TINYINT(1) is the conventional boolean storage type. |
| `SMALLINT(name, length='5')` | `SMALLINT(n)` | 2-byte integer. |
| `BIGINT(name, length='20')` | `BIGINT(n)` | 8-byte integer. Use for IDs on tables expected to exceed ~2 billion rows. |
| `BOOLEAN(name)` | `TINYINT(1)` | Convenience alias for TINYINT(1). Default value is `0`. |
| `FLOAT(name)` | `FLOAT` | Single-precision floating point. Not suitable for financial data. |
| `DOUBLE(name)` | `DOUBLE` | Double-precision floating point. Not suitable for financial data. |
| `DECIMAL(name, precisionScale='10,2')` | `DECIMAL(p,s)` | Fixed-precision exact numeric. The right choice for currency and prices. |

---

### 4.2 String Types

| Factory Method | SQL Type | Notes |
|---|---|---|
| `CHAR(name, length)` | `CHAR(n)` | Fixed-length string. Values shorter than `n` are right-padded with spaces. |
| `VARCHAR(name, length)` | `VARCHAR(n)` | Variable-length string. Length is required. |
| `TEXT(name)` | `TEXT` | Up to 65,535 characters. Cannot have a DEFAULT value in MySQL. |
| `MEDIUMTEXT(name)` | `MEDIUMTEXT` | Up to 16,777,215 characters. |
| `LONGTEXT(name)` | `LONGTEXT` | Up to 4,294,967,295 characters. |
| `ENUM(name, values[])` | `ENUM(...)` | Restricts the column to one of the provided string values. |
| `SET(name, values[])` | `SET(...)` | Stores zero or more values from the provided set as a comma-separated string. |
| `BLOB(name)` | `BLOB` | Binary large object. Up to 65,535 bytes. |

---

### 4.3 Date and Time Types

| Factory Method | SQL Type | Notes |
|---|---|---|
| `DATE(name)` | `DATE` | Year, month, and day only. No time component. |
| `DATETIME(name)` | `DATETIME` | Date and time. Stored in database timezone. Range: 1000-01-01 to 9999-12-31. |
| `TIMESTAMP(name)` | `TIMESTAMP` | Date and time stored as UTC, displayed in connection timezone. Range: 1970-01-01 to 2038-01-19. |

> **DATETIME vs TIMESTAMP:** Use `TIMESTAMP` for `created_at` / `updated_at` style audit columns where timezone conversion is desirable. Use `DATETIME` for storing dates that have no meaningful timezone context, such as scheduled event dates.

---

### 4.4 Special Types

| Factory Method | SQL Type | Notes |
|---|---|---|
| `JSON(name)` | `JSON` | Native JSON with validation and path-expression support. MySQL 5.7.8+ / MariaDB 10.2+. Cannot have a DEFAULT value. |

---

## 5. Column Modifiers Reference

Modifier methods chain onto the result of any factory method.

| Method | Description |
|---|---|
| `->nullable()` | Allow NULL values. Omitting this modifier produces NOT NULL. |
| `->default(string $value, bool $asDefined = false)` | Set a DEFAULT value. Pass `$asDefined = true` to emit the value verbatim without quoting (for SQL expressions). |
| `->autoIncrement()` | Add AUTO_INCREMENT. Only valid on integer primary key columns. |
| `->unsigned()` | Add UNSIGNED. Silently ignored on non-numeric types. |
| `->primary()` | Inline PRIMARY KEY into the column definition. |
| `->unique()` | Add a UNIQUE constraint to the column. |
| `->index()` | Create a regular non-unique index. Emitted as a separate CREATE INDEX statement by TableWizard. |
| `->comment(string $text)` | Store a human-readable comment in the schema. Visible in INFORMATION_SCHEMA. |
| `->after(string $columnName)` | Position this column after another in ALTER TABLE ADD COLUMN operations. Has no effect in CREATE TABLE. |
| `->foreignKey(string $table, string $column, ?string $onDelete, ?string $onUpdate)` | Define a FOREIGN KEY constraint. See [Section 10](#10-foreign-key-correctness) for how multi-statement emission works. |

---

## 6. SQL Generation

### 6.1 Column Definition Clause

`ColumnSQLBuilder::buildColumnSQL()` assembles the column clause in this fixed order:

```
`name` TYPE[(length)] [UNSIGNED] [NULL|NOT NULL] [DEFAULT value] [AUTO_INCREMENT] [PRIMARY KEY|UNIQUE] [COMMENT 'text'] [AFTER `col`]
```

Example — a standard auto-increment primary key:

```php
ColumnCreator::INT('id', '11')->unsigned()->primary()->autoIncrement()
```
```sql
`id` INT(11) UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY
```

Example — a nullable foreign key column with a default:

```php
ColumnCreator::INT('parent_id', '11')->unsigned()->nullable()->default('NULL', true)
```
```sql
`parent_id` INT(11) UNSIGNED NULL DEFAULT NULL
```

Example — an ENUM with a default:

```php
ColumnCreator::ENUM('status', ['draft', 'published', 'archived'])->default('draft')
```
```sql
`status` ENUM('draft', 'published', 'archived') NOT NULL DEFAULT 'draft'
```

---

### 6.2 Foreign Key Clause

`ColumnSQLBuilder::buildForeignKeySQL()` generates the constraint clause independently of the column definition:

```
FOREIGN KEY (`column`) REFERENCES `table`(`column`) [ON DELETE action] [ON UPDATE action]
```

Example:

```php
ColumnCreator::INT('user_id', '11')->unsigned()->foreignKey('users', 'id', 'CASCADE', 'CASCADE')
```
```
// Column clause:
`user_id` INT(11) UNSIGNED NOT NULL

// Foreign key clause (emitted separately):
FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE ON UPDATE CASCADE
```

---

### 6.3 Index Statement

`ColumnSQLBuilder::buildIndexSQL()` generates a standalone `CREATE INDEX` for columns whose index type is `INDEX`. Primary and unique indexes are already inlined by `buildColumnSQL()` and produce no separate statement.

```
CREATE INDEX `idx_{table}_{column}` ON `{table}` (`{column}`)
```

Example:

```php
ColumnCreator::VARCHAR('slug', '255')->index()
// Inside TableWizard, after the column is added:
// CREATE INDEX `idx_posts_slug` ON `posts` (`slug`)
```

---

### 6.4 DEFAULT Value Quoting

String defaults are wrapped in single quotes automatically. The following values are emitted verbatim without quoting regardless of the `$asDefined` flag:

```
CURRENT_TIMESTAMP  CURRENT_DATE  CURRENT_TIME  NOW()
NULL  TRUE  FALSE  0  1
```

Any value not in this list and passed with `$asDefined = false` (the default) is quoted. To emit an arbitrary raw expression, pass `$asDefined = true`:

```php
->default('uuid()', asDefined: true)   // → DEFAULT uuid()
->default('active')                    // → DEFAULT 'active'
->default('CURRENT_TIMESTAMP')         // → DEFAULT CURRENT_TIMESTAMP  (auto-detected)
```

Single quotes inside a default string value are escaped by doubling them before emission.

---

## 7. Operation Lifecycles

### 7.1 createTable()

```php
TableWizard::create(1)
    ->addColumn(ColumnCreator::INT('id', '11')->unsigned()->primary()->autoIncrement())
    ->addColumn(ColumnCreator::VARCHAR('title', '255'))
    ->addColumn(ColumnCreator::INT('user_id', '11')->unsigned()->foreignKey('users', 'id', 'CASCADE'))
    ->createTable('posts');
```

```
1.  registry->tableExists('posts') → false → continue

2.  For each queued column:
      buildColumnSQL()     → column clause
      buildForeignKeySQL() → FK clause (collected separately)

3.  Assemble CREATE TABLE:
      CREATE TABLE `posts` (
          `id`      INT(11) UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
          `title`   VARCHAR(255) NOT NULL,
          `user_id` INT(11) UNSIGNED NOT NULL,
          FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE
      ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

4.  schema->executeDDL(sql)

5.  On success:
      registry->registerTable('posts', creatorId) → $tableId

6.  For each column:
      registry->registerColumn($tableId, name, type)
      buildIndexSQL() → emit standalone CREATE INDEX if column is INDEX type

7.  Column queue cleared
8.  return true
```

---

### 7.2 addColumnToTable()

```php
$wizard->addColumnToTable('posts', ColumnCreator::TEXT('body')->nullable());
```

```
1.  registry->columnExists('posts', 'body') → false → continue

2.  buildColumnSQL() → `body` TEXT NULL

3.  schema->executeDDL("ALTER TABLE `posts` ADD COLUMN `body` TEXT NULL")

4.  On success:
      buildForeignKeySQL() → null (no FK) → skip
      buildIndexSQL()      → null (no index) → skip

5.  registry->getTableId('posts') → $tableId
    registry->registerColumn($tableId, 'body', 'text')

6.  return true
```

When a foreign key is present:

```
3a. schema->executeDDL("ALTER TABLE `posts` ADD COLUMN `author_id` INT(11) UNSIGNED NOT NULL")
3b. schema->executeDDL("ALTER TABLE `posts` ADD FOREIGN KEY (`author_id`) REFERENCES `users`(`id`)")
```

The column and constraint are always two separate `ALTER TABLE` statements. See [Section 10](#10-foreign-key-correctness) for why.

---

### 7.3 modifyColumn()

```php
$wizard->modifyColumn('posts', ColumnCreator::VARCHAR('title', '500'));
```

```
1.  registry->columnExists('posts', 'title') → true → continue
2.  buildColumnSQL() → `title` VARCHAR(500) NOT NULL
3.  schema->executeDDL("ALTER TABLE `posts` MODIFY COLUMN `title` VARCHAR(500) NOT NULL")
4.  registry->updateColumnType('posts', 'title', 'varchar')
5.  return true
```

---

### 7.4 renameColumn()

```php
$wizard->renameColumn('posts', 'body', 'content');
```

```
1.  registry->columnExists('posts', 'body') → true → continue
2.  schema->executeDDL("ALTER TABLE `posts` RENAME COLUMN `body` TO `content`")
3.  registry->renameColumn('posts', 'body', 'content')
4.  return true
```

> **Compatibility note:** `RENAME COLUMN` requires MySQL 8.0.4+ or MariaDB 10.5.2+. On older engines, achieve the same result with `modifyColumn()` using the new name and the full type definition, which issues a `MODIFY COLUMN` statement instead.

---

### 7.5 dropColumn()

```php
$wizard->dropColumn('posts', 'legacy_field');
```

```
1.  registry->columnExists('posts', 'legacy_field') → true → continue
2.  schema->executeDDL("ALTER TABLE `posts` DROP COLUMN `legacy_field`")
3.  registry->unregisterColumn('posts', 'legacy_field')
4.  return true
```

---

### 7.6 dropTable()

```php
$wizard->dropTable('posts');
```

```
1.  registry->tableExists('posts') → true → continue
2.  schema->executeDDL("DROP TABLE `posts`")
3.  registry->unregisterTable('posts')
      → DELETE FROM awt_table_structure WHERE table_id = $id
      → DELETE FROM awt_table WHERE id = $id
4.  return true
```

Column entries are removed before the table entry to respect any foreign key constraints on `awt_table_structure` that reference `awt_table.id`.

---

### 7.7 renameTable()

```php
$wizard->renameTable('posts', 'articles');
```

```
1.  registry->tableExists('posts') → true → continue
2.  schema->executeDDL("RENAME TABLE `posts` TO `articles`")
3.  registry->unregisterTable('posts')
4.  registry->registerTable('articles', creatorId)
5.  return true
```

---

## 8. The Schema Registry

### 8.1 Why It Exists

MySQL's `INFORMATION_SCHEMA` is not always available or performant in all deployment configurations. The framework maintains its own lightweight schema map in `awt_table` and `awt_table_structure` so that structural queries (`checkTable()`, `checkColumn()`, etc.) run against application tables under normal DML conditions rather than system tables.

The registry is also the mechanism by which packages declare ownership of their tables (via `creatorId`), enabling clean installation and uninstallation without inspecting the live schema.

---

### 8.2 Registry Tables

**`awt_table`**

| Column | Type | Description |
|---|---|---|
| `id` | INT, PK, AUTO_INCREMENT | Registry identifier. |
| `name` | VARCHAR | The actual database table name. |
| `creator` | INT | The package/plugin ID that created the table. |

**`awt_table_structure`**

| Column | Type | Description |
|---|---|---|
| `id` | INT, PK, AUTO_INCREMENT | Registry identifier. |
| `table_id` | INT, FK → awt_table.id | The owning table registry entry. |
| `column_name` | VARCHAR | The actual column name in the database. |
| `column_type` | VARCHAR | The SQL type keyword, stored lowercase. |

---

### 8.3 Registry and the Cache

All `TableRegistry` operations go through `DatabaseManager`, which means:

- After a `registerColumn()` INSERT, the cache for `awt_table_structure` is invalidated. Any subsequent call to `DatabaseManager::checkColumn()` will fetch fresh data from the database rather than returning stale cached rows.
- After an `unregisterTable()` DELETE, both `awt_table` and `awt_table_structure` caches are invalidated for the affected conditions.
- `tableExists()` and `columnExists()` SELECT queries are cached on first read and reused on subsequent checks within the same request, avoiding redundant registry lookups during batch operations.

---

## 9. Usage Guide

### 9.1 Wiring the System

**Recommended — use the convenience factory:**

```php
use database\creator\TableWizard;

$wizard = TableWizard::create(packageId: 42);
```

**Manual injection — for testing or custom collaborators:**

```php
use database\creator\{TableWizard, TableSchemaProvider, TableRegistry};
use database\{DatabaseManager, DatabaseProvider, QueryBuilder};
use database\cache\DatabaseCache;

$provider  = new DatabaseProvider();
$db        = new DatabaseManager($provider, new QueryBuilder(), new DatabaseCache());

$wizard = new TableWizard(
    creatorId: 42,
    schema:    new TableSchemaProvider($provider),
    registry:  new TableRegistry($db),
);
```

---

### 9.2 Creating a Table

```php
$wizard
    ->addColumn(
        ColumnCreator::INT('id', '11')
            ->unsigned()
            ->primary()
            ->autoIncrement()
    )
    ->addColumn(
        ColumnCreator::VARCHAR('slug', '255')
            ->unique()
            ->comment('URL-safe identifier')
    )
    ->addColumn(
        ColumnCreator::VARCHAR('title', '500')
    )
    ->addColumn(
        ColumnCreator::LONGTEXT('body')
            ->nullable()
    )
    ->addColumn(
        ColumnCreator::ENUM('status', ['draft', 'published', 'archived'])
            ->default('draft')
    )
    ->addColumn(
        ColumnCreator::TIMESTAMP('created_at')
            ->default('CURRENT_TIMESTAMP')
    )
    ->addColumn(
        ColumnCreator::TIMESTAMP('updated_at')
            ->default('CURRENT_TIMESTAMP', asDefined: true)
    )
    ->addColumn(
        ColumnCreator::INT('author_id', '11')
            ->unsigned()
            ->foreignKey('users', 'id', onDelete: 'CASCADE')
    )
    ->createTable('articles');
```

---

### 9.3 Altering an Existing Table

**Add a column:**
```php
$wizard->addColumnToTable('articles',
    ColumnCreator::VARCHAR('subtitle', '255')->nullable()
);
```

**Change a column's type or constraints:**
```php
$wizard->modifyColumn('articles',
    ColumnCreator::VARCHAR('title', '1000')
);
```

**Rename a column (MySQL 8+ / MariaDB 10.5+):**
```php
$wizard->renameColumn('articles', 'body', 'content');
```

**Remove a column:**
```php
$wizard->dropColumn('articles', 'legacy_notes');
```

---

### 9.4 Indexes

**Via column modifier during create or add:**
```php
// Regular index — emitted as a standalone CREATE INDEX statement
ColumnCreator::VARCHAR('slug', '255')->index()

// Unique index — inlined into the column definition
ColumnCreator::VARCHAR('email', '255')->unique()
```

**Standalone index on an existing column:**
```php
// Regular index with auto-generated name (idx_articles_slug)
$wizard->addIndex('articles', 'slug');

// Unique index
$wizard->addIndex('articles', 'email', 'UNIQUE');

// Custom index name
$wizard->addIndex('articles', 'slug', 'INDEX', 'idx_articles_slug_custom');

// Drop an index
$wizard->dropIndex('articles', 'idx_articles_slug');
```

---

### 9.5 Foreign Keys

Foreign keys are defined on the column itself via `->foreignKey()`:

```php
ColumnCreator::INT('category_id', '11')
    ->unsigned()
    ->nullable()
    ->foreignKey(
        referenceTable:  'categories',
        referenceColumn: 'id',
        onDelete:        'SET NULL',
        onUpdate:        'CASCADE',
    )
```

Supported `onDelete` / `onUpdate` actions:

| Value | Behaviour |
|---|---|
| `CASCADE` | Propagate the delete/update to referencing rows. |
| `SET NULL` | Set the FK column to NULL. The column must be nullable. |
| `RESTRICT` | Prevent the operation if referencing rows exist. |
| `NO ACTION` | Same as RESTRICT in MySQL/MariaDB (checked at statement end). |

---

### 9.6 Dropping Schema Objects

**Drop a column:**
```php
$wizard->dropColumn('articles', 'legacy_field');
```

**Drop a table:**
```php
$wizard->dropTable('articles');
```

**Rename a table:**
```php
$wizard->renameTable('articles', 'posts');
```

All drop and rename operations update the framework registry automatically. `dropTable()` removes both the `awt_table` entry and all associated `awt_table_structure` entries.

---

## 10. Foreign Key Correctness

A critical correctness fix from the original implementation.

MySQL and MariaDB do not accept a `FOREIGN KEY` constraint clause appended directly to an `ADD COLUMN` statement:

```sql
-- INVALID — this will throw a syntax error
ALTER TABLE `posts`
ADD COLUMN `user_id` INT(11) UNSIGNED NOT NULL
FOREIGN KEY (`user_id`) REFERENCES `users`(`id`);
```

The column definition and the constraint must be two separate `ALTER TABLE` statements:

```sql
-- VALID — step 1: add the column
ALTER TABLE `posts`
ADD COLUMN `user_id` INT(11) UNSIGNED NOT NULL;

-- VALID — step 2: add the constraint
ALTER TABLE `posts`
ADD FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE CASCADE;
```

`addColumnToTable()` always issues these as two separate calls to `ITableSchemaProvider::executeDDL()`.

Inside `CREATE TABLE`, foreign keys are valid as trailing clauses within the column list, so `createTable()` correctly appends them there rather than separating them.

`ColumnSQLBuilder::buildForeignKeySQL()` deliberately returns only the constraint clause with no surrounding `ALTER TABLE` prefix, so the caller (`TableWizard`) controls which statement form is appropriate for the context.

---

## 11. Error Handling

| Scenario | Behaviour |
|---|---|
| Table already registered on `createTable()` | Returns `false` immediately; no DDL is executed. |
| Column already registered on `addColumnToTable()` | Returns `false` immediately; no DDL is executed. |
| Table not registered on `dropTable()` / `renameTable()` | Returns `false` immediately; no DDL is executed. |
| Column not registered on `dropColumn()` / `modifyColumn()` / `renameColumn()` | Returns `false` immediately; no DDL is executed. |
| DDL execution failure | `IProvider::execute()` throws `RuntimeException` (DEBUG on) or `PDOException` (DEBUG off). Neither is caught by `TableWizard`; both propagate to the caller. |
| Registry write failure after successful DDL | The schema is altered but the registry is out of sync. Wrap the call in a transaction if atomicity between DDL and DML is required. See [Known Limitations](#13-known-limitations). |

---

## 12. Extending the System

### 12.1 Custom Schema Provider

To dry-run DDL without executing it (useful for migration preview tools):

```php
use database\creator\interface\ITableSchemaProvider;

class DryRunSchemaProvider implements ITableSchemaProvider
{
    private array $log = [];

    public function executeDDL(string $sql): bool
    {
        $this->log[] = $sql;
        return true;
    }

    public function getLog(): array
    {
        return $this->log;
    }
}

$dryRun = new DryRunSchemaProvider();
$wizard = new TableWizard(creatorId: 1, schema: $dryRun, registry: new TableRegistry($db));
$wizard->addColumn(ColumnCreator::INT('id', '11')->primary()->autoIncrement())->createTable('test');

print_r($dryRun->getLog());
// ["CREATE TABLE `test` (\n    `id` INT(11) NOT NULL AUTO_INCREMENT PRIMARY KEY\n) ENGINE=InnoDB ..."]
```

---

### 12.2 Custom Registry Backend

To back the registry with a YAML file instead of database tables (for example, in a testing environment with no database):

```php
use database\creator\interface\ITableRegistry;

class YamlTableRegistry implements ITableRegistry
{
    private array $data;
    private string $path;

    public function __construct(string $path)
    {
        $this->path = $path;
        $this->data = file_exists($path) ? yaml_parse_file($path) : ['tables' => []];
    }

    public function tableExists(string $name): bool
    {
        return isset($this->data['tables'][$name]);
    }

    public function registerTable(string $name, int $creatorId): int
    {
        $id = count($this->data['tables']) + 1;
        $this->data['tables'][$name] = ['id' => $id, 'creator' => $creatorId, 'columns' => []];
        $this->save();
        return $id;
    }

    // ... implement remaining methods

    private function save(): void
    {
        file_put_contents($this->path, yaml_emit($this->data));
    }
}
```

---

## 13. Known Limitations

| Limitation | Impact | Notes |
|---|---|---|
| No DDL transaction wrapping | If DDL succeeds but the registry INSERT fails, the schema and registry are out of sync | MySQL DDL auto-commits implicitly; wrapping in a transaction prevents rollback of the DDL side. The only safeguard is to re-run the operation, which will return `false` on the registry check and leave the column orphaned. |
| `renameColumn()` requires MySQL 8+ / MariaDB 10.5+ | Calling `renameColumn()` on older engines throws a PDOException | Use `modifyColumn()` with the new column name and a full type redefinition as a portable alternative. |
| No composite index support | `addIndex()` targets a single column | Multi-column indexes must be added with a raw `ITableSchemaProvider::executeDDL()` call. |
| No composite primary key support | `->primary()` inlines `PRIMARY KEY` on a single column only | Declare composite primary keys via a raw `PRIMARY KEY (col1, col2)` clause passed through a custom `createTable()` flow. |
| No CHECK constraint support | MySQL 8.0.16+ supports CHECK; older versions silently ignore it | Not currently modelled in `ColumnDefinition`. |
| Registry ownership not enforced | Any `TableWizard` instance with the wrong `creatorId` can register tables against another package's ID | The `creatorId` is recorded for informational purposes only; no access control is applied at this layer. |

---

## 14. Glossary

| Term | Definition |
|---|---|
| **DDL** | Data Definition Language. SQL statements that modify the database schema: CREATE TABLE, ALTER TABLE, DROP TABLE, CREATE INDEX, etc. |
| **DML** | Data Manipulation Language. SQL statements that read or modify data: SELECT, INSERT, UPDATE, DELETE. |
| **Facade** | A class that provides a simplified interface over a larger body of code, delegating all actual work to its collaborators. Both `ColumnCreator` and `TableWizard` are facades. |
| **Value Object** | An immutable object whose identity is defined entirely by its values rather than by a reference. `ColumnDefinition` is the value object here. |
| **Schema Registry** | The `awt_table` and `awt_table_structure` tables that record every table and column managed by the framework, used in place of querying `INFORMATION_SCHEMA`. |
| **Creator ID** | The numeric identifier of the package or plugin that registered a table. Stored in `awt_table.creator` to track schema ownership. |
| **Inline index** | An index constraint (PRIMARY KEY or UNIQUE) declared within the column definition clause itself, rather than as a separate statement. |
| **Standalone index** | A regular (non-unique, non-primary) index created with a separate CREATE INDEX statement rather than being inlined in the column definition. |
| **Multi-statement DDL** | A schema operation that requires more than one SQL statement to execute correctly, such as adding a column that has a foreign key constraint. |
| **Auto-commit** | MySQL's behaviour of implicitly committing every DDL statement immediately and permanently, regardless of any surrounding transaction. This makes DDL non-rollbackable in standard operation. |

---
