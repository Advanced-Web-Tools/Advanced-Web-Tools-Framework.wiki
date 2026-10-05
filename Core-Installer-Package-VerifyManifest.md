# `installer\package\VerifyManifest`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Checks required manifest fields and framework version compatibility.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

## Declaration and source

Source: [awt_src/classes/installer/package/VerifyManifest.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/package/VerifyManifest.php) (declaration near line 8).

```php
class VerifyManifest implements IVerifyManifest
```

Related contracts and collaborators (including the parent reference where available):

- [`installer\interfaces\package\IVerifyManifest`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IVerifyManifest)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$manifest`

```php
private array $manifest;
```

Used by `__construct()`, `verify()`. These operations describe how the state is initialized, read, or changed.

### `$verificationList`

```php
private array $verificationList = [];
```

Declared default: `[]`.

Used by `addKey()`, `addKeyWithType()`, `verify()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(array $manifest)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $manifest` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->manifest = $manifest;
```

</details>

### `addKey()`

Runs the addKey operation. Updates `$this->verificationList[$key]`. Returns this instance for chaining on the successful path.

```php
public function addKey(string $key): IVerifyManifest
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $key` | See signature for accepted type and optional default. |

Return contract: `IVerifyManifest`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->verificationList[$key] = "*";
        return $this;
```

</details>

### `addKeyWithType()`

Runs the addKeyWithType operation. Updates `$this->verificationList[$key]`. Returns this instance for chaining on the successful path.

```php
public function addKeyWithType(string $key, string $type): IVerifyManifest
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $key` | See signature for accepted type and optional default. |
| `string $type` | See signature for accepted type and optional default. |

Return contract: `IVerifyManifest`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->verificationList[$key] = $type;
        return $this;
```

</details>

### `verify()`

Runs the verify operation.

```php
public function verify(): bool
```

Return contract: `bool`.

Direct exception construction: `RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($this->verificationList as $key => $type) {
            if (!array_key_exists($key, $this->manifest)) {
                throw new RuntimeException("Manifest key not found: {$key}");
            }
            if ($type === '*') {
                continue;
            }
            $normalized = match ($type) {
                'bool'  => 'boolean',
                'int'   => 'integer',
                'float' => 'double',
                default => $type,
            };
            if (gettype($this->manifest[$key]) !== $normalized) {
                throw new RuntimeException("Manifest key type mismatch: {$key} expected {$type}, got " . gettype($this->manifest[$key]));
            }
        }
        return true;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\package;

use installer\interfaces\package\IVerifyManifest;
use RuntimeException;

// Integration helper: caller supplies the initialized component and inputs.
function useVerifyManifest(\installer\package\VerifyManifest $component, string $key): void
{
    $component->addKey($key);
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
