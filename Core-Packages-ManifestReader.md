# `packages\ManifestReader`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Reads package manifest data. Native package/manifest readers validate the flat installation format.

## How it works

These classes preserve existing package APIs. The web/CLI bootstrap executes packages through runtime\ classes. Legacy flags and two-argument getPassable calls are adapted. Do not interchange the native and legacy method signatures.

## Declaration and source

Source: [awt_src/classes/packages/ManifestReader.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/packages/ManifestReader.php) (declaration near line 6).

```php
class ManifestReader extends Package
```

Related contracts and collaborators (including the parent reference where available):

- [`packages\Package`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Package)
- [`packages\enums\EPackageType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Enums-EPackageType)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$manifest`

```php
public array $manifest;
```

Used by `readManifest()`, `getManifest()`, `createPackage()`. These operations describe how the state is initialized, read, or changed.

### `$path`

```php
private string $path;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `readManifest()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(private string $path)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private string $path` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
parent::__construct();
```

</details>

### `readManifest()`

Runs the readManifest operation. Updates `$this->manifest`. Returns this instance for chaining on the successful path.

```php
public function readManifest(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->manifest = \package\manifest\reader\ManifestReader::validate(
            json_decode(file_get_contents($this->path . '/manifest.json'), true, 512, JSON_THROW_ON_ERROR)
        );
        return $this;
```

</details>

### `getManifest()`

Returns `$this->manifest`.

```php
public function getManifest(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->manifest;
```

</details>

### `createPackage()`

Runs the createPackage operation.

```php
public function createPackage(): ?Package
```

Return contract: `?Package`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$values = $this->manifest;
        $package = new Package();
        $package->name = $values['name'];
        $package->setStoreId($values['store_id'] ?? null);
        $package->description = $values['description'] ?? null;
        $package->setIcon($values['icon'] ?? null);
        $package->setMinimumAwtVersion($values['minimum_awt_version']);
        $package->setMaximumAwtVersion($values['maximum_awt_version'] ?? null);
        $package->setVersion($values['version']);
        $package->systemPackage = (bool) ($values['system_package'] ?? false);
        $package->author = $values['author'] ?? null;
        $package->license = $values['license'] ?? null;
        $package->licenseUrl = $values['license_url'] ?? null;
        $package->dependencies = $values['dependencies'];
        $package->setPackageType(match ($values['type']) {
            0 => EPackageType::System, 1 => EPackageType::Plugin, 2 => EPackageType::Theme,
        });
        $package->setPreviewImage($values['preview_image'] ?? null);
        return $package;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace packages;

use packages\enums\EPackageType;

// The caller supplies an initialized ManifestReader implementation/instance.
function inspectManifestReader(\packages\ManifestReader $component): mixed
{
    return $component->getManifest();
}
```

For a complete feature workflow, see [Legacy packages guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
