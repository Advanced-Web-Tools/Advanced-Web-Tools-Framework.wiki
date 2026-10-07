# bootstrap/dev.php

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Bootstrap) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [bootstrap/dev.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/bootstrap/dev.php) · Snapshot `8411f4287706`.

Bootstrap scripts wire globals, constants and collaborators in a defined order. These files are executable entry points rather than a reusable class API.

## Imports and dependencies

```php
use installer\package\Extractor;
use installer\package\PackageInstaller;
use installer\package\PackageMover;
use installer\package\PackageStorageTreeGenerator;
use package\facade\PackageFacade;
use vfs\storage\services\LocalFileSystemService;
use vfs\storage\StorageRepository;
use vfs\transient\TransientStorageEntry;
use setting\Config;
```


## Execution and global state

The script below is executed by its caller. Constants, registered callbacks, global assignments, guards, included files and their order are preserved here. Unlike class methods, entry-point execution can start the CLI loop, route a request, emit output, or terminate the process.

```php
<?php

use installer\package\Extractor;
use installer\package\PackageInstaller;
use installer\package\PackageMover;
use installer\package\PackageStorageTreeGenerator;
use package\facade\PackageFacade;
use vfs\storage\services\LocalFileSystemService;
use vfs\storage\StorageRepository;
use vfs\transient\TransientStorageEntry;
use setting\Config;

if (DEBUG && REMOTE_INSTALL_FOR_DEVS && $_SERVER['REQUEST_METHOD'] == 'POST' && $_SERVER['REQUEST_URI'] == '/dev/install') {
    if (!isset($_FILES["package"]) || DEV_SECRET != $_POST["devSecret"]) {
        die(WEB_NAME . ": Wrong dev secret, or missing file.");
    }

    try {
        $file = $_FILES['package'];
        if (($file['error'] ?? UPLOAD_ERR_OK) !== UPLOAD_ERR_OK || !is_uploaded_file($file['tmp_name'])) {
            throw new RuntimeException('Package upload failed.');
        }
        $installer = new PackageInstaller(
            new Extractor(new ZipArchive(), new TransientStorageEntry($file['name'], $file['tmp_name']), TEMP . 'dev_installer_'),
            new PackageMover('', PACKAGES),
            new PackageStorageTreeGenerator(new LocalFileSystemService(), new StorageRepository()),
            (new PackageFacade())->getRepository()
        );
        if (($_POST['action'] ?? 'install') === 'update') {
            if (!$installer->update()) throw new RuntimeException('Package update failed.');
        } else {
            $installer->execute();
        }
    } catch (Throwable $e) {
        die($e->getMessage());
    }

    die("Installed on " . Config::getConfig("AWT", "Website Name")->getValue());
}
```


## Related types

- [installer\package\Extractor](Internals-Installer-Package-Extractor)

- [installer\package\PackageInstaller](Internals-Installer-Package-PackageInstaller)

- [installer\package\PackageMover](Internals-Installer-Package-PackageMover)

- [installer\package\PackageStorageTreeGenerator](Internals-Installer-Package-PackageStorageTreeGenerator)

- [package\facade\PackageFacade](Internals-Package-Facade-PackageFacade)

- [setting\Config](Internals-Setting-Config)

- [vfs\storage\Storage](Internals-Vfs-Storage-Storage)

- [vfs\storage\StorageRepository](Internals-Vfs-Storage-StorageRepository)

- [vfs\storage\services\LocalFileSystemService](Internals-Vfs-Storage-Services-LocalFileSystemService)

- [vfs\transient\TransientStorage](Internals-Vfs-Transient-TransientStorage)

- [vfs\transient\TransientStorageEntry](Internals-Vfs-Transient-TransientStorageEntry)
