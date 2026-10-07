# setting\Settings

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Settings) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [awt_src/classes/setting/Settings.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/setting/Settings.php) · Snapshot `8411f4287706`.

Database-backed settings are initialized as named SettingModel constants and retrieved through Config.

## Imports and dependencies

```php
use database\DatabaseManager;
use setting\model\SettingModel;
```


## Settings

### Declaration and architectural role

```php
class Settings
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $database | `private DatabaseManager $database;` | Used by `__construct()`, `fetchSettings()`, `createSetting()`. |
| $settings | `private array $settings;` | Used by `__construct()`, `fetchSettings()`, `initSettings()`, `getSettings()`, `getSetting()`. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct()` |
| [fetchSettings](#method-fetchsettings) | `public function fetchSettings(): self` |
| [initSettings](#method-initsettings) | `public function initSettings(): self` |
| [getSettings](#method-getsettings) | `public function getSettings(): array` |
| [getSetting](#method-getsetting) | `public function getSetting(string $name): ?SettingModel` |
| [createSetting](#method-createsetting) | `public function createSetting(int $package_id, string $name, string $value, int $perm, string $value_type = "text", string $category = "Miscellaneous"): int` |

<a id="method-__construct"></a>

### `__construct`

[Source line 12](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/setting/Settings.php#L12)

```php
public function __construct()
```


State writes: `$this->database`, `$this->settings`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct()
    {
        $this->database = new DatabaseManager();
        $this->settings = [];
    }
```


</details>

<a id="method-fetchsettings"></a>

### `fetchSettings`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/setting/Settings.php#L18)

```php
public function fetchSettings(): self
```


State writes: `$this->settings[$setting["id"]]`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function fetchSettings(): self
    {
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
    }
```


</details>

<a id="method-initsettings"></a>

### `initSettings`

[Source line 34](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/setting/Settings.php#L34)

```php
public function initSettings(): self
```


Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function initSettings(): self
    {
        foreach ($this->settings as $setting) {
            $setting->createObjectConstant();
        }
        return $this;
    }
```


</details>

<a id="method-getsettings"></a>

### `getSettings`

[Source line 42](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/setting/Settings.php#L42)

```php
public function getSettings(): array
```


Return expressions (including local callbacks): `$this->settings`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getSettings(): array
    {
        return $this->settings;
    }
```


</details>

<a id="method-getsetting"></a>

### `getSetting`

[Source line 47](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/setting/Settings.php#L47)

```php
public function getSetting(string $name): ?SettingModel
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |


Return expressions (including local callbacks): `$setting`; `null`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getSetting(string $name): ?SettingModel
    {
        foreach ($this->settings as $setting) {
            if ($setting->getName() === $name) {
                return $setting;
            }
        }

        return null;
    }
```


</details>

<a id="method-createsetting"></a>

### `createSetting`

[Source line 58](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/setting/Settings.php#L58)

```php
public function createSetting(int $package_id, string $name, string $value, int $perm, string $value_type = "text", string $category = "Miscellaneous"): int
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$package_id` | `int $package_id` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$value` | `string $value` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$perm` | `int $perm` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$value_type` | `string $value_type = "text"` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$category` | `string $category = "Miscellaneous"` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `0`; `$this->database->table("awt_setting")->insert([ "package_id" => $package_id, "name" => $name, "value" => $value, "value_type" => $value_type, "category" => $category, "required_permission_level" => $perm ])->executeInsert()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function createSetting(int $package_id, string $name, string $value, int $perm, string $value_type = "text", string $category = "Miscellaneous"): int
    {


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
    }
```


</details>

## Related types

- [database\DatabaseManager](Internals-Database-DatabaseManager)

- [setting\model\SettingModel](Internals-Setting-Model-SettingModel)
