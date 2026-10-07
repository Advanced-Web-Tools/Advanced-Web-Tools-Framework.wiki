# runtime\interface\IRuntime

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/interface/IRuntime.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use event\EventDispatcher;
use package\model\InstalledPackage;
use runtime\enums\ERuntimeStatus;
```


## IRuntime

### Declaration and architectural role

```php
interface IRuntime
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [create](#method-create) | `public static function create(?InstalledPackage $package): IRuntime` |
| [getEventDispatcher](#method-geteventdispatcher) | `public function getEventDispatcher(): EventDispatcher` |
| [setEventDispatcher](#method-seteventdispatcher) | `public function setEventDispatcher(EventDispatcher $eventDispatcher): void` |
| [getRuntimeId](#method-getruntimeid) | `public function getRuntimeId(): int` |
| [getRuntimeName](#method-getruntimename) | `public function getRuntimeName(): string` |
| [setRuntimeStatus](#method-setruntimestatus) | `public function setRuntimeStatus(ERuntimeStatus $status): void` |
| [getRuntimeStatus](#method-getruntimestatus) | `public function getRuntimeStatus(): ERuntimeStatus` |
| [getPackage](#method-getpackage) | `public function getPackage(): InstalledPackage` |
| [getRootPath](#method-getrootpath) | `public function getRootPath(): string` |
| [setFlags](#method-setflags) | `public function setFlags (array $flags): void` |
| [getFlags](#method-getflags) | `public function getFlags(): array` |
| [setWaitFor](#method-setwaitfor) | `public function setWaitFor(array $package): void` |
| [getWaitFor](#method-getwaitfor) | `public function getWaitFor(): array` |
| [setPassable](#method-setpassable) | `public function setPassable(array $passable): void` |
| [getPassable](#method-getpassable) | `public function getPassable(string $name): array` |
| [setSharedRegistry](#method-setsharedregistry) | `public function setSharedRegistry(array $shared): void` |
| [getSharedRegistry](#method-getsharedregistry) | `public function getSharedRegistry(): array` |

<a id="method-create"></a>

### `create`

[Source line 24](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L24)

```php
public static function create(?InstalledPackage $package): IRuntime;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$package` | `?InstalledPackage $package` | Package identifier or InstalledPackage metadata as indicated by the declared type. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-geteventdispatcher"></a>

### `getEventDispatcher`

[Source line 25](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L25)

```php
public function getEventDispatcher(): EventDispatcher;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-seteventdispatcher"></a>

### `setEventDispatcher`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L27)

```php
public function setEventDispatcher(EventDispatcher $eventDispatcher): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$eventDispatcher` | `EventDispatcher $eventDispatcher` | Dispatcher used for synchronous listener registration/dispatch and context propagation. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getruntimeid"></a>

### `getRuntimeId`

[Source line 32](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L32)

```php
public function getRuntimeId(): int;
```


Returns the identifier of the runtime.
@return int

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getruntimename"></a>

### `getRuntimeName`

[Source line 34](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L34)

```php
public function getRuntimeName(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setruntimestatus"></a>

### `setRuntimeStatus`

[Source line 36](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L36)

```php
public function setRuntimeStatus(ERuntimeStatus $status): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$status` | `ERuntimeStatus $status` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getruntimestatus"></a>

### `getRuntimeStatus`

[Source line 38](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L38)

```php
public function getRuntimeStatus(): ERuntimeStatus;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getpackage"></a>

### `getPackage`

[Source line 40](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L40)

```php
public function getPackage(): InstalledPackage;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getrootpath"></a>

### `getRootPath`

[Source line 42](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L42)

```php
public function getRootPath(): string;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setflags"></a>

### `setFlags`

[Source line 44](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L44)

```php
public function setFlags (array $flags): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$flags` | `array $flags` | List of runtime flag cases; invalid non-enum entries fail normalization. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getflags"></a>

### `getFlags`

[Source line 46](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L46)

```php
public function getFlags(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setwaitfor"></a>

### `setWaitFor`

[Source line 48](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L48)

```php
public function setWaitFor(array $package): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$package` | `array $package` | Package identifier or InstalledPackage metadata as indicated by the declared type. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getwaitfor"></a>

### `getWaitFor`

[Source line 50](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L50)

```php
public function getWaitFor(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setpassable"></a>

### `setPassable`

[Source line 52](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L52)

```php
public function setPassable(array $passable): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$passable` | `array $passable` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getpassable"></a>

### `getPassable`

[Source line 53](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L53)

```php
public function getPassable(string $name): array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-setsharedregistry"></a>

### `setSharedRegistry`

[Source line 54](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L54)

```php
public function setSharedRegistry(array $shared): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$shared` | `array $shared` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-getsharedregistry"></a>

### `getSharedRegistry`

[Source line 55](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/interface/IRuntime.php#L55)

```php
public function getSharedRegistry(): array;
```


Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

## Related types

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [package\model\InstalledPackage](Internals-Package-Model-InstalledPackage)

- [runtime\enums\ERuntimeStatus](Internals-Runtime-Enums-ERuntimeStatus)
