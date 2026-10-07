# package\model\Package

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Packages) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/package/model/Package.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php) · Snapshot `8411f4287706`.

Package metadata is persisted in awt_package. Manifest readers validate input and package services build installed models; startup executes enabled nonzero-type packages.

## Imports and dependencies

```php
use JsonException;
use model\exceptions\ModelCreationException;
use model\exceptions\ModelCRUDException;
use model\Model;
use object\ObjectCollection;
use package\dependency\Dependency;
```


## Package

### Declaration and architectural role

```php
class Package extends Model
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $name | `public string $name = "";` | Used by `getPackagePath()`, `getInfo()`, `getName()`, `getDependencies()`, `setName()`. |
| $author | `public ?string $author = null;` | Used by `getInfo()`, `getAuthor()`, `setAuthor()`. |
| $description | `public ?string $description = null;` | Used by `getInfo()`, `getDescription()`, `setDescription()`. |
| $icon | `public ?string $icon = null;` | Used by `getInfo()`, `getIcon()`, `setIcon()`. |
| $preview_image | `public ?string $preview_image = null;` | Used by `getInfo()`, `getPreviewImage()`, `setPreviewImage()`. |
| $version | `public string $version = "0.0.0";` | Used by `getInfo()`, `getVersion()`, `getDependencies()`, `setVersion()`. |
| $minimum_awt_version | `public string $minimum_awt_version = "0.0.0";` | Used by `getInfo()`, `getMinimumAwtVersion()`, `setMinimumAwtVersion()`. |
| $maximum_awt_version | `public ?string $maximum_awt_version = null;` | Used by `getInfo()`, `getMaximumAwtVersion()`, `setMaximumAwtVersion()`. |
| $type | `public int $type = -1;` | Used by `getInfo()`, `getType()`, `setType()`. |
| $system_package | `public bool $system_package = false;` | Used by `getInfo()`, `getSystem()`, `setSystem()`. |
| $license | `public ?string $license = null;` | Used by `getInfo()`, `getLicense()`, `setLicense()`. |
| $license_url | `public ?string $license_url = null;` | Used by `getInfo()`, `getLicenseUrl()`, `setLicenseUrl()`. |
| $dependencies | `public array\|string\|null $dependencies = [];` | Used by `getDependencies()`, `setDependencies()`, `encodeDependencies()`, `saveModel()`, `save()`. |
| $dependenciesCollection | `public ?ObjectCollection $dependenciesCollection;` | Used by `__construct()`, `getDependenciesCollection()`, `createDependencyCollection()`. |
| Constructor-promoted | `public function __construct(?int $id = null)` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct(?int $id = null)` |
| [getStoreId](#method-getstoreid) | `public function getStoreId(): ?string` |
| [setStoreId](#method-setstoreid) | `public function setStoreId(?string $storeId): void` |
| [getPackagePath](#method-getpackagepath) | `public function getPackagePath(): string` |
| [getInfo](#method-getinfo) | `public function getInfo(): array` |
| [getName](#method-getname) | `public function getName(): string` |
| [getAuthor](#method-getauthor) | `public function getAuthor(): ?string` |
| [getDescription](#method-getdescription) | `public function getDescription(): ?string` |
| [getIcon](#method-geticon) | `public function getIcon(): ?string` |
| [getPreviewImage](#method-getpreviewimage) | `public function getPreviewImage(): ?string` |
| [getVersion](#method-getversion) | `public function getVersion(): string` |
| [getMinimumAwtVersion](#method-getminimumawtversion) | `public function getMinimumAwtVersion(): string` |
| [getMaximumAwtVersion](#method-getmaximumawtversion) | `public function getMaximumAwtVersion(): ?string` |
| [getType](#method-gettype) | `public function getType(): int` |
| [getSystem](#method-getsystem) | `public function getSystem(): bool` |
| [getLicense](#method-getlicense) | `public function getLicense(): ?string` |
| [getLicenseUrl](#method-getlicenseurl) | `public function getLicenseUrl(): ?string` |
| [getDependencies](#method-getdependencies) | `public function getDependencies(): ?array` |
| [getDependenciesCollection](#method-getdependenciescollection) | `public function getDependenciesCollection(): ?ObjectCollection` |
| [setName](#method-setname) | `public function setName(string $name): void` |
| [setAuthor](#method-setauthor) | `public function setAuthor(string $author): void` |
| [setDescription](#method-setdescription) | `public function setDescription(?string $description): void` |
| [setIcon](#method-seticon) | `public function setIcon(?string $icon): void` |
| [setPreviewImage](#method-setpreviewimage) | `public function setPreviewImage(?string $preview_image): void` |
| [setVersion](#method-setversion) | `public function setVersion(string $version): void` |
| [setMinimumAwtVersion](#method-setminimumawtversion) | `public function setMinimumAwtVersion(string $minimum_awt_version): void` |
| [setMaximumAwtVersion](#method-setmaximumawtversion) | `public function setMaximumAwtVersion(?string $maximum_awt_version): void` |
| [setType](#method-settype) | `public function setType(int $type): void` |
| [setSystem](#method-setsystem) | `public function setSystem(bool $system_package): void` |
| [setLicense](#method-setlicense) | `public function setLicense(?string $license): void` |
| [setLicenseUrl](#method-setlicenseurl) | `public function setLicenseUrl(?string $licenseUrl): void` |
| [setDependencies](#method-setdependencies) | `public function setDependencies(?array $dependencies): void` |
| [createDependencyCollection](#method-createdependencycollection) | `public function createDependencyCollection(): void` |
| [encodeDependencies](#method-encodedependencies) | `private function encodeDependencies(): void` |
| [saveModel](#method-savemodel) | `public function saveModel(): int\|null` |
| [save](#method-save) | `public function save(): bool` |

<a id="method-__construct"></a>

### `__construct`

[Source line 41](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L41)

```php
public function __construct(?int $id = null)
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$id` | `?int $id = null` | Record or runtime identifier selected by this operation. |


@throws ModelCreationException

State writes: `$this->dependenciesCollection`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @throws ModelCreationException
     */
    public function __construct(?int $id = null)
    {
        $this->dependenciesCollection = new ObjectCollection();
        $this->dependenciesCollection->setStrictType(Dependency::class)->setKey("name");
        $this->paramBlackList("dependenciesCollection");

        parent::__construct();

        if ($id !== null) {
            $this->selectByID($id, "awt_package");
        }

    }
```


</details>

<a id="method-getstoreid"></a>

### `getStoreId`

[Source line 55](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L55)

```php
public function getStoreId(): ?string
```


Return expressions (including local callbacks): `$this->store_id`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getStoreId(): ?string { return $this->store_id; }
```


</details>

<a id="method-setstoreid"></a>

### `setStoreId`

[Source line 56](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L56)

```php
public function setStoreId(?string $storeId): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$storeId` | `?string $storeId` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->store_id`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setStoreId(?string $storeId): void { $this->store_id = $storeId; }
```


</details>

<a id="method-getpackagepath"></a>

### `getPackagePath`

[Source line 57](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L57)

```php
public function getPackagePath(): string
```


Return expressions (including local callbacks): `PACKAGES . str_replace(' ', '', $this->name)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPackagePath(): string { return PACKAGES . str_replace(' ', '', $this->name); }
```


</details>

<a id="method-getinfo"></a>

### `getInfo`

[Source line 58](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L58)

```php
public function getInfo(): array
```


Return expressions (including local callbacks): `[ 'name' => $this->name, 'description' => $this->description, 'icon' => $this->icon, 'previewImage' => $this->preview_image, 'version' => $this->version, 'minimumAwtVersion' => $this->minimum_awt_version, 'maximumAwtVersion' => $this->maximum_awt_version, 'license' => $this->license, 'licenseUrl' => $this->license_url, 'author' => $this->author, 'system' => $this->system_package, 'type' => $this->system_package ? 'System' : match ($this->type) { 0 => 'System', 1 => 'Plugin', 2 => 'Theme', default => 'Unknown', }, ]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getInfo(): array
    {
        return [
            'name' => $this->name, 'description' => $this->description,
            'icon' => $this->icon, 'previewImage' => $this->preview_image,
            'version' => $this->version, 'minimumAwtVersion' => $this->minimum_awt_version,
            'maximumAwtVersion' => $this->maximum_awt_version,
            'license' => $this->license, 'licenseUrl' => $this->license_url,
            'author' => $this->author, 'system' => $this->system_package,
            'type' => $this->system_package ? 'System' : match ($this->type) {
                0 => 'System', 1 => 'Plugin', 2 => 'Theme', default => 'Unknown',
            },
        ];
    }
```


</details>

<a id="method-getname"></a>

### `getName`

[Source line 74](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L74)

```php
public function getName(): string
```


Return expressions (including local callbacks): `$this->name`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// Getters
    public function getName(): string
    {
        return $this->name;
    }
```


</details>

<a id="method-getauthor"></a>

### `getAuthor`

[Source line 79](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L79)

```php
public function getAuthor(): ?string
```


Return expressions (including local callbacks): `$this->author`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getAuthor(): ?string
    {
        return $this->author;
    }
```


</details>

<a id="method-getdescription"></a>

### `getDescription`

[Source line 84](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L84)

```php
public function getDescription(): ?string
```


Return expressions (including local callbacks): `$this->description`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getDescription(): ?string
    {
        return $this->description;
    }
```


</details>

<a id="method-geticon"></a>

### `getIcon`

[Source line 89](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L89)

```php
public function getIcon(): ?string
```


Return expressions (including local callbacks): `$this->icon`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getIcon(): ?string
    {
        return $this->icon;
    }
```


</details>

<a id="method-getpreviewimage"></a>

### `getPreviewImage`

[Source line 94](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L94)

```php
public function getPreviewImage(): ?string
```


Return expressions (including local callbacks): `$this->preview_image`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getPreviewImage(): ?string
    {
        return $this->preview_image;
    }
```


</details>

<a id="method-getversion"></a>

### `getVersion`

[Source line 99](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L99)

```php
public function getVersion(): string
```


Return expressions (including local callbacks): `$this->version`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getVersion(): string
    {
        return $this->version;
    }
```


</details>

<a id="method-getminimumawtversion"></a>

### `getMinimumAwtVersion`

[Source line 104](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L104)

```php
public function getMinimumAwtVersion(): string
```


Return expressions (including local callbacks): `$this->minimum_awt_version`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getMinimumAwtVersion(): string
    {
        return $this->minimum_awt_version;
    }
```


</details>

<a id="method-getmaximumawtversion"></a>

### `getMaximumAwtVersion`

[Source line 109](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L109)

```php
public function getMaximumAwtVersion(): ?string
```


Return expressions (including local callbacks): `$this->maximum_awt_version`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getMaximumAwtVersion(): ?string
    {
        return $this->maximum_awt_version;
    }
```


</details>

<a id="method-gettype"></a>

### `getType`

[Source line 114](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L114)

```php
public function getType(): int
```


Return expressions (including local callbacks): `$this->type`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getType(): int
    {
        return $this->type;
    }
```


</details>

<a id="method-getsystem"></a>

### `getSystem`

[Source line 119](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L119)

```php
public function getSystem(): bool
```


Return expressions (including local callbacks): `$this->system_package`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getSystem(): bool
    {
        return $this->system_package;
    }
```


</details>

<a id="method-getlicense"></a>

### `getLicense`

[Source line 124](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L124)

```php
public function getLicense(): ?string
```


Return expressions (including local callbacks): `$this->license`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getLicense(): ?string
    {
        return $this->license;
    }
```


</details>

<a id="method-getlicenseurl"></a>

### `getLicenseUrl`

[Source line 129](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L129)

```php
public function getLicenseUrl(): ?string
```


Return expressions (including local callbacks): `$this->license_url`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getLicenseUrl(): ?string
    {
        return $this->license_url;
    }
```


</details>

<a id="method-getdependencies"></a>

### `getDependencies`

[Source line 134](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L134)

```php
public function getDependencies(): ?array
```


State writes: `$this->dependencies`.

Return expressions (including local callbacks): `$this->dependencies = $normalized`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getDependencies(): ?array
    {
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
    }
```


</details>

<a id="method-getdependenciescollection"></a>

### `getDependenciesCollection`

[Source line 148](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L148)

```php
public function getDependenciesCollection(): ?ObjectCollection
```


Return expressions (including local callbacks): `$this->dependenciesCollection`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getDependenciesCollection(): ?ObjectCollection
    {
        return $this->dependenciesCollection;
    }
```


</details>

<a id="method-setname"></a>

### `setName`

[Source line 154](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L154)

```php
public function setName(string $name): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


State writes: `$this->name`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// Setters
    public function setName(string $name): void
    {
        $this->name = $name;
    }
```


</details>

<a id="method-setauthor"></a>

### `setAuthor`

[Source line 159](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L159)

```php
public function setAuthor(string $author): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$author` | `string $author` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->author`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setAuthor(string $author): void
    {
        $this->author = $author;
    }
```


</details>

<a id="method-setdescription"></a>

### `setDescription`

[Source line 164](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L164)

```php
public function setDescription(?string $description): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$description` | `?string $description` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->description`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setDescription(?string $description): void
    {
        $this->description = $description;
    }
```


</details>

<a id="method-seticon"></a>

### `setIcon`

[Source line 169](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L169)

```php
public function setIcon(?string $icon): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$icon` | `?string $icon` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->icon`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setIcon(?string $icon): void
    {
        $this->icon = $icon;
    }
```


</details>

<a id="method-setpreviewimage"></a>

### `setPreviewImage`

[Source line 174](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L174)

```php
public function setPreviewImage(?string $preview_image): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$preview_image` | `?string $preview_image` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->preview_image`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setPreviewImage(?string $preview_image): void
    {
        $this->preview_image = $preview_image;
    }
```


</details>

<a id="method-setversion"></a>

### `setVersion`

[Source line 179](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L179)

```php
public function setVersion(string $version): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$version` | `string $version` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->version`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setVersion(string $version): void
    {
        $this->version = $version;
    }
```


</details>

<a id="method-setminimumawtversion"></a>

### `setMinimumAwtVersion`

[Source line 184](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L184)

```php
public function setMinimumAwtVersion(string $minimum_awt_version): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$minimum_awt_version` | `string $minimum_awt_version` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->minimum_awt_version`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setMinimumAwtVersion(string $minimum_awt_version): void
    {
        $this->minimum_awt_version = $minimum_awt_version;
    }
```


</details>

<a id="method-setmaximumawtversion"></a>

### `setMaximumAwtVersion`

[Source line 189](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L189)

```php
public function setMaximumAwtVersion(?string $maximum_awt_version): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$maximum_awt_version` | `?string $maximum_awt_version` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->maximum_awt_version`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setMaximumAwtVersion(?string $maximum_awt_version): void
    {
        $this->maximum_awt_version = $maximum_awt_version;
    }
```


</details>

<a id="method-settype"></a>

### `setType`

[Source line 194](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L194)

```php
public function setType(int $type): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$type` | `int $type` | Expected class/type or enum selection according to the signature. |


State writes: `$this->type`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setType(int $type): void
    {
        $this->type = $type;
    }
```


</details>

<a id="method-setsystem"></a>

### `setSystem`

[Source line 199](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L199)

```php
public function setSystem(bool $system_package): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$system_package` | `bool $system_package` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->system_package`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setSystem(bool $system_package): void
    {
        $this->system_package = $system_package;
    }
```


</details>

<a id="method-setlicense"></a>

### `setLicense`

[Source line 204](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L204)

```php
public function setLicense(?string $license): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$license` | `?string $license` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->license`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setLicense(?string $license): void
    {
        $this->license = $license;
    }
```


</details>

<a id="method-setlicenseurl"></a>

### `setLicenseUrl`

[Source line 209](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L209)

```php
public function setLicenseUrl(?string $licenseUrl): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$licenseUrl` | `?string $licenseUrl` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->license_url`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setLicenseUrl(?string $licenseUrl): void
    {
        $this->license_url = $licenseUrl;
    }
```


</details>

<a id="method-setdependencies"></a>

### `setDependencies`

[Source line 214](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L214)

```php
public function setDependencies(?array $dependencies): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$dependencies` | `?array $dependencies` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->dependencies`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setDependencies(?array $dependencies): void
    {
        if (!is_array($dependencies)) {
            $dependencies = [];
        }


        $this->dependencies = $dependencies;
    }
```


</details>

<a id="method-createdependencycollection"></a>

### `createDependencyCollection`

[Source line 225](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L225)

```php
public function createDependencyCollection(): void
```


State writes: `$this->dependenciesCollection`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function createDependencyCollection(): void
    {
        $this->dependenciesCollection = new ObjectCollection();
        $this->dependenciesCollection->setStrictType(Dependency::class)->setKey("name");
        foreach ($this->getDependencies() as $dependency) {
            $this->dependenciesCollection->add(Dependency::fromArray($dependency));
        }
    }
```


</details>

<a id="method-encodedependencies"></a>

### `encodeDependencies`

[Source line 237](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L237)

```php
private function encodeDependencies(): void
```


@throws JsonException

State writes: `$this->dependencies`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @throws JsonException
     */
    private function encodeDependencies(): void
    {
        if (is_array($this->dependencies)) {
            $this->dependencies = json_encode($this->dependencies, JSON_THROW_ON_ERROR | JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
        }
    }
```


</details>

<a id="method-savemodel"></a>

### `saveModel`

[Source line 248](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L248)

```php
public function saveModel(): int|null
```


@throws ModelCRUDException
@throws JsonException

State writes: `$this->model_source`, `$this->dependencies`.

Return expressions (including local callbacks): `parent::saveModel()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @throws ModelCRUDException
     * @throws JsonException
     */
    public function saveModel(): int|null
    {
        $dependencies = $this->getDependencies();
        $this->encodeDependencies();
        $this->model_source = "awt_package";
        try { return parent::saveModel(); }
        finally { $this->dependencies = $dependencies; }
    }
```


</details>

<a id="method-save"></a>

### `save`

[Source line 261](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/package/model/Package.php#L261)

```php
public function save(): bool
```


@throws ModelCRUDException
@throws JsonException

State writes: `$this->dependencies`.

Return expressions (including local callbacks): `parent::save()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @throws ModelCRUDException
     * @throws JsonException
     */
    public function save(): bool
    {
        $dependencies = $this->getDependencies();
        $this->encodeDependencies();
        try { return parent::save(); }
        finally { $this->dependencies = $dependencies; }
    }
```


</details>

## Related types

- [model\Model](Internals-Model-Model)

- [model\exceptions\ModelCRUDException](Internals-Model-Exceptions-ModelCRUDException)

- [model\exceptions\ModelCreationException](Internals-Model-Exceptions-ModelCreationException)

- [object\ObjectCollection](Internals-Object-ObjectCollection)

- [package\dependency\Dependency](Internals-Package-Dependency-Dependency)
