# `installer\package\PackageInstaller`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Coordinates archive validation/extraction, package placement, metadata registration, and installation hooks.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

**Historical duplicate:** this file declares the same namespace/name as a canonical installer file. The framework autoloader maps that name to the canonical path, not this nested tree. This page records the historical file separately; do not include both definitions in one process.

## Declaration and source

Source: [awt_src/classes/installer/interfaces/installer/package/PackageInstaller.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/interfaces/installer/package/PackageInstaller.php) (declaration near line 14).

```php
readonly class PackageInstaller implements IPackageInstaller
```

Related contracts and collaborators (including the parent reference where available):

- [`installer\interfaces\package\IExtractor`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IExtractor)
- [`installer\interfaces\package\IPackageInstaller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IPackageInstaller)
- [`installer\interfaces\package\IPackageMover`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IPackageMover)
- [`installer\interfaces\package\IPackageStorageTreeGenerator`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IPackageStorageTreeGenerator)
- [`package\manifest\exceptions\ManifestReaderException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Exceptions-ManifestReaderException)
- [`package\manifest\reader\ManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Reader-ManifestReader)
- [`package\model\repository\interfaces\IPackageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Model-Repository-Interfaces-IPackageRepository)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$extractor`

```php
private IExtractor                   $extractor;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `install()`. These operations describe how the state is initialized, read, or changed.

### `$mover`

```php
private IPackageMover                $mover;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `install()`. These operations describe how the state is initialized, read, or changed.

### `$storageGenerator`

```php
private IPackageStorageTreeGenerator $storageGenerator;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `install()`. These operations describe how the state is initialized, read, or changed.

### `$packageRepository`

```php
private IPackageRepository           $packageRepository;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `install()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        private IExtractor                   $extractor,
        private IPackageMover                $mover,
        private IPackageStorageTreeGenerator $storageGenerator,
        private IPackageRepository           $packageRepository,
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private IExtractor $extractor` | See signature for accepted type and optional default. |
| `private IPackageMover $mover` | See signature for accepted type and optional default. |
| `private IPackageStorageTreeGenerator $storageGenerator` | See signature for accepted type and optional default. |
| `private IPackageRepository $packageRepository` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `install()`

Runs the install operation. Uses `findPackageDir()`, `cleanup()`.

```php
public function install(): bool
```

Return contract: `bool`.

Direct exception construction: `RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes, output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->extractor->extract();
        $extractedBase = $this->extractor->getDestination();

//        $packageDir = $this->findPackageDir($extractedBase);

        $manifestPath = $extractedBase . DIRECTORY_SEPARATOR . 'manifest.json';
        echo $extractedBase . PHP_EOL;
        echo $manifestPath . PHP_EOL;

        $manifest     = json_decode(file_get_contents($manifestPath), true, 512, JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES);

        if ($manifest === null) {
            return false;
        }

        $verifyManifest  = new VerifyManifest($manifest);
        $verifyStructure = new VerifyStructure($extractedBase);
        $preparer        = new PrepareInstallation($verifyManifest, $verifyStructure);

        if (!$preparer->prepare()->verify()) {
            return false;
        }

        $packageName = $manifest['name'];
        $destination = rtrim(PACKAGES, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR . $packageName;

        if (!is_dir($destination) && !mkdir($destination, 0755, true) && !is_dir($destination)) {
            throw new RuntimeException("Failed to create package directory: {$destination}");
        }

        $this->mover->setSource($extractedBase);
        $this->mover->setDestination($destination);
        $this->mover->move();

        $manifestReader = new ManifestReader($packageName);
        $forDb = $manifestReader->getManifest();
        unset($forDb['dependencies']);
        $packageId      = $this->packageRepository->newPackage($forDb);

        if ($packageId === null) {
            throw new RuntimeException("Failed to register package '{$packageName}' in the database.");
        }

        $dataDir = $destination . DIRECTORY_SEPARATOR . 'data';
        if (is_dir($dataDir)) {
            $this->storageGenerator->setSource($dataDir);
            $this->storageGenerator->setDestination(
                DATA . 'public' . DIRECTORY_SEPARATOR . 'packages' . DIRECTORY_SEPARATOR . $packageName
            );
            $this->storageGenerator->setBaseUrl('/packages/' . $packageName);
            $this->storageGenerator->setPackageId($packageId);
            $this->storageGenerator->buildStorageTree()->generate();
            $this->storageGenerator->registerItems();
        }

        $this->cleanup($extractedBase);

        return true;
```

</details>

### `execute()`

Runs the execute operation. Uses `install()`.

```php
public function execute(): bool
```

Return contract: `bool`.

Direct exception construction: `RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$this->install()) {
            throw new RuntimeException("Package installation failed.");
        }

        return true;
```

</details>

### `findPackageDir()`

Runs the findPackageDir operation.

```php
private function findPackageDir(string $extractedBase): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $extractedBase` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$scan = scandir($extractedBase);
        foreach ($scan as $entry) {
            if ($entry === '.' || $entry === '..') {
                continue;
            }
            $fullPath = $extractedBase . DIRECTORY_SEPARATOR . $entry;
            if (is_dir($fullPath)) {
                return $fullPath;
            }
        }

        return $extractedBase;
```

</details>

### `cleanup()`

Runs the cleanup operation. Uses `cleanup()`.

```php
private function cleanup(string $dir): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $dir` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!is_dir($dir)) {
            return;
        }

        $scan = scandir($dir);
        foreach ($scan as $entry) {
            if ($entry === '.' || $entry === '..') {
                continue;
            }
            $path = $dir . DIRECTORY_SEPARATOR . $entry;
            is_dir($path) ? $this->cleanup($path) : unlink($path);
        }

        rmdir($dir);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\package;

use installer\interfaces\package\IExtractor;
use installer\interfaces\package\IPackageInstaller;
use installer\interfaces\package\IPackageMover;
use installer\interfaces\package\IPackageStorageTreeGenerator;
use package\manifest\exceptions\ManifestReaderException;
use package\manifest\reader\ManifestReader;
use package\model\repository\interfaces\IPackageRepository;
use RuntimeException;

// Integration helper: caller supplies the initialized component and inputs.
function usePackageInstaller(\installer\package\PackageInstaller $component): void
{
    $component->install();
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
