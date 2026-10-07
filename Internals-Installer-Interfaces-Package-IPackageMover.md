# installer\interfaces\package\IPackageMover

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/interfaces/package/IPackageMover.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageMover.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## IPackageMover

### Declaration and architectural role

```php
interface IPackageMover
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [move](#method-move) | `public function move(): void` |
| [getSource](#method-getsource) | `public function getSource(): string` |
| [getDestination](#method-getdestination) | `public function getDestination(): string` |
| [setSource](#method-setsource) | `public function setSource(string $source): void` |
| [setDestination](#method-setdestination) | `public function setDestination(string $destination): void` |

<a id="method-move"></a>

### `move`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageMover.php#L11)

```php
public function move(): void;
```


Moves all files and directories from the source to the destination recursively.
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getsource"></a>

### `getSource`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageMover.php#L17)

```php
public function getSource(): string;
```


Returns the source directory path.
@return string

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getdestination"></a>

### `getDestination`

[Source line 23](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageMover.php#L23)

```php
public function getDestination(): string;
```


Returns the destination directory path.
@return string

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setsource"></a>

### `setSource`

[Source line 30](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageMover.php#L30)

```php
public function setSource(string $source): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$source` | `string $source` | * @return void |


Sets the source directory path.
@param string $source
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setdestination"></a>

### `setDestination`

[Source line 38](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/interfaces/package/IPackageMover.php#L38)

```php
public function setDestination(string $destination): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$destination` | `string $destination` | * @return void |


Sets the destination directory path.
@param string $destination
@return void

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
