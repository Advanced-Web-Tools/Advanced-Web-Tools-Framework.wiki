# `package\dependency\Dependency`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules)

## Purpose

Carries a package requirement and evaluates the supported AND-combined version constraints.

## How it works

Repositories read database rows; services hydrate metadata and dependencies; facades expose those services. The package/manifest reader validates installation JSON. Runtime dependency scheduling reads installed database metadata.

## Declaration and source

Source: [awt_src/classes/package/dependency/Dependency.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/package/dependency/Dependency.php) (declaration near line 4).

```php
readonly class Dependency
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$name`

```php
public string $name;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$version`

```php
public string $version = '*';
```

Declared default: `'*'`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$url`

```php
public string $url = '';
```

Declared default: `''`.

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

There is no additional constructor body. Any constructor-promoted parameters initialize their corresponding properties.

```php
public function __construct(public string $name, public string $version = '*', public string $url = '')
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `public string $name` | See signature for accepted type and optional default. |
| `public string $version = '*'` | See signature for accepted type and optional default. |
| `public string $url = ''` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

### `fromArray()`

Runs the fromArray operation.

```php
public static function fromArray(array $data): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `static`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!isset($data['name']) || !is_string($data['name']) || trim($data['name']) === '') {
            throw new \InvalidArgumentException('Dependencies must specify a package name.');
        }
        $version = $data['version'] ?? '*';
        $url = $data['url'] ?? '';
        if (!is_string($version) || !is_string($url)) throw new \InvalidArgumentException('Dependency version and url must be strings.');
        self::matchesVersion('0.0.0', $version); // Validate even before the dependency is installed.
        return new static($data['name'], $version, $url);
```

</details>

### `matchesVersion()`

Exact versions, *, and whitespace-separated comparisons (logical AND).

```php
public static function matchesVersion(string $version, string $constraint): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $version` | See signature for accepted type and optional default. |
| `string $constraint` | See signature for accepted type and optional default. |

Return contract: `bool`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($constraint === '*') return true;
        $matches = true;
        foreach (preg_split('/\s+/', trim($constraint)) as $part) {
            if (!preg_match('/^(>=|<=|>|<|==|=|!=)?(\d+(?:\.\d+){0,2}(?:-[0-9A-Za-z.-]+)?)$/', $part, $match)) {
                throw new \InvalidArgumentException("Unsupported dependency version constraint: {$constraint}");
            }
            $matches = version_compare($version, $match[2], ($match[1] ?? '') ?: '==') && $matches;
        }
        return $matches;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace package\dependency;

$matches = \package\dependency\Dependency::matchesVersion('1.5.0', '>=1.0.0 <2.0.0');
```

For a complete feature workflow, see [Package metadata guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Modules).
