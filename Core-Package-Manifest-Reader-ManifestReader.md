# `package\manifest\reader\ManifestReader`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Reads package manifest data. Native package/manifest readers validate the flat installation format.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/manifest/reader/ManifestReader.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/manifest/reader/ManifestReader.php) (declaration near line 6).

```php
readonly class ManifestReader implements IManifestReader
```

Related contracts and collaborators (including the parent reference where available):

- [`package\dependency\Dependency`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Dependency-Dependency)
- [`package\manifest\exceptions\ManifestReaderException`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Exceptions-ManifestReaderException)
- [`package\manifest\reader\interfaces\IManifestReader`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Package-Manifest-Reader-Interfaces-IManifestReader)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$package`

```php
public string $package;
```

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

### `$manifestPath`

```php
private string $manifestPath;
```

Used by `__construct()`, `getManifest()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(string $package)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $package` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

Direct exception construction: `ManifestReaderException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->package = $package;
        $this->manifestPath = PACKAGES . str_replace(' ', '', $package) . '/manifest.json';
        if (!is_file($this->manifestPath)) throw new ManifestReaderException($package, $this->manifestPath);
```

</details>

### `getManifest()`

Returns `self::validate(json_decode(file_get_contents($this->manifestPath), true, 512, JSON_THROW_ON_ERROR))`.

```php
public function getManifest(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::validate(json_decode(file_get_contents($this->manifestPath), true, 512, JSON_THROW_ON_ERROR));
```

</details>

### `validate()`

Runs the validate operation.

```php
public static function validate(mixed $manifest): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `mixed $manifest` | See signature for accepted type and optional default. |

Return contract: `array`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!is_array($manifest)) throw new \InvalidArgumentException('Manifest must be a JSON object.');
        foreach (['name', 'version', 'minimum_awt_version'] as $key) {
            if (!isset($manifest[$key]) || !is_string($manifest[$key]) || $manifest[$key] === '') {
                throw new \InvalidArgumentException("Manifest requires string {$key}.");
            }
        }
        foreach (['version', 'minimum_awt_version', 'maximum_awt_version'] as $key) {
            if (isset($manifest[$key]) && (!is_string($manifest[$key]) || !preg_match('/^\d+(?:\.\d+){0,2}(?:-[0-9A-Za-z.-]+)?$/', $manifest[$key]))) {
                throw new \InvalidArgumentException("Invalid manifest version: {$key}");
            }
        }
        if (!preg_match('/^[A-Za-z0-9][A-Za-z0-9 _-]*$/', $manifest['name'])) {
            throw new \InvalidArgumentException('Invalid package name.');
        }
        if (!isset($manifest['type']) || !is_int($manifest['type']) || !in_array($manifest['type'], [0, 1, 2], true)) {
            throw new \InvalidArgumentException('Manifest type must be 0, 1, or 2.');
        }
        if (!isset($manifest['dependencies']) || !is_array($manifest['dependencies']) || !array_is_list($manifest['dependencies'])) {
            throw new \InvalidArgumentException('Manifest dependencies must be a list.');
        }
        $seen = [];
        foreach ($manifest['dependencies'] as $data) {
            if (!is_array($data)) throw new \InvalidArgumentException('Dependencies must be objects.');
            $dependency = Dependency::fromArray($data);
            if ($dependency->name === $manifest['name'] || isset($seen[$dependency->name])) {
                throw new \InvalidArgumentException('Self or duplicate dependency: ' . $dependency->name);
            }
            $seen[$dependency->name] = true;
        }
        foreach (['maximum_awt_version', 'author', 'description', 'icon', 'preview_image', 'license', 'license_url'] as $key) {
            if (isset($manifest[$key]) && !is_string($manifest[$key])) throw new \InvalidArgumentException("Manifest {$key} must be a string or null.");
        }
        if (isset($manifest['system_package']) && !is_bool($manifest['system_package']) && !in_array($manifest['system_package'], [0, 1], true)) {
            throw new \InvalidArgumentException('Manifest system_package must be boolean or 0/1.');
        }
        return $manifest;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\manifest\reader;

use package\dependency\Dependency;
use package\manifest\exceptions\ManifestReaderException;
use package\manifest\reader\interfaces\IManifestReader;

// The caller supplies an initialized ManifestReader implementation/instance.
function inspectManifestReader(\package\manifest\reader\ManifestReader $component): mixed
{
    return $component->getManifest();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
