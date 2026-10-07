# installer\package\PackageInstaller

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/package/PackageInstaller.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageInstaller.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use installer\events\PackageInstalledEvent;
use installer\interfaces\package\IExtractor;
use installer\interfaces\package\IPackageInstaller;
use installer\interfaces\package\IPackageMover;
use installer\interfaces\package\IPackageStorageTreeGenerator;
use package\manifest\exceptions\ManifestReaderException;
use package\manifest\reader\ManifestReader;
use package\model\repository\interfaces\IPackageRepository;
use RuntimeException;
```


## PackageInstaller

### Declaration and architectural role

```php
readonly class PackageInstaller implements IPackageInstaller
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private IExtractor                   $extractor` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private IPackageMover                $mover` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private IPackageStorageTreeGenerator $storageGenerator` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private IPackageRepository           $packageRepository` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private PackageAssetLinks            $assetLinks = new PackageAssetLinks()` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private IExtractor $extractor, private IPackageMover $mover, private IPackageStorageTreeGenerator $storageGenerator, private IPackageRepository $packageRepository, private PackageAssetLinks $assetLinks = new PackageAssetLinks(), )` |
| [install](#method-install) | `public function install(): bool` |
| [update](#method-update) | `public function update(): bool` |
| [apply](#method-apply) | `private function apply(bool $updating): bool` |
| [applyExtracted](#method-applyextracted) | `private function applyExtracted(string $extractedBase, bool $updating): bool` |
| [execute](#method-execute) | `public function execute(): bool` |
| [findPackageDir](#method-findpackagedir) | `private function findPackageDir(string $extractedBase): string` |
| [cleanup](#method-cleanup) | `private function cleanup(string $dir): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageInstaller.php#L17)

```php
public function __construct(
        private IExtractor                   $extractor,
        private IPackageMover                $mover,
        private IPackageStorageTreeGenerator $storageGenerator,
        private IPackageRepository           $packageRepository,
        private PackageAssetLinks            $assetLinks = new PackageAssetLinks(),
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$extractor` | `private IExtractor $extractor` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$mover` | `private IPackageMover $mover` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$storageGenerator` | `private IPackageStorageTreeGenerator $storageGenerator` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$packageRepository` | `private IPackageRepository $packageRepository` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$assetLinks` | `private PackageAssetLinks $assetLinks = new PackageAssetLinks()` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-install"></a>

### `install`

[Source line 30](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageInstaller.php#L30)

```php
public function install(): bool
```


@throws ManifestReaderException
@throws \JsonException

Return expressions (including local callbacks): `$this->apply(false)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     * @throws ManifestReaderException
     * @throws \JsonException
     */
    public function install(): bool { return $this->apply(false); }
```


</details>

<a id="method-update"></a>

### `update`

[Source line 31](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageInstaller.php#L31)

```php
public function update(): bool
```


Return expressions (including local callbacks): `$this->apply(true)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function update(): bool { return $this->apply(true); }
```


</details>

<a id="method-apply"></a>

### `apply`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageInstaller.php#L33)

```php
private function apply(bool $updating): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$updating` | `bool $updating` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$this->applyExtracted($extractedBase, $updating)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function apply(bool $updating): bool
    {
        $this->extractor->extract();
        $extractedBase = $this->extractor->getDestination();
        try {
            return $this->applyExtracted($extractedBase, $updating);
        } finally {
            $this->cleanup($extractedBase);
        }
    }
```


</details>

<a id="method-applyextracted"></a>

### `applyExtracted`

[Source line 44](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageInstaller.php#L44)

```php
private function applyExtracted(string $extractedBase, bool $updating): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$extractedBase` | `string $extractedBase` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$updating` | `bool $updating` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `false`; `true`.

Explicit exceptions: `RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

External effects include `mkdir`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function applyExtracted(string $extractedBase, bool $updating): bool
    {
        global $eventDispatcher;
        $packageDir = is_file($extractedBase . DIRECTORY_SEPARATOR . 'manifest.json')
            ? $extractedBase : $this->findPackageDir($extractedBase);

        $manifestPath = $packageDir . DIRECTORY_SEPARATOR . 'manifest.json';

        $manifest = ManifestReader::readFile($manifestPath);
        if (defined('AWT_VERSION') && (version_compare(AWT_VERSION, $manifest['minimum_awt_version'], '<')
            || (!empty($manifest['maximum_awt_version']) && version_compare(AWT_VERSION, $manifest['maximum_awt_version'], '>')))) {
            throw new RuntimeException('Package is incompatible with this AWT version.');
        }
        $installedPackage = $this->packageRepository->getPackage($manifest['name']);
        if ($updating && $installedPackage === null) {
            throw new RuntimeException("Package is not installed: {$manifest['name']}.");
        }
        if (!$updating && $installedPackage !== null) {
            throw new RuntimeException("Package is already installed: {$manifest['name']}. Use the update workflow.");
        }
        foreach ($manifest['dependencies'] as $data) {
            $dependency = \package\dependency\Dependency::fromArray($data);
            $installed = $this->packageRepository->getPackage($dependency->name);
            if ($installed === null || !\package\dependency\Dependency::matchesVersion($installed['version'], $dependency->version)) {
                throw new RuntimeException("Required dependency is missing or incompatible: {$dependency->name} {$dependency->version}");
            }
        }

        $verifyManifest  = new VerifyManifest($manifest);
        $verifyStructure = new VerifyStructure($packageDir);
        $preparer        = new PrepareInstallation($verifyManifest, $verifyStructure);

        if (!$preparer->prepare()->verify()) {
            return false;
        }

        $packageName = $manifest['name'];
        $destination = rtrim(PACKAGES, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR . str_replace(' ', '', $packageName);

        if (!is_dir($destination) && !mkdir($destination, 0755, true) && !is_dir($destination)) {
            throw new RuntimeException("Failed to create package directory: {$destination}");
        }

        $this->mover->setSource($packageDir);
        $this->mover->setDestination($destination);
        $this->mover->move();

        $manifestReader = new ManifestReader($packageName);
        $forDb = $manifestReader->getManifest();
        // Dependencies are persisted; startup never needs to reread the manifest.
        if ($updating) {
            $packageId = (int) $installedPackage['id'];
            // Optional metadata omitted from an update keeps its installed value.
            $forDb = array_merge($installedPackage, $forDb);
            if (!$this->packageRepository->updatePackage($packageId, $forDb)) {
                throw new RuntimeException("Failed to update package '{$packageName}'.");
            }
        } else {
            $packageId = $this->packageRepository->newPackage($forDb);
        }

        if ($packageId === null) {
            throw new RuntimeException("Failed to register package '{$packageName}' in the database.");
        }

        $dataDir = $destination . DIRECTORY_SEPARATOR . 'data';
        if (is_dir($dataDir)) {
            $this->storageGenerator->setSource($dataDir);
            $this->storageGenerator->setDestination(
                PACKAGE_STORAGE . $packageName
            );
            $this->storageGenerator->setBaseUrl('/packages/' . $packageName);
            $this->storageGenerator->setPackageId($packageId);
            $this->storageGenerator->buildStorageTree()->generate();
            $this->storageGenerator->registerItems();
            $this->assetLinks->register($packageId, PACKAGE_STORAGE . $packageName, $manifest);
        }

        $hookFile = $destination . DIRECTORY_SEPARATOR . ($updating ? 'update.php' : 'install.php');
        if (is_file($hookFile)) {
            $hook = \object\ObjectHandler::createObjectFromFile($hookFile);
            if ($updating && $hook instanceof \package\install\interfaces\IPackageUpdate) {
                if (!$hook->update($packageId, $packageName)) throw new RuntimeException('Package update hook failed.');
            } elseif (!$updating && $hook instanceof \package\install\interfaces\IPackageInstall) {
                if (!$hook->postInstall($packageId, $packageName)) throw new RuntimeException('Package post-install hook failed.');
            } elseif ($updating && $hook instanceof \installer\interfaces\package\actions\IPostUpdate) {
                $hook->postUpdate($packageId);
            } elseif (!$updating && $hook instanceof \installer\interfaces\package\actions\IPostInstall) {
                $hook->postInstall($packageId);
            } else {
                throw new RuntimeException('Package hook does not implement the required install/update contract.');
            }
        }
        $e = $updating ? new \installer\events\PackageUpdatedEvent() : new PackageInstalledEvent();
        $e->setId($packageId);
        $e->setManifest($manifest);
        if ($eventDispatcher instanceof \event\EventDispatcher) $eventDispatcher->dispatch($e);

        return true;
    }
```


</details>

<a id="method-execute"></a>

### `execute`

[Source line 148](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageInstaller.php#L148)

```php
public function execute(): bool
```


Return expressions (including local callbacks): `true`.

Explicit exceptions: `RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function execute(): bool
    {
        if (!$this->install()) {
            throw new RuntimeException("Package installation failed.");
        }

        return true;
    }
```


</details>

<a id="method-findpackagedir"></a>

### `findPackageDir`

[Source line 157](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageInstaller.php#L157)

```php
private function findPackageDir(string $extractedBase): string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$extractedBase` | `string $extractedBase` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$fullPath`; `$extractedBase`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function findPackageDir(string $extractedBase): string
    {
        $scan = scandir($extractedBase);
        foreach ($scan as $entry) {
            if ($entry === '.' || $entry === '..') {
                continue;
            }
            $fullPath = $extractedBase . DIRECTORY_SEPARATOR . $entry;
            if (is_dir($fullPath) && is_file($fullPath . DIRECTORY_SEPARATOR . 'manifest.json')) {
                return $fullPath;
            }
        }

        return $extractedBase;
    }
```


</details>

<a id="method-cleanup"></a>

### `cleanup`

[Source line 173](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/PackageInstaller.php#L173)

```php
private function cleanup(string $dir): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$dir` | `string $dir` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


External effects include `unlink`, `rmdir`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function cleanup(string $dir): void
    {
        if (!is_dir($dir) || is_link($dir)) {
            return;
        }

        $scan = scandir($dir);
        foreach ($scan as $entry) {
            if ($entry === '.' || $entry === '..') {
                continue;
            }
            $path = $dir . DIRECTORY_SEPARATOR . $entry;
            is_dir($path) && !is_link($path) ? $this->cleanup($path) : unlink($path);
        }

        rmdir($dir);
    }
```


</details>

## Related types

- [event\EventDispatcher](Internals-Event-EventDispatcher)

- [installer\events\PackageInstalledEvent](Internals-Installer-Events-PackageInstalledEvent)

- [installer\events\PackageUpdatedEvent](Internals-Installer-Events-PackageUpdatedEvent)

- [installer\interfaces\package\IExtractor](Internals-Installer-Interfaces-Package-IExtractor)

- [installer\interfaces\package\IPackageInstaller](Internals-Installer-Interfaces-Package-IPackageInstaller)

- [installer\interfaces\package\IPackageMover](Internals-Installer-Interfaces-Package-IPackageMover)

- [installer\interfaces\package\IPackageStorageTreeGenerator](Internals-Installer-Interfaces-Package-IPackageStorageTreeGenerator)

- [installer\interfaces\package\actions\IPostInstall](Internals-Installer-Interfaces-Package-Actions-IPostInstall)

- [installer\interfaces\package\actions\IPostUpdate](Internals-Installer-Interfaces-Package-Actions-IPostUpdate)

- [object\ObjectHandler](Internals-Object-ObjectHandler)

- [package\dependency\Dependency](Internals-Package-Dependency-Dependency)

- [package\manifest\exceptions\ManifestReaderException](Internals-Package-Manifest-Exceptions-ManifestReaderException)

- [package\manifest\reader\ManifestReader](Internals-Package-Manifest-Reader-ManifestReader)

- [package\model\repository\interfaces\IPackageRepository](Internals-Package-Model-Repository-Interfaces-IPackageRepository)
