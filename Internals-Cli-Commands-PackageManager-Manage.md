# cli\commands\PackageManager\Manage

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-CLI) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [awt_src/classes/cli/commands/PackageManager/Manage.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManager/Manage.php) · Snapshot `8411f4287706`.

The CLI registers command objects and executes one command, then returns to a readline loop. Help and clear have special handling in the loop.

## Imports and dependencies

```php
use package\model\repository\interfaces\IPackageRepository;
```


## Manage

### Declaration and architectural role

```php
readonly class Manage
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private IPackageRepository $packageRepository` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private int $packageId` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private IPackageRepository $packageRepository, private int $packageId )` |

<a id="method-__construct"></a>

### `__construct`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManager/Manage.php#L9)

```php
public function __construct(
        private IPackageRepository $packageRepository,
        private int $packageId
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packageRepository` | `private IPackageRepository $packageRepository` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$packageId` | `private int $packageId` | Installed package ID used for metadata/schema/storage ownership. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

## Related types

- [package\model\repository\interfaces\IPackageRepository](Internals-Package-Model-Repository-Interfaces-IPackageRepository)
