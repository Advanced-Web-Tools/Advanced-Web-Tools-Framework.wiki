# Settings internals

[Framework Internals](Framework-Internals) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Settings uses DatabaseManager to join awt_setting with package names, builds SettingModel objects and defines SETT_... constants containing those objects. Config computes a normalized constant name and returns the corresponding object or null. setValue writes the row directly and changes the object's current value.

Settings values are persisted as scalar strings in a VARCHAR column; value_type/category/required_permission_level are metadata, not automatic type conversion or enforced access checks. createSetting returns 0 if a package/name record exists. Repeated initSettings guards the wrong unprefixed name before defining SETT_..., so reinitialization can attempt duplicate constant definitions. Config normalizes hyphens while SettingModel only normalizes spaces. Use consistent names and initialize settings once during normal bootstrap.

## Component reference

- [Setting-Config](Internals-Setting-Config) — `awt_src/classes/setting/Config.php`
- [Setting-Settings](Internals-Setting-Settings) — `awt_src/classes/setting/Settings.php`
- [Setting-Model-SettingModel](Internals-Setting-Model-SettingModel) — `awt_src/classes/setting/model/SettingModel.php`
