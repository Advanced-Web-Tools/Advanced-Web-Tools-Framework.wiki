# model\interfaces\IRelationHasMany

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Models) · [Developer guide](Developer-Guide-Database-and-Models)

Source: [awt_src/classes/model/interfaces/IRelationHasMany.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/interfaces/IRelationHasMany.php) · Snapshot `8411f4287706`.

Models add hydration, persistence, relations, casts and attribute controls to DatabaseManager. Collections hydrate already fetched rows and provide iteration/counting.

## IRelationHasMany

### Declaration and architectural role

```php
interface IRelationHasMany
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [hasMany](#method-hasmany) | `public function hasMany(): array` |

<a id="method-hasmany"></a>

### `hasMany`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/model/interfaces/IRelationHasMany.php#L18)

```php
public function hasMany(): array;
```


Return an array with parameters:
`[
     "column" => "example",
     "model" => [namespace\Model, namespace\Model2],
]`

Where `column` represents a key in your table.

@return array

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
