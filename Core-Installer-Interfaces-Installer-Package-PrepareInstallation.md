# `installer\package\PrepareInstallation`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Combines manifest/structure verification before the installer moves or registers a package.

## How it works

The active CLI path uses installer/package classes and installer/interfaces/package contracts. Extraction and verification precede movement, database registration, data registration, and hooks. Installation spans filesystem and database operations; it is not one atomic cross-system transaction.

**Historical duplicate:** this file declares the same namespace/name as a canonical installer file. The framework autoloader maps that name to the canonical path, not this nested tree. This page records the historical file separately; do not include both definitions in one process.

## Declaration and source

Source: [awt_src/classes/installer/interfaces/installer/package/PrepareInstallation.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/installer/interfaces/installer/package/PrepareInstallation.php) (declaration near line 9).

```php
readonly class PrepareInstallation implements IPrepareInstallation
```

Related contracts and collaborators (including the parent reference where available):

- [`installer\interfaces\package\IPrepareInstallation`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IPrepareInstallation)
- [`installer\interfaces\package\IVerifyManifest`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IVerifyManifest)
- [`installer\interfaces\package\IVerifyStructure`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Installer-Interfaces-Package-IVerifyStructure)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$manifestVerifier`

```php
private IVerifyManifest $manifestVerifier;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `prepare()`, `verify()`. These operations describe how the state is initialized, read, or changed.

### `$structureVerifier`

```php
private IVerifyStructure $structureVerifier;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `prepare()`, `verify()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(
        private IVerifyManifest $manifestVerifier,
        private IVerifyStructure $structureVerifier,
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private IVerifyManifest $manifestVerifier` | See signature for accepted type and optional default. |
| `private IVerifyStructure $structureVerifier` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `prepare()`

Runs the prepare operation. Returns this instance for chaining on the successful path.

```php
public function prepare(): IPrepareInstallation
```

Return contract: `IPrepareInstallation`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->manifestVerifier
            ->addKey("name")
            ->addKey("version")
            ->addKey("type")
            ->addKey("minimum_awt_version");

        $this->structureVerifier
            ->addFile("main.php");

        return $this;
```

</details>

### `verify()`

Runs the verify operation.

```php
public function verify(): bool
```

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$res = $this->structureVerifier->verify();
        if (!$res) {
            return false;
        }
        return $this->manifestVerifier->verify();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace installer\package;

use installer\interfaces\package\IPrepareInstallation;
use installer\interfaces\package\IVerifyManifest;
use installer\interfaces\package\IVerifyStructure;

// Integration helper: caller supplies the initialized component and inputs.
function usePrepareInstallation(\installer\package\PrepareInstallation $component): void
{
    $component->prepare();
}
```

For a complete feature workflow, see [Installation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
