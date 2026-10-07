# installer\interfaces\package\IPackageInstaller

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/interfaces/package/IPackageInstaller.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageInstaller.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use RuntimeException;
```


## IPackageInstaller

### Declaration and architectural role

```php
interface IPackageInstaller
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [install](#method-install) | `public function install(): bool` |
| [update](#method-update) | `public function update(): bool` |
| [execute](#method-execute) | `public function execute(): bool` |

<a id="method-install"></a>

### `install`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageInstaller.php#L14)

```php
public function install(): bool;
```


Installs the package.
@return bool

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-update"></a>

### `update`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageInstaller.php#L16)

```php
public function update(): bool;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-execute"></a>

### `execute`

[Source line 24](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageInstaller.php#L24)

```php
public function execute(): bool;
```


Executes the installer actions.

@throws RuntimeException on error.
@return bool

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
