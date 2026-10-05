# `cli\commands\PackageManager\Install`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

CLI package installer wiring archive extraction, movement, storage registration, and package repository.

## How it works

The CLI uses the same package bootstrap as web requests but skips request routing. Packages can register commands before dispatch. The handler calls execute(command,args), then prints result(). The interactive loop continues until EOF.

## Declaration and source

Source: [awt_src/classes/cli/commands/PackageManager/Install.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/cli/commands/PackageManager/Install.php) (declaration near line 17).

```php
readonly class Install
```

Related contracts and collaborators (including the parent reference where available):

- [`installer\package\Extractor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-Extractor)
- [`installer\package\PackageInstaller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-PackageInstaller)
- [`installer\package\PackageMover`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-PackageMover)
- [`installer\package\PackageStorageTreeGenerator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Package-PackageStorageTreeGenerator)
- [`package\manifest\exceptions\ManifestReaderException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Exceptions-ManifestReaderException)
- [`package\model\repository\PackageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Repository-PackageRepository)
- [`vfs\storage\StorageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageRepository)
- [`vfs\storage\services\LocalFileSystemService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Services-LocalFileSystemService)
- [`vfs\transient\TransientStorageEntry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Transient-TransientStorageEntry)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$packagePath`

```php
private string $packagePath;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `install()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        private string $packagePath
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private string $packagePath` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `install()`

Runs the install operation.

```php
public function install(): void
```

Return contract: `void`.

Source PHPDoc declares: `ManifestReaderException`, `JsonException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$temp = TEMP . 'installer';

        $entry = new TransientStorageEntry("target", $this->packagePath);
        $extractor = new Extractor(new ZipArchive(), $entry, $temp);
        $mover = new PackageMover($temp, PACKAGES);
        $treeGenerator = new PackageStorageTreeGenerator(
            new LocalFileSystemService(),
            new StorageRepository()
        );

        $repo = new PackageRepository();

        $packageInstaller = new PackageInstaller(
            $extractor,
            $mover,
            $treeGenerator,
            $repo
        );

        $packageInstaller->install();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace cli\commands\PackageManager;

use installer\package\Extractor;
use installer\package\PackageInstaller;
use installer\package\PackageMover;
use installer\package\PackageStorageTreeGenerator;
use JsonException;
use package\manifest\exceptions\ManifestReaderException;
use package\model\repository\PackageRepository;
use vfs\storage\services\LocalFileSystemService;
use vfs\storage\StorageRepository;
use vfs\transient\TransientStorageEntry;
use ZipArchive;

// Integration helper: caller supplies the initialized component and inputs.
function useInstall(\cli\commands\PackageManager\Install $component): void
{
    $component->install();
}
```

For a complete feature workflow, see [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
