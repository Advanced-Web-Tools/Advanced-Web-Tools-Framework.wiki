# installer\interfaces\package\actions\IPostUpdate

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/interfaces/package/actions/IPostUpdate.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/actions/IPostUpdate.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## IPostUpdate

### Declaration and architectural role

```php
interface IPostUpdate
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [postUpdate](#method-postupdate) | `public function postUpdate(int $packageId, string $packageName): void` |

<a id="method-postupdate"></a>

### `postUpdate`

[Source line 13](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/actions/IPostUpdate.php#L13)

```php
public function postUpdate(int $packageId, string $packageName): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packageId` | `int $packageId` | * @return void |
| `$packageName` | `string $packageName` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Executes post update actions.

@param int $packageId
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
