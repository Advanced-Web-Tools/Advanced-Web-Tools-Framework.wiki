# Database and models

DatabaseManager combines SQL construction, provider execution, and query-result caching. Model extends it with record identity, assignment/hydration rules, persistence, output policies, relationships, and change tracking.

## Queries and connections

The default provider opens PDO on execution. Inject IProvider, QueryBuilder, and ICache to replace collaborators. `useConnectionFrom()` reuses the source provider/cache with an independent builder.

`table()->select()->where()->get()` returns associative rows. first returns a row or null. insert prepares state and executeInsert performs the write. update/delete execute their write operations. QueryBuilder returns QueryPayload containing SQL/bindings/table/conditions. Ordinary identifiers are validated and values bound; select expressions, raw join ON strings, and SQL expressions must remain trusted application SQL. SqlExpression currently allows only DEFAULT and CURRENT_TIMESTAMP.

Legacy where/like replace predicates and remove replaced bindings. andWhere/orWhere compose grouped predicates. Null equality becomes IS NULL and negative comparison becomes IS NOT NULL. Query placeholders are independent of column names. JOIN reads bypass caching; successful writes invalidate the affected table. Cache keys include SQL, values/types, and pagination bindings.

`transaction()` requires ITransactionalProvider. Exceptions roll back and nested calls use savepoints. Reads bypass result caches inside managed transactions; invalidation waits for commit. Rollback does not restore PHP object properties. Reload affected model objects. Transactions opened directly on PDO are outside this API’s management; MySQL DDL can implicitly commit.

## Models and attributes

Use fillableAttributes for request assignment and validate/authorize input before fill. fromArray/hydrateRow are for trusted data. Writable attributes control persisted fields; hidden attributes control output, not persistence. attributeCasts supports integers, floats, strings, booleans, and JSON/arrays. Direct public-property assignment has ordinary PHP semantics and bypasses assignment casting.

Set model_source and id_column explicitly when table inference is not appropriate. selectByID(null) is a no-op; reloading a missing ID clears old loaded record state. saveModel returns the saved key; SQL-generated defaults/timestamps require reloading. Model saves treat the string DEFAULT as data; trusted SqlExpression requests SQL expressions. Low-level update retains its legacy DEFAULT sentinel, with BoundValue available for the literal string.

newQuery creates an independent model query. getModels/firstModel hydrate clones of the configured prototype; firstModelOrFail throws when absent. Include the key in selected columns if saving the result later. toArray/JSON omit hidden fields and framework metadata; legacy __toArray has different output semantics.

Relationship interfaces expose with, belongsTo, and hasMany definitions. Set model, column, and optionally table/key/localKey/as. Targets must extend Model. Default hydration avoids constructor queries per child; inConstructor opts into legacy loading side effects. Relationships are eager per parent, not batched. ModelCollection construction eagerly loads its table.

Core references: [DatabaseManager](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager), [QueryBuilder](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-Query-QueryBuilder), [Model](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Model), [ModelCollection](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-ModelCollection). The [ORM compatibility document](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/docs/orm.md) supplies additional edge cases.

## Example: explicit product model

The products table below is application-owned and must already exist with id, name, stock, and options columns:

```php
final class Product extends \model\Model
{
    public ?int $id = null;
    public string $name;
    public int $stock = 0;
    public array $options = [];

    public function __construct()
    {
        parent::__construct();
        $this->model_source = 'products';
        $this->id_column = 'id';
    }

    protected function fillableAttributes(): array
    {
        return ['name', 'stock', 'options'];
    }

    protected function writableAttributes(): ?array
    {
        return ['name', 'stock', 'options'];
    }

    protected function attributeCasts(): array
    {
        return ['stock' => 'int', 'options' => 'json'];
    }
}

$product = new Product();
$product->fill(['name' => 'Knife', 'stock' => '10', 'options' => ['size' => 'small']]);
$id = $product->saveModel();
$loaded = (new Product())->newQuery()->where(['id' => $id])->firstModelOrFail();
$output = $loaded->toArray();
```
