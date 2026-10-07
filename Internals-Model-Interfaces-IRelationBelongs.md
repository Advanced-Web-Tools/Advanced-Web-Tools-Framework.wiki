# model\interfaces\IRelationBelongs

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Models) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/model/interfaces/IRelationBelongs.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/interfaces/IRelationBelongs.php) · Snapshot `8411f4287706`.

Models add hydration, persistence, relations, casts and attribute controls to DatabaseManager. Collections hydrate already fetched rows and provide iteration/counting.

## Imports and dependencies

```php
use model\Model;
```


## IRelationBelongs

### Declaration and architectural role

```php
interface IRelationBelongs
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [belongsTo](#method-belongsto) | `public function belongsTo(): array` |

<a id="method-belongsto"></a>

### `belongsTo`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/interfaces/IRelationBelongs.php#L21)

```php
public function belongsTo(): array;
```


Return an array with parameters:
`[
     "column" => "example",
     "model" => namespace/Model,
     "inConstructor" => true
]`

Where `column` represents a foreign key in your table.
`inConstructor` optional tells model to pass id from column directly into constructor.

@return array

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [model\Model](Internals-Model-Model)
