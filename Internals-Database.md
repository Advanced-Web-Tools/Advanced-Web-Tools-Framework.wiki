# Database internals

[Framework Internals](Framework-Internals) · [Developer guide](Developer-Guide-Database-and-Models)

DatabaseManager composes IProvider, QueryBuilder and ICache. QueryBuilder validates identifiers for tables/filter keys/order/update/insert columns, generates placeholders and returns QueryPayload(sql, bindings, table, conditions). select column lists and legacy join ON strings remain trusted SQL. where/like replace conditions; andWhere/orWhere append grouped clauses. Null equality maps to IS NULL. DELETE refuses an empty WHERE; UPDATE does not.

Execution builds a payload and resets the builder before contacting the provider. INSERT returns lastInsertId or null; SELECT fetches associative rows; UPDATE/DELETE return whether rowCount is positive. Bindings use PDO NULL/BOOL/INT/STR based on value. SqlExpression restricts update expressions to DEFAULT/CURRENT_TIMESTAMP; BoundValue forces literal values such as DEFAULT.

SELECT cache keys include SQL and serialized bindings, while DoNotCache on the class/parent disables reads. JOIN queries and active transactions bypass caching. Mutation invalidation uses the target table, scheduled with afterCommit on transactional providers. DatabaseCache stores array entries and an index in transient cache files; raw provider SQL does not automatically participate in invalidation.

DatabaseProvider lazily reuses global shared['DBEngine']['PDO']. Its ordinary DSN is DB_TYPE:host=...;dbname=..., so PostgreSQL install's 'postgresql' value and SQLite do not work there as configured. The framework installation test builds special DSNs and temporarily injects the PDO, which can hide this discrepancy until the next process.

Transactions use a WeakMap keyed by PDO, sharing nested callback frames across providers. Outermost begin/commit/rollback and nested SAVEPOINT/RELEASE/ROLLBACK preserve ordering. Successful nested callbacks merge into the outer frame; rolled-back callbacks are discarded. afterCommit runs immediately outside a frame. Failures in commit callbacks are raised after commit and do not roll back committed data; all callbacks are attempted. A PDO transaction started outside these frames is rejected.

Schema creation splits ColumnCreator definition construction, ColumnSQLBuilder SQL generation, TableSchemaProvider execution and TableRegistry ownership metadata. TableWizard uses InnoDB/utf8mb4 MySQL DDL and registry checks, not a general dialect abstraction. Headless mode creates bootstrap tables without registry access. DDL, registry writes and filesystem/package hooks are not globally atomic; see method traces for early returns and state retention.

## Component reference

- [Database-DatabaseManager](Internals-Database-DatabaseManager) — `awt_src/classes/database/DatabaseManager.php`
- [Database-Cache-DatabaseCache](Internals-Database-Cache-DatabaseCache) — `awt_src/classes/database/cache/DatabaseCache.php`
- [Database-Creator-ColumnCreator](Internals-Database-Creator-ColumnCreator) — `awt_src/classes/database/creator/ColumnCreator.php`
- [Database-Creator-TableWizard](Internals-Database-Creator-TableWizard) — `awt_src/classes/database/creator/TableWizard.php`
- [Database-Creator-Column-ColumnDefinition](Internals-Database-Creator-Column-ColumnDefinition) — `awt_src/classes/database/creator/column/ColumnDefinition.php`
- [Database-Creator-Column-ColumnSQLBuilder](Internals-Database-Creator-Column-ColumnSQLBuilder) — `awt_src/classes/database/creator/column/ColumnSQLBuilder.php`
- [Database-Creator-Interface-ITableRegistry](Internals-Database-Creator-Interface-ITableRegistry) — `awt_src/classes/database/creator/interface/ITableRegistry.php`
- [Database-Creator-Interface-ITableSchemaProvider](Internals-Database-Creator-Interface-ITableSchemaProvider) — `awt_src/classes/database/creator/interface/ITableSchemaProvider.php`
- [Database-Creator-Table-TableRegistry](Internals-Database-Creator-Table-TableRegistry) — `awt_src/classes/database/creator/table/TableRegistry.php`
- [Database-Creator-Table-TableSchemaProvider](Internals-Database-Creator-Table-TableSchemaProvider) — `awt_src/classes/database/creator/table/TableSchemaProvider.php`
- [Database-Exceptions-ProviderException](Internals-Database-Exceptions-ProviderException) — `awt_src/classes/database/exceptions/ProviderException.php`
- [Database-Interface-ICache](Internals-Database-Interface-ICache) — `awt_src/classes/database/interface/ICache.php`
- [Database-Interface-IProvider](Internals-Database-Interface-IProvider) — `awt_src/classes/database/interface/IProvider.php`
- [Database-Interface-ITransactionalProvider](Internals-Database-Interface-ITransactionalProvider) — `awt_src/classes/database/interface/ITransactionalProvider.php`
- [Database-Provider-DatabaseProvider](Internals-Database-Provider-DatabaseProvider) — `awt_src/classes/database/provider/DatabaseProvider.php`
- [Database-Query-BoundValue](Internals-Database-Query-BoundValue) — `awt_src/classes/database/query/BoundValue.php`
- [Database-Query-QueryBuilder](Internals-Database-Query-QueryBuilder) — `awt_src/classes/database/query/QueryBuilder.php`
- [Database-Query-QueryPayload](Internals-Database-Query-QueryPayload) — `awt_src/classes/database/query/QueryPayload.php`
- [Database-Query-SqlExpression](Internals-Database-Query-SqlExpression) — `awt_src/classes/database/query/SqlExpression.php`
- [Database-Trait-DoNotCache](Internals-Database-Trait-DoNotCache) — `awt_src/classes/database/trait/DoNotCache.php`
