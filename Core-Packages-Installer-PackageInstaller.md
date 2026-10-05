# `packages\installer\PackageInstaller`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Coordinates archive validation/extraction, package placement, metadata registration, and installation hooks.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/installer/PackageInstaller.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/installer/PackageInstaller.php) (declaration near line 22).

```php
class PackageInstaller
```

Related contracts and collaborators (including the parent reference where available):

- [`admin\Admin`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Admin-Admin)
- [`data\DataManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-DataManager)
- [`data\enums\EDataOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-Enums-EDataOwnerType)
- [`data\enums\EDataType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-Enums-EDataType)
- [`data\models\DataModel`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-Models-DataModel)
- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`object\ObjectHandler`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectHandler)
- [`packages\ManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-ManifestReader)
- [`packages\Package`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Package)
- [`packages\enums\EPackageType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Enums-EPackageType)
- [`packages\installer\interface\IPackageInstall`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Installer-Interface-IPackageInstall)
- [`packages\installer\interface\IPackageUpdate`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Installer-Interface-IPackageUpdate)
- [`packages\manager\PackageManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Manager-PackageManager)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$package`

```php
public Package $package;
```

Used by `__construct()`, `extractPackage()`, `installPackage()`, `transferPackageFiles()`, `extractData()`. These operations describe how the state is initialized, read, or changed.

### `$admin`

```php
public Admin $admin;
```

Used by `__construct()`, `installPackage()`. These operations describe how the state is initialized, read, or changed.

### `$storeId`

```php
public ?int $storeId;
```

Used by `__construct()`, `installPackage()`. These operations describe how the state is initialized, read, or changed.

### `$path`

```php
private string $path;
```

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$databaseManager`

```php
private DatabaseManager $databaseManager;
```

Used by `__construct()`, `installPackage()`, `extractData()`. These operations describe how the state is initialized, read, or changed.

### `$dataManager`

```php
private DataManager $dataManager;
```

Used by `__construct()`, `uploadPackage()`, `installPackage()`, `extractData()`, `cleanUp()`. These operations describe how the state is initialized, read, or changed.

### `$packageFile`

```php
private array $packageFile;
```

Used by `__construct()`, `uploadPackage()`. These operations describe how the state is initialized, read, or changed.

### `$tempName`

```php
private string $tempName;
```

Used by `__construct()`, `uploadPackage()`, `extractPackage()`, `installPackage()`, `transferPackageFiles()`, `clearTempFiles()`. These operations describe how the state is initialized, read, or changed.

### `$extension`

```php
private string $extension;
```

Used by `__construct()`, `uploadPackage()`. These operations describe how the state is initialized, read, or changed.

### `$owner`

```php
private ?string $owner = null;
```

Declared default: `null`.

Used by `setDataOwner()`, `uploadPackage()`. These operations describe how the state is initialized, read, or changed.

### `$data`

```php
private DataModel|bool $data;
```

Used by `uploadPackage()`, `extractPackage()`, `extractData()`, `cleanUp()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(array $packageFile, ?int $storeId = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $packageFile` | See signature for accepted type and optional default. |
| `?int $storeId = null` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->packageFile = $packageFile;
        $this->package = new Package();
        $this->admin = new Admin();
        $this->storeId = $storeId;
        $this->databaseManager = new DatabaseManager();
        $this->dataManager = new DataManager();

        $this->tempName = substr(hash("md5", $this->packageFile['name']), 0, 10);
        $this->extension = explode(".", $this->packageFile['name'])[1];
```

</details>

### `setDataOwner()`

Runs the setDataOwner operation. Updates `$this->owner`. Returns this instance for chaining on the successful path.

```php
public function setDataOwner(string $owner): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $owner` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->owner = $owner;
        return $this;
```

</details>

### `uploadPackage()`

Runs the uploadPackage operation. Updates `$this->data`. Returns this instance for chaining on the successful path.

```php
public function uploadPackage(bool $local = true): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `bool $local = true` | See signature for accepted type and optional default. |

Return contract: `self`.

Source PHPDoc declares: `ErrorException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$name = $this->tempName . "." . $this->extension;
        $this->data = $this->dataManager
            ->uploadData($this->packageFile, $name, "temp", "System", $this->owner, $local);

        return $this;
```

</details>

### `extractPackage()`

Runs the extractPackage operation. Updates `$this->package`. Returns this instance for chaining on the successful path.

```php
public function extractPackage(bool $local = true): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `bool $local = true` | See signature for accepted type and optional default. |

Return contract: `self`.

Source PHPDoc declares: `ErrorException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$zip = new ZipArchive();

        $zip->open($this->data->getLocation($local));
        $zip->extractTo(TEMP . $this->tempName);
        $zip->close();

        $manifestReader = new ManifestReader(TEMP . $this->tempName);
        $this->package = $manifestReader->readManifest()->createPackage();
        return $this;
```

</details>

### `installPackage()`

Runs the installPackage operation. Returns this instance for chaining on the successful path.

```php
public function installPackage(): self
```

Return contract: `self`.

Source PHPDoc declares: `\Exception`. Refer to the implementation below for the actual branches.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$installed = true;

        if(!is_dir(PACKAGES . str_replace(" ", "", $this->package->name)))
            $installed = false;

        if(!$installed) {
            mkdir(PACKAGES . str_replace(" ", "", $this->package->name), 0755, true);

            $this->dataManager->createOwnerDirectories($this->package->name);


            $type = match ($this->package->getPackageType()) {
                EPackageType::Plugin => 1,
                EPackageType::Theme => 2,
                EPackageType::System => 0,
            };

            $installedBy = null;
            if ($this->admin->checkAuthentication())
                $installedBy = $this->admin->getParam("id");

            $insert = [
                'store_id' => $this->storeId,
                'installed_by' => $installedBy,
                'name' => $this->package->name,
                'description' => $this->package->description,
                'icon' => null,
                'preview_image' => null,
                'license' => $this->package->license,
                'license_url' => $this->package->licenseUrl,
                'author' => $this->package->author,
                'version' => $this->package->getVersion(),
                'minimum_awt_version' => $this->package->getMinimumAwtVersion(),
                'maximum_awt_version' => $this->package->getMaximumAwtVersion(),
                'type' => $type,
                'system_package' => $this->package->systemPackage ? 1 : 0,
                'dependencies' => json_encode($this->package->dependencies, JSON_THROW_ON_ERROR)
            ];


            $this->package->setId($this->databaseManager->table("awt_package")->
            insert($insert)->executeInsert());

            if (file_exists(TEMP . $this->tempName . "/install.php")) {
                $installAction = ObjectHandler::createObjectFromFile(TEMP . $this->tempName . "/install.php");

                if ($installAction instanceof IPackageInstall) {
                    $installAction->postInstall($this->package->getId(), $this->package->name);
                }
            }

            if ($this->package->systemPackage) {
                $pm = new PackageManager();
                $pm->enablePackage($this->package->getId());
            }
        } else {

            $this->package->setId($this->databaseManager->table("awt_package")->select(["id"])->where(["name" => $this->package->name])->get()[0]["id"]);


            if($this->package->systemPackage) {
                $update["status"] = 1;
            }

            $update = [
                'store_id' => $this->storeId,
                'name' => $this->package->name,
                'description' => $this->package->description,
                'icon' => null,
                'preview_image' => null,
                'license' => $this->package->license,
                'license_url' => $this->package->licenseUrl,
                'author' => $this->package->author,
                'version' => $this->package->getVersion(),
                'minimum_awt_version' => $this->package->getMinimumAwtVersion(),
                'maximum_awt_version' => $this->package->getMaximumAwtVersion(),
                'system_package' => $this->package->systemPackage ? 1 : 0,
                'dependencies' => json_encode($this->package->dependencies, JSON_THROW_ON_ERROR)
            ];

            $this->databaseManager->table("awt_package")->where(["id" => $this->package->getId()])->update($update);

            if (file_exists(TEMP . $this->tempName . "/update.php")) {
                $installAction = ObjectHandler::createObjectFromFile(TEMP . $this->tempName . "/update.php");

                if ($installAction instanceof IPackageUpdate) {
                    $installAction->update($this->package->getId(), $this->package->name);
                }
            }
        }

        return $this;
```

</details>

### `transferPackageFiles()`

Runs the transferPackageFiles operation. Uses `moveFiles()`. Returns this instance for chaining on the successful path.

```php
public function transferPackageFiles(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$from = TEMP . $this->tempName;
        $to = PACKAGES . $this->package->name;

        $this->moveFiles($from, $to);

        return $this;
```

</details>

### `moveFiles()`

Runs the moveFiles operation. Uses `moveFiles()`.

```php
private function moveFiles(string $from, string $to): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $from` | See signature for accepted type and optional default. |
| `string $to` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$files = new FilesystemIterator($from, FilesystemIterator::SKIP_DOTS);

        foreach ($files as $file) {
            $destPath = $to . DIRECTORY_SEPARATOR . $file->getBasename();

            if ($file->isDir()) {
                mkdir($destPath, 755, true);
                $this->moveFiles($file->getPathname(), $destPath);
            } else {
                rename($file->getPathname(), $destPath);
            }
        }
```

</details>

### `extractData()`

Runs the extractData operation. Returns this instance for chaining on the successful path.

```php
public function extractData(): self
```

Return contract: `self`.

Source PHPDoc declares: `ErrorException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$dataDir = PACKAGES . $this->package->name . DIRECTORY_SEPARATOR . "data";

        if (!file_exists($dataDir) || !is_dir($dataDir)) {
            return $this;
        }

        $allowedTypes = [
            "audio",
            "image",
            "video",
            "icon",
            "other",
            "document",
        ];

        $scanResult = scandir($dataDir);

        if ($scanResult === false) {
            return $this;
        }

        $scanned = array_diff($scanResult, ['.', '..']);
        $filtered = array_intersect($scanned, $allowedTypes);

        foreach ($filtered as $dir) {
            $dirPath = $dataDir . "/" . $dir;
            if (!is_dir($dirPath)) {
                continue;
            }

            $content = array_diff(scandir($dirPath), ['.', '..']);
            $type = match ($dir) {
                "audio" => EDataType::Audio,
                "image" => EDataType::Image,
                "video" => EDataType::Video,
                "other" => EDataType::Other,
                "document" => EDataType::Document,
                "icon" => EDataType::Icon,
                default => null
            };

            foreach ($content as $file) {
                $filePath = $dirPath . "/" . $file;


                if (!is_file($filePath)) {
                    continue;
                }

                $fileData = [
                    "name" => basename($filePath),
                    "type" => mime_content_type($filePath),
                    "tmp_name" => $filePath,
                ];

                $data = $this->dataManager->uploadData($fileData, $fileData["name"], $dir, "Package", $this->package->name, true);

                if(gettype($this->data) != "object")
                    continue;

                if ($fileData["name"] == $this->package->getIcon()) {
                    $this->databaseManager->table("awt_package")->where(["id" => $this->package->getId()])
                        ->update([
                            "icon" => "/awt_data" . explode("awt_data", $data->getLocation())[1],
                        ]);
                }


                if ($fileData["name"] == $this->package->getPreviewImage()) {
                    $this->databaseManager->table("awt_package")->where(["id" => $this->package->getId()])
                        ->update([
                            "preview_image" => explode("awt_data", $data->getLocation())[1],
                        ]);
                }

            }
        }


        return $this;
```

</details>

### `cleanUp()`

Runs the cleanUp operation. Uses `clearTempFiles()`.

```php
public function cleanUp(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if(gettype($this->data) != "object")
            return;

        $this->dataManager->fetchData($this->data->id);
        $this->dataManager->deleteData($this->data->id);
        $this->clearTempFiles();
```

</details>

### `clearTempFiles()`

Runs the clearTempFiles operation. Uses `clearTempFiles()`.

```php
private function clearTempFiles(?string $dir = null): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $dir = null` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$dir = $dir ?? TEMP . $this->tempName;
        if (!is_dir($dir)) {
            return;
        }

        $scan = array_diff(scandir($dir), ['.', '..']);

        foreach ($scan as $item) {
            $childPath = $dir . DIRECTORY_SEPARATOR . $item;

            if (is_dir($childPath) && !is_link($childPath)) {
                $this->clearTempFiles($childPath);
            } else {
                unlink($childPath);
            }
        }

        rmdir($dir);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages\installer;

use admin\Admin;
use data\DataManager;
use data\enums\EDataOwnerType;
use data\enums\EDataType;
use data\models\DataModel;
use database\DatabaseManager;
use ErrorException;
use FilesystemIterator;
use object\ObjectHandler;
use packages\enums\EPackageType;
use packages\installer\interface\IPackageInstall;
use packages\installer\interface\IPackageUpdate;
use packages\manager\PackageManager;
use packages\ManifestReader;
use packages\Package;
use ZipArchive;

// Integration helper: caller supplies the initialized component and inputs.
function usePackageInstaller(\packages\installer\PackageInstaller $component, string $owner): void
{
    $component->setDataOwner($owner);
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
