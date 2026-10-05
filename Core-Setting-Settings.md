# `setting\Settings`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Settings guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Loads database-backed settings and initializes the constants used by Config.

## How it works

Bootstrap loads Settings from the database and initializes SETT constants. Config normalizes package/setting names and returns SettingModel or null. PHP bootstrap configuration and database-backed settings are separate layers.

## Declaration and source

Source: [awt_src/classes/setting/Settings.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/setting/Settings.php) (declaration near line 8).

```php
class Settings
```

Related contracts and collaborators (including the parent reference where available):

- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)
- [`setting\model\SettingModel`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Setting-Model-SettingModel)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$database`

```php
private DatabaseManager $database;
```

Used by `__construct()`, `fetchSettings()`, `createSetting()`. These operations describe how the state is initialized, read, or changed.

### `$settings`

```php
private array $settings;
```

Used by `__construct()`, `fetchSettings()`, `initSettings()`, `getSettings()`, `getSetting()`. These operations describe how the state is initialized, read, or changed.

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
$this->database = new DatabaseManager();
        $this->settings = [];
```

</details>

### `fetchSettings()`

Runs the fetchSettings operation. Updates `$this->settings[$setting["id"]]`. Returns this instance for chaining on the successful path.

```php
public function fetchSettings(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$result = $this->database->
        table("awt_setting")->
        select(["awt_setting.id", "awt_package.name AS package_name", "awt_setting.package_id", "awt_setting.name", "awt_setting.value", "awt_setting.value_type", "awt_setting.category", "awt_setting.required_permission_level"])->
        join("awt_package", "awt_package.id = awt_setting.package_id")->
        where(["1" => 1])->
        get();

        foreach ($result as $setting) {
            $this->settings[$setting["id"]] = new SettingModel($setting["id"], $setting["package_name"], $setting);
        }

        return $this;
```

</details>

### `initSettings()`

Runs the initSettings operation. Returns this instance for chaining on the successful path.

```php
public function initSettings(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($this->settings as $setting) {
            $setting->createObjectConstant();
        }
        return $this;
```

</details>

### `getSettings()`

Returns `$this->settings`.

```php
public function getSettings(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->settings;
```

</details>

### `getSetting()`

Runs the getSetting operation.

```php
public function getSetting(string $name): ?SettingModel
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `?SettingModel`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($this->settings as $setting) {
            if ($setting->getName() === $name) {
                return $setting;
            }
        }

        return null;
```

</details>

### `createSetting()`

Runs the createSetting operation.

```php
public function createSetting(int $package_id, string $name, string $value, int $perm, string $value_type = "text", string $category = "Miscellaneous"): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $package_id` | See signature for accepted type and optional default. |
| `string $name` | See signature for accepted type and optional default. |
| `string $value` | See signature for accepted type and optional default. |
| `int $perm` | See signature for accepted type and optional default. |
| `string $value_type = "text"` | See signature for accepted type and optional default. |
| `string $category = "Miscellaneous"` | See signature for accepted type and optional default. |

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$res = $this->database->table("awt_setting")->select(["id"])->where(["package_id" => $package_id, "name" => $name])->get();

        if($res !== null && count($res) > 0)
            return 0;

        return $this->database->table("awt_setting")->insert([
            "package_id" => $package_id,
            "name" => $name,
            "value" => $value,
            "value_type" => $value_type,
            "category" => $category,
            "required_permission_level" => $perm
        ])->executeInsert();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace setting;

use database\DatabaseManager;
use setting\model\SettingModel;

// The caller supplies an initialized Settings implementation/instance.
function inspectSettings(\setting\Settings $component): mixed
{
    return $component->getSettings();
}
```

For a complete feature workflow, see [Settings guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
