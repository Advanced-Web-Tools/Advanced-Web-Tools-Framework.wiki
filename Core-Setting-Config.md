# `setting\Config`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Settings guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Looks up SettingModel instances from normalized SETT_<PACKAGE>_<SETTING> constants initialized by Settings.

## How it works

Bootstrap loads Settings from the database and initializes SETT constants. Config normalizes package/setting names and returns SettingModel or null. PHP bootstrap configuration and database-backed settings are separate layers.

## Declaration and source

Source: [awt_src/classes/setting/Config.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/setting/Config.php) (declaration near line 7).

```php
final class Config
```

Related contracts and collaborators (including the parent reference where available):

- [`setting\model\SettingModel`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Setting-Model-SettingModel)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$settingModel`

```php
static private SettingModel $settingModel;
```

Used by `getConfig()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getConfig()`

Runs the getConfig operation.

```php
public static function getConfig($package_name, $setting_name): ?SettingModel
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$package_name` | See signature for accepted type and optional default. |
| `$setting_name` | See signature for accepted type and optional default. |

Return contract: `?SettingModel`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$name = "SETT_" .
            strtoupper(
                str_replace('-', '_', str_replace(' ', '_', $package_name))
                . "_" .
                str_replace('-', '_', str_replace(' ', '_', $setting_name))
            );

        if (defined($name)) {
            static::$settingModel = constant($name);
        } else {
            return null;
        }
        return static::$settingModel;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace setting;

use setting\model\SettingModel;

$setting = \setting\Config::getConfig('AWT', 'website name');
$name = $setting?->getValue() ?? 'AWT';
```

For a complete feature workflow, see [Settings guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
