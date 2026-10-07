# uninstaller\interfaces\IPackageUninstaller

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/uninstaller/interfaces/IPackageUninstaller.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/interfaces/IPackageUninstaller.php) · Snapshot `8411f4287706`.

Uninstallation deletes the package record before attempting each cleanup collaborator. Failures are collected; cleanup continues and can leave partial state.

## IPackageUninstaller

### Declaration and architectural role

```php
interface IPackageUninstaller
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [uninstall](#method-uninstall) | `public function uninstall(int $id): bool` |
| [getErrors](#method-geterrors) | `public function getErrors(): array` |

<a id="method-uninstall"></a>

### `uninstall`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/interfaces/IPackageUninstaller.php#L7)

```php
public function uninstall(int $id): bool;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `int $id` | Record or runtime identifier selected by this operation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-geterrors"></a>

### `getErrors`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/uninstaller/interfaces/IPackageUninstaller.php#L10)

```php
public function getErrors(): array;
```


@return string[] Failures from the most recent uninstall attempt.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
