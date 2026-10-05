# `package\model\Package`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Provides Package operations within package metadata. The declarations and implementation notes below describe the current behavior.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/model/Package.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/model/Package.php) (declaration near line 12).

```php
class Package extends Model
```

Related contracts and collaborators (including the parent reference where available):

- [`model\Model`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Model)
- [`model\exceptions\ModelCRUDException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Exceptions-ModelCRUDException)
- [`model\exceptions\ModelCreationException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Exceptions-ModelCreationException)
- [`object\ObjectCollection`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectCollection)
- [`package\dependency\Dependency`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Dependency-Dependency)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$name`

```php
public string $name = "";
```

Declared default: `""`.

Used by `getName()`, `setName()`. These operations describe how the state is initialized, read, or changed.

### `$author`

```php
public ?string $author = null;
```

Declared default: `null`.

Used by `getAuthor()`, `setAuthor()`. These operations describe how the state is initialized, read, or changed.

### `$description`

```php
public ?string $description = null;
```

Declared default: `null`.

Used by `getDescription()`, `setDescription()`. These operations describe how the state is initialized, read, or changed.

### `$icon`

```php
public ?string $icon = null;
```

Declared default: `null`.

Used by `getIcon()`, `setIcon()`. These operations describe how the state is initialized, read, or changed.

### `$preview_image`

```php
public ?string $preview_image = null;
```

Declared default: `null`.

Used by `getPreviewImage()`, `setPreviewImage()`. These operations describe how the state is initialized, read, or changed.

### `$version`

```php
public string $version = "0.0.0";
```

Declared default: `"0.0.0"`.

Used by `getVersion()`, `setVersion()`. These operations describe how the state is initialized, read, or changed.

### `$minimum_awt_version`

```php
public string $minimum_awt_version = "0.0.0";
```

Declared default: `"0.0.0"`.

Used by `getMinimumAwtVersion()`, `setMinimumAwtVersion()`. These operations describe how the state is initialized, read, or changed.

### `$maximum_awt_version`

```php
public ?string $maximum_awt_version = null;
```

Declared default: `null`.

Used by `getMaximumAwtVersion()`, `setMaximumAwtVersion()`. These operations describe how the state is initialized, read, or changed.

### `$type`

```php
public int $type = -1;
```

Declared default: `-1`.

Used by `getType()`, `setType()`. These operations describe how the state is initialized, read, or changed.

### `$system_package`

```php
public bool $system_package = false;
```

Declared default: `false`.

Used by `getSystem()`, `setSystem()`. These operations describe how the state is initialized, read, or changed.

### `$license`

```php
public ?string $license = null;
```

Declared default: `null`.

Used by `getLicense()`, `setLicense()`. These operations describe how the state is initialized, read, or changed.

### `$license_url`

```php
public ?string $license_url = null;
```

Declared default: `null`.

Used by `getLicenseUrl()`, `setLicenseUrl()`. These operations describe how the state is initialized, read, or changed.

### `$dependencies`

```php
public array|string|null $dependencies = [];
```

Declared default: `[]`.

Used by `getDependencies()`, `setDependencies()`, `encodeDependencies()`, `saveModel()`, `save()`. These operations describe how the state is initialized, read, or changed.

### `$dependenciesCollection`

```php
public ?ObjectCollection $dependenciesCollection;
```

Used by `__construct()`, `getDependenciesCollection()`, `createDependencyCollection()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(?int $id = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $id = null` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

Source PHPDoc declares: `ModelCreationException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->dependenciesCollection = new ObjectCollection();
        $this->dependenciesCollection->setStrictType(Dependency::class)->setKey("name");
        $this->paramBlackList("dependenciesCollection");

        parent::__construct();

        if ($id !== null) {
            $this->selectByID($id, "awt_package");
        }
```

</details>

### `getName()`

Returns `$this->name`.

```php
public function getName(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->name;
```

</details>

### `getAuthor()`

Returns `$this->author`.

```php
public function getAuthor(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->author;
```

</details>

### `getDescription()`

Returns `$this->description`.

```php
public function getDescription(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->description;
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

### `getPreviewImage()`

Returns `$this->preview_image`.

```php
public function getPreviewImage(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->preview_image;
```

</details>

### `getVersion()`

Returns `$this->version`.

```php
public function getVersion(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->version;
```

</details>

### `getMinimumAwtVersion()`

Returns `$this->minimum_awt_version`.

```php
public function getMinimumAwtVersion(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->minimum_awt_version;
```

</details>

### `getMaximumAwtVersion()`

Returns `$this->maximum_awt_version`.

```php
public function getMaximumAwtVersion(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->maximum_awt_version;
```

</details>

### `getType()`

Returns `$this->type`.

```php
public function getType(): int
```

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->type;
```

</details>

### `getSystem()`

Returns `$this->system_package`.

```php
public function getSystem(): bool
```

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->system_package;
```

</details>

### `getLicense()`

Returns `$this->license`.

```php
public function getLicense(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->license;
```

</details>

### `getLicenseUrl()`

Returns `$this->license_url`.

```php
public function getLicenseUrl(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->license_url;
```

</details>

### `getDependencies()`

Runs the getDependencies operation. Updates `$this->dependencies`, `$this->dependencies`, `$this->dependencies`.

```php
public function getDependencies(): ?array
```

Return contract: `?array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->dependencies ??= [];
        if (is_string($this->dependencies)) {
            $this->dependencies = json_decode($this->dependencies, true, 512, JSON_THROW_ON_ERROR);
        }
        $normalized = [];
        foreach ($this->dependencies as $data) {
            $dep = Dependency::fromArray($data);
            $normalized[] = ['name' => $dep->name, 'version' => $dep->version, 'url' => $dep->url];
        }
        return $this->dependencies = $normalized;
```

</details>

### `getDependenciesCollection()`

Returns `$this->dependenciesCollection`.

```php
public function getDependenciesCollection(): ?ObjectCollection
```

Return contract: `?ObjectCollection`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->dependenciesCollection;
```

</details>

### `setName()`

Runs the setName operation. Updates `$this->name`.

```php
public function setName(string $name): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->name = $name;
```

</details>

### `setAuthor()`

Runs the setAuthor operation. Updates `$this->author`.

```php
public function setAuthor(string $author): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $author` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->author = $author;
```

</details>

### `setDescription()`

Runs the setDescription operation. Updates `$this->description`.

```php
public function setDescription(?string $description): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $description` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->description = $description;
```

</details>

### `setIcon()`

Runs the setIcon operation. Updates `$this->icon`.

```php
public function setIcon(?string $icon): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $icon` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->icon = $icon;
```

</details>

### `setPreviewImage()`

Runs the setPreviewImage operation. Updates `$this->preview_image`.

```php
public function setPreviewImage(?string $preview_image): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $preview_image` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->preview_image = $preview_image;
```

</details>

### `setVersion()`

Runs the setVersion operation. Updates `$this->version`.

```php
public function setVersion(string $version): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $version` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->version = $version;
```

</details>

### `setMinimumAwtVersion()`

Runs the setMinimumAwtVersion operation. Updates `$this->minimum_awt_version`.

```php
public function setMinimumAwtVersion(string $minimum_awt_version): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $minimum_awt_version` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->minimum_awt_version = $minimum_awt_version;
```

</details>

### `setMaximumAwtVersion()`

Runs the setMaximumAwtVersion operation. Updates `$this->maximum_awt_version`.

```php
public function setMaximumAwtVersion(?string $maximum_awt_version): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $maximum_awt_version` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->maximum_awt_version = $maximum_awt_version;
```

</details>

### `setType()`

Runs the setType operation. Updates `$this->type`.

```php
public function setType(int $type): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $type` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->type = $type;
```

</details>

### `setSystem()`

Runs the setSystem operation. Updates `$this->system_package`.

```php
public function setSystem(bool $system_package): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `bool $system_package` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->system_package = $system_package;
```

</details>

### `setLicense()`

Runs the setLicense operation. Updates `$this->license`.

```php
public function setLicense(?string $license): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $license` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->license = $license;
```

</details>

### `setLicenseUrl()`

Runs the setLicenseUrl operation. Updates `$this->license_url`.

```php
public function setLicenseUrl(?string $licenseUrl): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $licenseUrl` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->license_url = $licenseUrl;
```

</details>

### `setDependencies()`

Runs the setDependencies operation. Updates `$this->dependencies`.

```php
public function setDependencies(?array $dependencies): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?array $dependencies` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!is_array($dependencies)) {
            $dependencies = [];
        }


        $this->dependencies = $dependencies;
```

</details>

### `createDependencyCollection()`

Runs the createDependencyCollection operation. Updates `$this->dependenciesCollection`. Uses `getDependencies()`.

```php
public function createDependencyCollection(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->dependenciesCollection = new ObjectCollection();
        $this->dependenciesCollection->setStrictType(Dependency::class)->setKey("name");
        foreach ($this->getDependencies() as $dependency) {
            $this->dependenciesCollection->add(Dependency::fromArray($dependency));
        }
```

</details>

### `encodeDependencies()`

Runs the encodeDependencies operation. Updates `$this->dependencies`.

```php
private function encodeDependencies(): void
```

Return contract: `void`.

Source PHPDoc declares: `JsonException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (is_array($this->dependencies)) {
            $this->dependencies = json_encode($this->dependencies, JSON_THROW_ON_ERROR | JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
        }
```

</details>

### `saveModel()`

Runs the saveModel operation. Updates `$this->dependencies`. Uses `getDependencies()`, `encodeDependencies()`.

```php
public function saveModel(): int|null
```

Return contract: `int&#124;null`.

Source PHPDoc declares: `ModelCRUDException`, `JsonException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$dependencies = $this->getDependencies();
        $this->encodeDependencies();
        try { return parent::saveModel(); }
        finally { $this->dependencies = $dependencies; }
```

</details>

### `save()`

Runs the save operation. Updates `$this->dependencies`. Uses `getDependencies()`, `encodeDependencies()`.

```php
public function save(): bool
```

Return contract: `bool`.

Source PHPDoc declares: `ModelCRUDException`, `JsonException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$dependencies = $this->getDependencies();
        $this->encodeDependencies();
        try { return parent::save(); }
        finally { $this->dependencies = $dependencies; }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\model;

use JsonException;
use model\exceptions\ModelCreationException;
use model\exceptions\ModelCRUDException;
use model\Model;
use object\ObjectCollection;
use package\dependency\Dependency;

// The caller supplies an initialized Package implementation/instance.
function inspectPackage(\package\model\Package $component): mixed
{
    return $component->getName();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
