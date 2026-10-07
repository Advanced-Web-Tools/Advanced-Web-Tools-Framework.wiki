# installer\package\VersionCompare

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/package/VersionCompare.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VersionCompare.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use installer\interfaces\package\IVersionCompare;
```


## VersionCompare

### Declaration and architectural role

```php
class VersionCompare implements IVersionCompare
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [compare](#method-compare) | `public function compare(string $old, string $new): int` |
| [compareCompatibility](#method-comparecompatibility) | `public function compareCompatibility(string $min, ?string $max = null): bool` |

<a id="method-compare"></a>

### `compare`

[Source line 13](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VersionCompare.php#L13)

```php
public function compare(string $old, string $new): int
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$old` | `string $old` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$new` | `string $new` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `version_compare($old, $new)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function compare(string $old, string $new): int
    {
        return version_compare($old, $new);
    }
```


</details>

<a id="method-comparecompatibility"></a>

### `compareCompatibility`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VersionCompare.php#L21)

```php
public function compareCompatibility(string $min, ?string $max = null): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$min` | `string $min` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$max` | `?string $max = null` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `version_compare(AWT_VERSION, $min, '>=') && (!$max || version_compare(AWT_VERSION, $max, '<='))`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function compareCompatibility(string $min, ?string $max = null): bool
    {
        return version_compare(AWT_VERSION, $min, '>=') && (!$max || version_compare(AWT_VERSION, $max, '<='));
    }
```


</details>

## Related types

- [installer\interfaces\package\IVersionCompare](Internals-Installer-Interfaces-Package-IVersionCompare)
