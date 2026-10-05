# `setting\model\SettingModel`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Settings guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Models one awt_setting record and exposes its stored setting value and package ownership.

## How it works

Bootstrap loads Settings from the database and initializes SETT constants. Config normalizes package/setting names and returns SettingModel or null. PHP bootstrap configuration and database-backed settings are separate layers.

getValue() returns the stored value without converting value_type. createObjectConstant() replaces spaces, while Config also normalizes hyphens; choose matching setting names. The existing guard checks constName without the SETT_ prefix, so initialization is intended to run once per bootstrap.

## Declaration and source

Source: [awt_src/classes/setting/model/SettingModel.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/setting/model/SettingModel.php) (declaration near line 7).

```php
class SettingModel extends Model
```

Related contracts and collaborators (including the parent reference where available):

- [`model\Model`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Model)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$id`

```php
public int $id;
```

Used by `__construct()`, `setValue()`. These operations describe how the state is initialized, read, or changed.

### `$package_id`

```php
public int $package_id;
```

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

### `$package_name`

```php
public string $package_name;
```

Used by `__construct()`, `createObjectConstant()`. These operations describe how the state is initialized, read, or changed.

### `$name`

```php
public string $name;
```

Used by `__construct()`, `createObjectConstant()`, `getName()`. These operations describe how the state is initialized, read, or changed.

### `$value`

```php
public mixed $value;
```

Used by `__construct()`, `setValue()`, `getValue()`. These operations describe how the state is initialized, read, or changed.

### `$value_type`

```php
public string $value_type;
```

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

### `$category`

```php
public string $category;
```

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

### `$constName`

```php
public ?string $constName = null;
```

Declared default: `null`.

Used by `createObjectConstant()`. These operations describe how the state is initialized, read, or changed.

### `$required_permission_level`

```php
public int $required_permission_level = 1;
```

Declared default: `1`.

Used by `__construct()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(int $id, string $package_name, array $data)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |
| `string $package_name` | See signature for accepted type and optional default. |
| `array $data` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
parent::__construct();

        $this->model_source = "awt_setting";

        $this->model_id = $id;

        $this->id_column = "id";

        $this->id = $id;

        $this->name = $data["name"];

        $this->value = $data["value"];

        $this->category = $data["category"];

        $this->package_id = $data["package_id"];

        $this->value_type = $data["value_type"];

        $this->required_permission_level = $data["required_permission_level"];

        $this->package_name = $package_name;

        $this->paramBlackList("constName");
        $this->paramBlackList("type");
        $this->paramBlackList("package_name");
```

</details>

### `convertType()`

Runs the convertType operation. Updates `$this->type`.

```php
private function convertType(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->type = match ($this->type) {
            "text" => "string",
            "number" => "int",
            default => "string",
        };
```

</details>

### `setValue()`

Runs the setValue operation. Updates `$this->value`. Uses `table()`. Returns this instance for chaining on the successful path.

```php
public function setValue(mixed $value): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `mixed $value` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->value = $value;

        $this->table("awt_setting")->where(["id" => $this->id])->update(["value" => $value]);

        return $this;
```

</details>

### `createObjectConstant()`

Runs the createObjectConstant operation. Updates `$this->constName`. Uses `getObject()`. Returns this instance for chaining on the successful path.

```php
public function createObjectConstant(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->constName = strtoupper(str_replace(" ", "_", strtoupper($this->package_name)) . "_" . str_replace(" ", "_", strtoupper($this->name)));

        if (!defined($this->constName)) {
            define("SETT_" . $this->constName, $this->getObject());
        }

        return $this;
```

</details>

### `getValue()`

Returns `$this->value`.

```php
public function getValue(): mixed
```

Return contract: `mixed`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->value;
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

### `getObject()`

Returns `$this`.

```php
public function getObject(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace setting\model;

use model\Model;

// The caller supplies an initialized SettingModel implementation/instance.
function inspectSettingModel(\setting\model\SettingModel $component): mixed
{
    return $component->getValue();
}
```

For a complete feature workflow, see [Settings guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
