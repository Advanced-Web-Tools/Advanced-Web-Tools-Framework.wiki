# installer\interfaces\package\IVerifyStructure

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/interfaces/package/IVerifyStructure.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IVerifyStructure.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## IVerifyStructure

### Declaration and architectural role

```php
interface IVerifyStructure
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [addFile](#method-addfile) | `public function addFile(string $file): self` |
| [addDirectory](#method-adddirectory) | `public function addDirectory(string $dir): self` |
| [verify](#method-verify) | `public function verify(): bool` |

<a id="method-addfile"></a>

### `addFile`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IVerifyStructure.php#L12)

```php
public function addFile(string $file): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `string $file` | * @return self |


Adds a file path to verify, relative to the package root (e.g. /assets/css/style.css).
@param string $file
@return self

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-adddirectory"></a>

### `addDirectory`

[Source line 19](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IVerifyStructure.php#L19)

```php
public function addDirectory(string $dir): self;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$dir` | `string $dir` | * @return self |


Adds a directory path to verify, relative to the package root (e.g. /assets/css).
@param string $dir
@return self

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-verify"></a>

### `verify`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IVerifyStructure.php#L25)

```php
public function verify(): bool;
```


Returns true if all registered files exist and are readable, and all registered directories exist.
@return bool

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
