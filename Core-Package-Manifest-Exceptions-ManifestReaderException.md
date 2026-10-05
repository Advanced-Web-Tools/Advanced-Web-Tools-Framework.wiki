# `package\manifest\exceptions\ManifestReaderException`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Reports failures in package metadata. Constructor and context details are recorded below; inherited Throwable methods retain PHP behavior.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/manifest/exceptions/ManifestReaderException.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/manifest/exceptions/ManifestReaderException.php) (declaration near line 7).

```php
class ManifestReaderException extends ExceptionBase
```

Related contracts and collaborators (including the parent reference where available):

- [`exception\ExceptionBase`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Exception-ExceptionBase)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `";`

```php
";
```

### `$name`

```php
public readonly string $name;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `buildMessage()`. These operations describe how the state is initialized, read, or changed.

### `$path`

```php
public readonly string $path;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `buildMessage()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(
        public readonly string $name,
        public readonly string $path
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `public readonly string $name` | See signature for accepted type and optional default. |
| `public readonly string $path` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
parent::__construct();
```

</details>

### `buildMessage()`

Runs the buildMessage operation.

```php
public function buildMessage(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "Manifest Reader Exception: There was an error reading the manifest file. {$this->name} at {$this->path}
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\manifest\exceptions;

use exception\ExceptionBase;

// Integration helper: caller supplies the initialized component and inputs.
function useManifestReaderException(\package\manifest\exceptions\ManifestReaderException $component): void
{
    $component->buildMessage();
}
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
