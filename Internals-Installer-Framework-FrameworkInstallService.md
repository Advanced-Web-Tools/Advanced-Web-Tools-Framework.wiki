# installer\framework\FrameworkInstallService

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/framework/FrameworkInstallService.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use admin\model\AdminModel;
use database\creator\ColumnCreator;
use database\creator\TableWizard;
use exception\AWTException;
use package\model\InstalledPackage;
use PDO;
use setting\Config;
use setting\Settings;
```


## FrameworkInstallService

### Declaration and architectural role

```php
class FrameworkInstallService
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Framework installation operations shared by CLI and web entry points.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $name | `private string $name;` | Used by `install()`, `migrateSettings()`. |
| $hostpath | `private string $hostpath;` | Used by `install()`, `migrateSettings()`. |

### Method index

| Method | Signature |
| --- | --- |
| [assertAvailable](#method-assertavailable) | `public function assertAvailable(): void` |
| [validateConfiguration](#method-validateconfiguration) | `public function validateConfiguration(array $configuration): array` |
| [install](#method-install) | `public function install(array $configuration): void` |
| [createAdmin](#method-createadmin) | `public function createAdmin(array $data): void` |
| [writeDbConfig](#method-writedbconfig) | `private function writeDbConfig($host, $database, $username, $password, $type): void` |
| [testDbConfig](#method-testdbconfig) | `private function testDbConfig($host, $database, $username, $password, $type): bool` |
| [migrate](#method-migrate) | `private function migrate(): void` |
| [migratePackageTable](#method-migratepackagetable) | `private function migratePackageTable(): void` |
| [migrateStorageTable](#method-migratestoragetable) | `private function migrateStorageTable(): void` |
| [migrateTableInfo](#method-migratetableinfo) | `private function migrateTableInfo(): void` |
| [migrateTableStructure](#method-migratetablestructure) | `private function migrateTableStructure(): void` |
| [migrateSettings](#method-migratesettings) | `private function migrateSettings(): void` |
| [migrateAdmin](#method-migrateadmin) | `private function migrateAdmin(): void` |

<a id="method-assertavailable"></a>

### `assertAvailable`

[Source line 20](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L20)

```php
public function assertAvailable(): void
```


Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function assertAvailable(): void
    {
        if (DB_TYPE !== '') {
            throw new \RuntimeException('Database is already set. Installation can not be proceeded for security reasons.');
        }
    }
```


</details>

<a id="method-validateconfiguration"></a>

### `validateConfiguration`

[Source line 31](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L31)

```php
public function validateConfiguration(array $configuration): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$configuration` | `array $configuration` | Installation configuration containing all seven required string keys. |


@param array<string, string> $configuration
@return array<string, string> Validated configuration with defaults applied.

Return expressions (including local callbacks): `$configuration`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @param array<string, string> $configuration
     * @return array<string, string> Validated configuration with defaults applied.
     */
    public function validateConfiguration(array $configuration): array
    {
        $this->assertAvailable();

        foreach (['database_type', 'database_name', 'host', 'username', 'password', 'website_name', 'host_path'] as $key) {
            if (!isset($configuration[$key]) || !is_string($configuration[$key])) {
                throw new \InvalidArgumentException("Missing or invalid installation field: {$key}.");
            }
        }

        $configuration['database_type'] = strtolower(trim($configuration['database_type']));
        if (!in_array($configuration['database_type'], ['mysql', 'postgresql', 'sqlite'], true)) {
            throw new \InvalidArgumentException('Invalid database type. Valid options are mysql, postgresql, sqlite.');
        }
        if (trim($configuration['database_name']) === '' || trim($configuration['username']) === '' || trim($configuration['website_name']) === '') {
            throw new \InvalidArgumentException('Database name, database username, and website name must not be empty.');
        }

        $configuration['host'] = trim($configuration['host']) === '' ? 'localhost' : trim($configuration['host']);
        $configuration['host_path'] = trim($configuration['host_path']) === '' ? '/' : trim($configuration['host_path']);
        return $configuration;
    }
```


</details>

<a id="method-install"></a>

### `install`

[Source line 55](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L55)

```php
public function install(array $configuration): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$configuration` | `array $configuration` | Installation configuration containing all seven required string keys. |


@param array<string, string> $configuration

State writes: `$this->name`, `$this->hostpath`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** @param array<string, string> $configuration */
    public function install(array $configuration): void
    {
        $configuration = $this->validateConfiguration($configuration);
        $this->name = $configuration['website_name'];
        $this->hostpath = $configuration['host_path'];

        if (!$this->testDbConfig($configuration['host'], $configuration['database_name'], $configuration['username'], $configuration['password'], $configuration['database_type'])) {
            throw new \RuntimeException('Database configuration is invalid.');
        }
        $this->migrate();

        $this->writeDbConfig($configuration['host'], $configuration['database_name'], $configuration['username'], $configuration['password'], $configuration['database_type']);
    }
```


</details>

<a id="method-createadmin"></a>

### `createAdmin`

[Source line 70](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L70)

```php
public function createAdmin(array $data): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


@param array{email: string, password: string, username: string, firstname: string, lastname: string} $data

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** @param array{email: string, password: string, username: string, firstname: string, lastname: string} $data */
    public function createAdmin(array $data): void
    {
        $admin = new AdminModel(null, true);
        $admin->setEmail($data['email']);
        $admin->setUsername($data['username']);
        $admin->setFirstname($data['firstname']);
        $admin->setLastname($data['lastname']);
        $admin->setPassword($data['password']);
        $admin->setProfilePicture(null);
        $admin->setPermLevel(0);
        $admin->createToken();
        if ($admin->register() === false) {
            throw new \RuntimeException('Admin account creation failed.');
        }
    }
```


</details>

<a id="method-writedbconfig"></a>

### `writeDbConfig`

[Source line 86](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L86)

```php
private function writeDbConfig($host, $database, $username, $password, $type): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$host` | `$host` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$database` | `$database` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$username` | `$username` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$password` | `$password` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$type` | `$type` | Expected class/type or enum selection according to the signature. |


Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

External effects include `file_put_contents`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function writeDbConfig($host, $database, $username, $password, $type): void {
        $file = CONFIG . 'awt_db.php';

        // Wrap in double quotes, escaping \ " and $ so special characters can't break the generated file
        $q = fn($v) => '"' . addcslashes((string)$v, "\\\"$") . '"';

        $lines = [
            '<?php',
            'const DB_NAME = '     . $q($database) . ';',
            'const DB_HOSTNAME = '     . $q($host === '' ? 'localhost' : $host) . ';',
            'const DB_USERNAME = ' . $q($username) . ';',
            'const DB_PASSWORD = ' . $q($password) . ';',
            'const DB_TYPE = '     . $q($type) . ';',
        ];

        if (file_put_contents($file, implode(PHP_EOL, $lines) . PHP_EOL) === false) {
            throw new \RuntimeException('Failed to write database configuration.');
        }
    }
```


</details>

<a id="method-testdbconfig"></a>

### `testDbConfig`

[Source line 106](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L106)

```php
private function testDbConfig($host, $database, $username, $password, $type): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$host` | `$host` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$database` | `$database` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$username` | `$username` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$password` | `$password` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$type` | `$type` | Expected class/type or enum selection according to the signature. |


Return expressions (including local callbacks): `false`; `true`.

Failure handling catches `\PDOException`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function testDbConfig($host, $database, $username, $password, $type): bool
    {
        global $shared;
        $host = trim($host) === '' ? 'localhost' : trim($host);
        $dsn = match (strtolower(trim($type))) {
            'mysql' => "mysql:host={$host};dbname={$database}",
            'postgresql', 'pgsql' => "pgsql:host={$host};dbname={$database};connect_timeout=5",
            'sqlite' => "sqlite:{$database}",
            default => null,
        };

        if ($dsn === null) {
            return false;
        }

        try {
            // PDO connects during construction and throws if the connection fails.
            $pdo = new PDO($dsn, $username, $password, [
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_PERSISTENT => true,
            ]);
            $shared['DBEngine']['PDO'] = $pdo;
            return true;
        } catch (\PDOException) {
            return false;
        }
    }
```


</details>

<a id="method-migrate"></a>

### `migrate`

[Source line 135](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L135)

```php
private function migrate(): void
```


Delegates to `migratePackageTable()`, `migrateTableInfo()`, `migrateTableStructure()`, `migrateStorageTable()`, `migrateSettings()`, `migrateAdmin()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function migrate(): void {
        $this->migratePackageTable();
        $this->migrateTableInfo();
        $this->migrateTableStructure();
        $this->migrateStorageTable();
        $this->migrateSettings();
        $this->migrateAdmin();
    }
```


</details>

<a id="method-migratepackagetable"></a>

### `migratePackageTable`

[Source line 144](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L144)

```php
private function migratePackageTable(): void
```


Explicit exceptions: `AWTException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function migratePackageTable(): void {
        $id = ColumnCreator::INT("id", 255)->autoIncrement()->primary()->unique();
        $name = ColumnCreator::VARCHAR("name", 255)->index();
        $description = ColumnCreator::TEXT("description")->nullable();
        $icon = ColumnCreator::TEXT("icon")->nullable();
        $preview_image = ColumnCreator::TEXT("preview_image")->nullable();
        $license = ColumnCreator::VARCHAR("license", 255)->nullable();
        $license_url = ColumnCreator::VARCHAR("license_url", 255)->nullable();
        $author = ColumnCreator::VARCHAR("author", 128);
        $version = ColumnCreator::VARCHAR("version", 128);
        $minimum_awt_version = ColumnCreator::VARCHAR("minimum_awt_version", 128);
        $maximum_awt_version = ColumnCreator::VARCHAR("maximum_awt_version", 128)->nullable();
        $dependencies = ColumnCreator::TEXT("dependencies")->nullable();
        $type = ColumnCreator::TINYINT("type", 1)->default(1);
        $system_package = ColumnCreator::TINYINT("system_package", 1)->default(0);
        $status = ColumnCreator::TINYINT("status", 1)->default(0);
        $installation_date = ColumnCreator::DATETIME("installation_date")->default("CURRENT_TIMESTAMP");


        $wizard = new TableWizard();
        $wizard->headless();
        $wizard->addColumn($id);
        $wizard->addColumn($name);
        $wizard->addColumn($description);
        $wizard->addColumn($icon);
        $wizard->addColumn($preview_image);
        $wizard->addColumn($license);
        $wizard->addColumn($license_url);
        $wizard->addColumn($author);
        $wizard->addColumn($version);
        $wizard->addColumn($minimum_awt_version);
        $wizard->addColumn($maximum_awt_version);
        $wizard->addColumn($dependencies);
        $wizard->addColumn($type);
        $wizard->addColumn($system_package);
        $wizard->addColumn($status);
        $wizard->addColumn($installation_date);
        $res = $wizard->createTable("awt_package");
        if(!$res)
            throw new AWTException(new \Exception("Failed to create table awt_package"));

        $package = new InstalledPackage();
        $package->setId(1);
        $package->setName("AWT");
        $package->setVersion(AWT_VERSION);
        $package->setAuthor("ElStefanos");
        $package->setMinimumAwtVersion(AWT_VERSION);
        $package->setMaximumAwtVersion(AWT_VERSION);
        $package->setDescription("Advanced Web Tools Framework - This package is used to map storage and settings. This is not the ordinary package and should not be removed.");
        $package->setLicense("GNU General Public License v3.0");
        $package->setIcon("https://github-production-user-asset-6210df.s3.amazonaws.com/46761434/562472824-0aff0cb0-4993-446b-b66e-f6d18350cd45.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20261006%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261006T130115Z&X-Amz-Expires=300&X-Amz-Signature=0ac601e919a6bd74e81bb8e05fccd12f916d8952a3a542b594bd30da7b35b608&X-Amz-SignedHeaders=host&response-content-type=image%2Fpng");
        $package->setLicenseUrl("https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/main/LICENSE");
        $package->setType("0");
        $package->setSystem(true);
        $package->saveModel();
    }
```


</details>

<a id="method-migratestoragetable"></a>

### `migrateStorageTable`

[Source line 201](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L201)

```php
private function migrateStorageTable(): void
```


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function migrateStorageTable(): void {
        $id = ColumnCreator::INT("id")->autoIncrement()->primary()->unique();
        $name = ColumnCreator::VARCHAR("name", 255)->index();
        $path = ColumnCreator::TEXT("path");
        $url = ColumnCreator::TEXT("url")->nullable();
        $size = ColumnCreator::INT("size")->default(0);
        $lastModified = ColumnCreator::INT("lastModified")->default(0);
        $middleware = ColumnCreator::VARCHAR("middleware", 255)->nullable();
        $ownerId = ColumnCreator::INT("ownerId")->nullable()->foreignKey("awt_package", "id", "CASCADE", "CASCADE")->index();
        $ownerType = ColumnCreator::VARCHAR("ownerType", 255)->nullable();

        $wizard = new TableWizard(1);
        $wizard->addColumn($id);
        $wizard->addColumn($name);
        $wizard->addColumn($path);
        $wizard->addColumn($url);
        $wizard->addColumn($size);
        $wizard->addColumn($lastModified);
        $wizard->addColumn($middleware);
        $wizard->addColumn($ownerId);
        $wizard->addColumn($ownerType);
        $wizard->createTable("awt_storage");
    }
```


</details>

<a id="method-migratetableinfo"></a>

### `migrateTableInfo`

[Source line 225](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L225)

```php
private function migrateTableInfo(): void
```


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function migrateTableInfo(): void {
        $id = ColumnCreator::INT("id", 255)->autoIncrement()->primary()->unique();
        $name = ColumnCreator::VARCHAR("name", 255)->index();
        $creation_date = ColumnCreator::DATETIME("creation_date")->default("CURRENT_TIMESTAMP");
        $creator = ColumnCreator::INT("creator", 255)->nullable()->foreignKey("awt_package", "id", "CASCADE", "CASCADE")->index();
        TableWizard::create(0)->headless()->addColumn($id)->addColumn($name)->addColumn($creation_date)->addColumn($creator)->createTable("awt_table");
    }
```


</details>

<a id="method-migratetablestructure"></a>

### `migrateTableStructure`

[Source line 233](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L233)

```php
private function migrateTableStructure(): void
```


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function migrateTableStructure(): void {
        $id = ColumnCreator::INT("id", 255)->autoIncrement()->primary()->unique();
        $table_id = ColumnCreator::INT("table_id", 255)->foreignKey("awt_table", "id", "CASCADE", "CASCADE")->index();
        $column_name = ColumnCreator::VARCHAR("column_name", 255);
        $column_type = ColumnCreator::VARCHAR("column_type", 255);
        TableWizard::create(0)->headless()->addColumn($id)->addColumn($table_id)->addColumn($column_name)->addColumn($column_type)->createTable("awt_table_structure");
    }
```


</details>

<a id="method-migratesettings"></a>

### `migrateSettings`

[Source line 241](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L241)

```php
private function migrateSettings(): void
```


External effects include `define`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function migrateSettings(): void {
        $id = ColumnCreator::INT("id", 255)->autoIncrement()->primary()->unique();
        $package_id = ColumnCreator::INT("package_id", 255)->nullable()->foreignKey("awt_package", "id", "CASCADE", "CASCADE")->index();
        $name = ColumnCreator::VARCHAR("name", 255)->index();
        $value_type = ColumnCreator::VARCHAR("value_type", 16)->default("text");
        $value = ColumnCreator::VARCHAR("value", 255);
        $required_permission_level = ColumnCreator::INT("required_permission_level", 255)->default(0);
        $category = ColumnCreator::VARCHAR("category", 255)->default("Miscellaneous");
        TableWizard::create(1)->addColumn($id)->addColumn($package_id)->addColumn($name)->addColumn($value_type)->addColumn($value)->addColumn($required_permission_level)->addColumn($category)->createTable("awt_setting");

        $s = new Settings();
        $s->createSetting(1, "Website Name", $this->name, 0, "text", "General");
        $s->createSetting(1, "Hostname Path", $this->hostpath, 0, "text", "General");
        $s->createSetting(1, "Session HTTPS Only", 'true', 0, "boolean", "Security");
        $s->createSetting(1, "Session HTTP Only", 'true', 0, "boolean", "Security");
        $s->createSetting(1, "Session ID Regeneration Time", 900, 0, "number", "Security");
        $s->createSetting(1, "Session SameSite", 'true', 0, "boolean", "Security");
        $s->createSetting(1, "Contact Name", '', 0, "text", "Contact");
        $s->createSetting(1, "Contact Email", '', 0, "text", "Contact");
        $s->createSetting(1, "Phone Number", '', 0, "text", "Contact");
        $s->createSetting(1, "Address", '', 0, "text", "Contact");
        $s->fetchSettings()->initSettings();

        if (defined("SETT_AWT_WEBSITE_NAME")) {
            $val = Config::getConfig("AWT", "website name")->getValue();
            define("WEB_NAME", $val);
        } else {
            define("WEB_NAME", "AWT");
        }

    }
```


</details>

<a id="method-migrateadmin"></a>

### `migrateAdmin`

[Source line 273](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/framework/FrameworkInstallService.php#L273)

```php
private function migrateAdmin(): void
```


Computes or delegates the operation shown below; no explicit receiver property assignment or throw occurs in this method.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function migrateAdmin(): void {
        $id = ColumnCreator::INT("id", 255)->autoIncrement()->primary()->unique();
        $username = ColumnCreator::VARCHAR("username", 255)->unique()->index();
        $password = ColumnCreator::VARCHAR("password", 255);
        $email = ColumnCreator::VARCHAR("email", 255)->unique()->index();
        $profile_picture = ColumnCreator::VARCHAR("profile_picture", 255)->nullable();
        $firstname = ColumnCreator::VARCHAR("firstname", 255);
        $lastname = ColumnCreator::VARCHAR("lastname", 255);
        $permission_level = ColumnCreator::INT("permission_level", 255)->default(0);
        $last_logged_ip = ColumnCreator::VARCHAR("last_logged_ip", 255)->nullable();
        $token = ColumnCreator::VARCHAR("token", 255);
        TableWizard::create(1)->addColumn($id)->addColumn($username)->addColumn($password)->addColumn($email)->addColumn($firstname)->addColumn($lastname)->addColumn($permission_level)->addColumn($token)->addColumn($profile_picture)->addColumn($last_logged_ip)->createTable("awt_admin");
    }
```


</details>

## Related types

- [admin\model\AdminModel](Internals-Admin-Model-AdminModel)

- [database\creator\ColumnCreator](Internals-Database-Creator-ColumnCreator)

- [database\creator\TableWizard](Internals-Database-Creator-TableWizard)

- [exception\AWTException](Internals-Exception-AWTException)

- [package\model\InstalledPackage](Internals-Package-Model-InstalledPackage)

- [setting\Config](Internals-Setting-Config)

- [setting\Settings](Internals-Setting-Settings)
