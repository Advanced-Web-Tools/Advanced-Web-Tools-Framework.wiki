# installer\interfaces\package\IPrepareInstallation

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/interfaces/package/IPrepareInstallation.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPrepareInstallation.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## IPrepareInstallation

### Declaration and architectural role

```php
interface IPrepareInstallation
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [prepare](#method-prepare) | `public function prepare(): self` |
| [verify](#method-verify) | `public function verify(): bool` |

<a id="method-prepare"></a>

### `prepare`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPrepareInstallation.php#L11)

```php
public function prepare(): self;
```


Sets up the installation process.
@return self

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-verify"></a>

### `verify`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPrepareInstallation.php#L17)

```php
public function verify(): bool;
```


Verifies the package structure, manifest and other necessary files/directories.
@return bool

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
