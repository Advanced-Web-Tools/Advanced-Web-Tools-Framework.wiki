# `packages\Package`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Provides Package operations within legacy packages. The declarations and implementation notes below describe the current behavior.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/Package.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/Package.php) (declaration near line 16).

```php
class Package
```

Related contracts and collaborators (including the parent reference where available):

- [`packages\enums\EPackageStatus`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Enums-EPackageStatus)
- [`packages\enums\EPackageType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Enums-EPackageType)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$id`

```php
protected ?int $id = null;
```

Declared default: `null`.

Used by `getId()`, `setId()`, `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$storeId`

```php
protected ?string $storeId = null;
```

Declared default: `null`.

Used by `getStoreId()`, `setStoreId()`. These operations describe how the state is initialized, read, or changed.

### `$installedBy`

```php
protected ?int $installedBy = null;
```

Declared default: `null`.

Used by `getInstalledBy()`, `setInstalledBy()`, `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$name`

```php
public string $name;
```

Used by `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$description`

```php
public ?string $description = null;
```

Declared default: `null`.

Used by `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$icon`

```php
public ?string $icon = null;
```

Declared default: `null`.

Used by `getIcon()`, `setIcon()`, `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$previewImage`

```php
public ?string $previewImage = null;
```

Declared default: `null`.

Used by `getPreviewImage()`, `setPreviewImage()`, `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$version`

```php
protected ?string $version = null;
```

Declared default: `null`.

Used by `getVersion()`, `setVersion()`, `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$minimumAwtVersion`

```php
protected string $minimumAwtVersion;
```

Used by `getMinimumAwtVersion()`, `setMinimumAwtVersion()`, `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$maximumAwtVersion`

```php
protected ?string $maximumAwtVersion = null;
```

Declared default: `null`.

Used by `getMaximumAwtVersion()`, `setMaximumAwtVersion()`, `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$packageType`

```php
public EPackageType $packageType;
```

Used by `setPackageType()`, `getPackageType()`, `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$installationDate`

```php
protected ?string $installationDate = null;
```

Declared default: `null`.

Used by `getInstallationDate()`, `setInstallationDate()`, `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$license`

```php
public ?string $license = null;
```

Declared default: `null`.

Used by `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$licenseUrl`

```php
public ?string $licenseUrl = null;
```

Declared default: `null`.

Used by `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$author`

```php
public ?string $author = null;
```

Declared default: `null`.

Used by `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$packagePath`

```php
public ?string $packagePath = null;
```

Declared default: `null`.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$dependencies`

```php
public array $dependencies = [];
```

Declared default: `[]`.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$systemPackage`

```php
public bool $systemPackage = false;
```

Declared default: `false`.

Used by `getInfo()`. These operations describe how the state is initialized, read, or changed.

### `$packageStatus`

```php
public EPackageStatus $packageStatus = EPackageStatus::Disabled;
```

Declared default: `EPackageStatus::Disabled`.

Used by `getInfo()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
//TODO: Implement constructor for now obsolete
```

</details>

### `getId()`

Returns `$this->id`.

```php
public function getId(): ?int
```

Return contract: `?int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->id;
```

</details>

### `setId()`

Sets the ID of the package. Updates `$this->id`.

```php
public function setId(?int $id): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $id` | The unique identifier for the package. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->id = $id;
```

</details>

### `getStoreId()`

Returns `$this->storeId`.

```php
public function getStoreId(): ?int
```

Return contract: `?int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->storeId;
```

</details>

### `setStoreId()`

Sets the store ID of the package. Updates `$this->storeId`.

```php
public function setStoreId(?string $storeId): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $storeId` | The store identifier. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->storeId = $storeId;
```

</details>

### `getInstalledBy()`

Returns `$this->installedBy`.

```php
public function getInstalledBy(): ?int
```

Return contract: `?int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->installedBy;
```

</details>

### `setInstalledBy()`

Sets the ID of the user who installed the package. Updates `$this->installedBy`.

```php
public function setInstalledBy(?int $installedBy): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $installedBy` | The installer user ID. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->installedBy = $installedBy;
```

</details>

### `getIcon()`

Returns `$this->icon`.

```php
public function getIcon(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->icon;
```

</details>

### `setIcon()`

Sets the icon of the package. Updates `$this->icon`.

```php
public function setIcon(?string $icon): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $icon` | The path to the icon. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->icon = $icon;
```

</details>

### `getPreviewImage()`

Returns `$this->previewImage`.

```php
public function getPreviewImage(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->previewImage;
```

</details>

### `setPreviewImage()`

Sets the preview image of the package. Updates `$this->previewImage`.

```php
public function setPreviewImage(?string $previewImage): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $previewImage` | The path to the preview image. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->previewImage = $previewImage;
```

</details>

### `getVersion()`

Returns `$this->version`.

```php
public function getVersion(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->version;
```

</details>

### `setVersion()`

Sets the version of the package. Updates `$this->version`.

```php
public function setVersion(?string $version): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $version` | The version string. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->version = $version;
```

</details>

### `getMinimumAwtVersion()`

Returns `$this->minimumAwtVersion`.

```php
public function getMinimumAwtVersion(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->minimumAwtVersion;
```

</details>

### `setMinimumAwtVersion()`

Sets the minimum AWT version required for the package. Updates `$this->minimumAwtVersion`.

```php
public function setMinimumAwtVersion(?string $minimumAwtVersion): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $minimumAwtVersion` | The minimum AWT version string. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->minimumAwtVersion = $minimumAwtVersion;
```

</details>

### `getMaximumAwtVersion()`

Returns `$this->maximumAwtVersion`.

```php
public function getMaximumAwtVersion(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->maximumAwtVersion;
```

</details>

### `setMaximumAwtVersion()`

Sets the maximum AWT version supported by the package. Updates `$this->maximumAwtVersion`.

```php
public function setMaximumAwtVersion(?string $maximumAwtVersion): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $maximumAwtVersion` | The maximum AWT version string. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->maximumAwtVersion = $maximumAwtVersion;
```

</details>

### `setPackageType()`

Sets the type of the package. Updates `$this->packageType`.

```php
public function setPackageType(?EPackageType $packageType): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?EPackageType $packageType` | The type of the package (e.g., Plugin, Theme). |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->packageType = $packageType;
```

</details>

### `getPackageType()`

Returns `$this->packageType`.

```php
public function getPackageType(): ?EPackageType
```

Return contract: `?EPackageType`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->packageType;
```

</details>

### `getInstallationDate()`

Returns `$this->installationDate`.

```php
public function getInstallationDate(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->installationDate;
```

</details>

### `setInstallationDate()`

Sets the installation date of the package. Updates `$this->installationDate`.

```php
public function setInstallationDate(?string $installationDate): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $installationDate` | The installation date string. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->installationDate = $installationDate;
```

</details>

### `getInfo()`

Gets detailed information about the package.
 This method returns an array containing key details about the package, including its ID, name, description, version, license, and status.

```php
public function getInfo(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$type = match ($this->packageType) {
            EPackageType::Plugin => "Plugin",
            EPackageType::Theme => "Theme",
            default => "Unknown",
        };

        $status = match ($this->packageStatus) {
            EPackageStatus::Disabled => "Disabled",
            EPackageStatus::Active => "Active",
            default => "Unknown",
        };

        if($this->systemPackage) {
            $type = "System";
        }

        return [
            "id" => $this->id,
            "name" => $this->name,
            "description" => $this->description,
            "icon" => $this->icon,
            "version" => $this->version,
            "minimumAwtVersion" => $this->minimumAwtVersion,
            "maximumAwtVersion" => $this->maximumAwtVersion,
            "installationDate" => $this->installationDate,
            "license" => $this->license,
            "licenseUrl" => $this->licenseUrl,
            "author" => $this->author,
            "installedBy" => $this->installedBy,
            "previewImage" => $this->previewImage,
            "system" => $this->systemPackage,
            "type" => $type,
            "status" => $status,
        ];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages;

use packages\enums\EPackageStatus;
use packages\enums\EPackageType;

// The caller supplies an initialized Package implementation/instance.
function inspectPackage(\packages\Package $component): mixed
{
    return $component->getId();
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
