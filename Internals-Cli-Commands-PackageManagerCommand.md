# cli\commands\PackageManagerCommand

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-CLI) · [Developer guide](Developer-Guide-Configuration-and-CLI)

Source: [awt_src/classes/cli/commands/PackageManagerCommand.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php) · Snapshot `8411f4287706`.

The CLI registers command objects and executes one command, then returns to a readline loop. Help and clear have special handling in the loop.

## Imports and dependencies

```php
use cli\interfaces\CLICommand;
use installer\package\Extractor;
use installer\package\PackageInstaller;
use installer\package\PackageMover;
use installer\package\PackageStorageTreeGenerator;
use package\facade\PackageFacade;
use Throwable;
use uninstaller\PackageUninstaller;
use vfs\storage\services\LocalFileSystemService;
use vfs\storage\StorageRepository;
use vfs\transient\TransientStorageEntry;
use ZipArchive;
```


## PackageManagerCommand

### Declaration and architectural role

```php
class PackageManagerCommand implements CLICommand
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $lastResult | `private string $lastResult = '';` | Used by `execute()`, `install()`, `remove()`, `enable()`, `disable()`, `listPackages()`, `result()`. |

### Method index

| Method | Signature |
| --- | --- |
| [getCommand](#method-getcommand) | `public function getCommand(): string` |
| [getHelp](#method-gethelp) | `public function getHelp(): string` |
| [getArguments](#method-getarguments) | `public function getArguments(): array` |
| [execute](#method-execute) | `public function execute(string $command, array $args = []): void` |
| [install](#method-install) | `private function install(string $path, bool $updating = false): void` |
| [remove](#method-remove) | `private function remove(string $packageId): void` |
| [enable](#method-enable) | `private function enable(string $packageId): void` |
| [disable](#method-disable) | `private function disable(string $packageId): void` |
| [listPackages](#method-listpackages) | `private function listPackages(): void` |
| [result](#method-result) | `public function result(): string` |

<a id="method-getcommand"></a>

### `getCommand`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php#L22)

```php
public function getCommand(): string
```


Return expressions (including local callbacks): `'pm'`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getCommand(): string
    {
        return 'pm';
    }
```


</details>

<a id="method-gethelp"></a>

### `getHelp`

[Source line 27](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php#L27)

```php
public function getHelp(): string
```


Return expressions (including local callbacks): `"Initiates package manager\nUse it to manage packages."`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getHelp(): string
    {
        return "Initiates package manager\nUse it to manage packages.";
    }
```


</details>

<a id="method-getarguments"></a>

### `getArguments`

[Source line 32](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php#L32)

```php
public function getArguments(): array
```


Return expressions (including local callbacks): `[ "install" => "Installs a package", "update" => "Updates an installed package", "remove" => "Removes a package", "enable" => "Enables a package", "disable" => "Disables a package", "<path> or <id>" => "For installation, provide a path or URL to a package. For removal, enabling, or disabling, provide package ID.", "list" => "Lists all installed packages." ]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getArguments(): array
    {
        return [
            "install" => "Installs a package",
            "update" => "Updates an installed package",
            "remove" => "Removes a package",
            "enable" => "Enables a package",
            "disable" => "Disables a package",
            "<path> or <id>" => "For installation, provide a path or URL to a package. For removal, enabling, or disabling, provide package ID.",
            "list" => "Lists all installed packages."
        ];
    }
```


</details>

<a id="method-execute"></a>

### `execute`

[Source line 45](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php#L45)

```php
public function execute(string $command, array $args = []): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$command` | `string $command` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$args` | `array $args = []` | Ordered arguments passed to the command or method. |


State writes: `$this->lastResult`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function execute(string $command, array $args = []): void
    {
        $this->lastResult = '';
        $action = $args[0] ?? '';
        $pathOrId = $args[1] ?? '';

        if (empty($action)) {
            $this->lastResult = "No action given.\nSpecify one of the following actions: install, update, remove, enable, disable, list.\n";
            return;
        }

        switch (strtolower($action)) {
            case 'install':
            case 'update':
                if (empty($pathOrId)) {
                    $this->lastResult = "No path given.\nSpecify the path or URL to a zip package.\n";
                    return;
                }
                $this->install($pathOrId, strtolower($action) === 'update');
                break;

            case 'remove':
                if (empty($pathOrId)) {
                    $this->lastResult = "No package ID given for removal.\n";
                    return;
                }
                $this->remove($pathOrId);
                break;

            case 'list':
                $this->listPackages();
                break;
            case 'enable':
                if (empty($pathOrId)) {
                    $this->lastResult = "No package ID given for enabling.\n";
                    return;
                }
                $this->enable($pathOrId);
                break;
            case 'disable':
                if (empty($pathOrId)) {
                    $this->lastResult = "No package ID given for disabling.\n";
                    return;
                }
                $this->disable($pathOrId);
                break;
            default:
                $this->lastResult = "Unknown action: {$action}\nUse install, update, remove, enable, disable, or list.\n";
                break;
        }
    }
```


</details>

<a id="method-install"></a>

### `install`

[Source line 97](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php#L97)

```php
private function install(string $path, bool $updating = false): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |
| `$updating` | `bool $updating = false` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->lastResult`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

Failure handling catches `Throwable`.

External effects include `curl_exec`, `unlink`, `copy`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function install(string $path, bool $updating = false): void
    {
        if(str_contains($path, '"'))
            $path = str_replace('"', '', $path);

        if (!str_starts_with($path, 'http') && !file_exists($path)) {
            $this->lastResult = "File not found: {$path}";
            return;
        }

        $tmpFile = tempnam(TEMP, "awt_zip_");
        if ($tmpFile === false) {
            $this->lastResult = "Failed to create temporary file.";
            return;
        }

        try {
            if (str_starts_with($path, 'http')) {
                $fp = fopen($tmpFile, 'w');
                if (!$fp) {
                    $this->lastResult = "Failed to create temporary file.";
                    return;
                }

                $ch = curl_init($path);
                curl_setopt($ch, CURLOPT_FILE, $fp);
                curl_setopt($ch, CURLOPT_FOLLOWLOCATION, true);
                curl_setopt($ch, CURLOPT_FAILONERROR, true);
                curl_setopt($ch, CURLOPT_TIMEOUT, 60);

                if (!curl_exec($ch)) {
                    $error = curl_error($ch);
                    curl_close($ch);
                    fclose($fp);
                    unlink($tmpFile);
                    $this->lastResult = "Failed to download package: {$error}";
                    return;
                }

                curl_close($ch);
                fclose($fp);
            } else {
                if (!copy($path, $tmpFile)) {
                    throw new \RuntimeException("Failed to copy package archive.");
                }
            }

            $facade = new PackageFacade();
            $installer = new PackageInstaller(
                new Extractor(new ZipArchive(), new TransientStorageEntry(basename($tmpFile), $tmpFile), TEMP . 'installer'),
                new PackageMover('', PACKAGES),
                new PackageStorageTreeGenerator(new LocalFileSystemService(), new StorageRepository()),
                $facade->getRepository()
            );
            if ($updating) {
                if (!$installer->update()) throw new \RuntimeException('Package update failed.');
            } else {
                $installer->execute();
            }

            $this->lastResult = $updating ? "Package updated successfully." : "Package installed successfully.";

        } catch (Throwable $e) {
            $this->lastResult = ($updating ? "Failed to update package: " : "Failed to install package: ") . $e->getMessage();
        } finally {
            if (file_exists($tmpFile)) {
                unlink($tmpFile);
            }
        }
    }
```


</details>

<a id="method-remove"></a>

### `remove`

[Source line 168](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php#L168)

```php
private function remove(string $packageId): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packageId` | `string $packageId` | Installed package ID used for metadata/schema/storage ownership. |


State writes: `$this->lastResult`.

Failure handling catches `Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function remove(string $packageId): void
    {
        try {
            $uninstaller = new PackageUninstaller();
            if (!$uninstaller->uninstall((int)$packageId)) {
                $this->lastResult = "Failed to remove package: " . implode("\n", $uninstaller->getErrors());
                return;
            }
            $this->lastResult = "Package {$packageId} removed successfully.";
        } catch (Throwable $e) {
            $this->lastResult = "Failed to remove package: {$e->getMessage()}";
        }
    }
```


</details>

<a id="method-enable"></a>

### `enable`

[Source line 182](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php#L182)

```php
private function enable(string $packageId): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packageId` | `string $packageId` | Installed package ID used for metadata/schema/storage ownership. |


State writes: `$this->lastResult`.

Failure handling catches `Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function enable(string $packageId): void
    {
        try {
            (new PackageFacade())->enablePackage((int) $packageId);
            $this->lastResult = "Package {$packageId} enabled.";
        } catch (Throwable $e) {
            $this->lastResult = "Failed to enable package: {$e->getMessage()}";
        }
    }
```


</details>

<a id="method-disable"></a>

### `disable`

[Source line 192](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php#L192)

```php
private function disable(string $packageId): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$packageId` | `string $packageId` | Installed package ID used for metadata/schema/storage ownership. |


State writes: `$this->lastResult`.

Failure handling catches `Throwable`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function disable(string $packageId): void
    {
        try {
            (new PackageFacade())->disablePackage((int) $packageId);
            $this->lastResult = "Package {$packageId} disabled.";
        } catch (Throwable $e) {
            $this->lastResult = "Failed to disable package: {$e->getMessage()}";
        }
    }
```


</details>

<a id="method-listpackages"></a>

### `listPackages`

[Source line 202](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php#L202)

```php
private function listPackages(): void
```


State writes: `$this->lastResult`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function listPackages(): void
    {
        $colors = [
            'id'         => "\033[1;34m",
            'name'       => "\033[1;32m",
            'version'    => "\033[1;33m",
            'min'        => "\033[1;34m",
            'max'        => "\033[1;34m",
            'license'    => "\033[1;36m",
            'author'     => "\033[1;35m",
            'system'     => "\033[1;33m",
            'type'       => "\033[1;34m",
            'status'     => "\033[1;36m",
            'reset'      => "\033[0m"
        ];

        $headers = [
            'id' => 'ID',
            'name' => 'Name',
            'version' => 'Version',
            'min' => 'MinAWT',
            'max' => 'MaxAWT',
            'license' => 'License',
            'author' => 'Author',
            'system' => 'System',
            'type' => 'Type',
            'status' => 'Status'
        ];

        $displayWidth = static fn(string $value): int => function_exists('mb_strwidth')
            ? mb_strwidth($value, 'UTF-8')
            : strlen($value);
        $colWidths = array_map($displayWidth, $headers);
        $rows = [];
        $packages = (new PackageFacade())->getService()->getInstalled();

        foreach ($packages as $package) {
            if (!is_object($package)) continue;

            $info = $package->toArray();
            $row = [
                'id' => $info['id'] ?? 'N/A',
                'name' => $info['name'] ?? 'N/A',
                'version' => $info['version'] ?? 'N/A',
                'min' => $info['minimum_awt_version'] ?? 'N/A',
                'max' => $info['maximum_awt_version'] ?? 'N/A',
                'license' => $info['license'] ?? 'N/A',
                'author' => $info['author'] ?? 'N/A',
                'system' => $package->getSystem() ? 'Yes' : 'No',
                'type' => $info['type'] ?? 'N/A',
                'status' => $package->getStatus() ? 'Enabled' : 'Disabled'
            ];

            foreach ($row as $column => $value) {
                $row[$column] = (string) $value;
                $colWidths[$column] = max($colWidths[$column], $displayWidth($row[$column]));
            }
            $rows[] = $row;
        }

        $pad = static fn(string $value, string $column): string => $value
            . str_repeat(' ', $colWidths[$column] - $displayWidth($value));

        $headerCells = [];
        foreach ($headers as $column => $label) {
            $headerCells[] = $pad($label, $column);
        }

        $this->lastResult = "Installed packages:\n";
        $this->lastResult .= implode(' ', $headerCells) . "\n";
        $this->lastResult .= str_repeat('-', array_sum($colWidths) + count($headers) - 1) . "\n";

        foreach ($rows as $row) {
            $cells = [];
            foreach ($row as $column => $value) {
                $cells[] = $colors[$column] . $pad($value, $column) . $colors['reset'];
            }
            $this->lastResult .= implode(' ', $cells) . "\n";
        }
    }
```


</details>

<a id="method-result"></a>

### `result`

[Source line 284](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/cli/commands/PackageManagerCommand.php#L284)

```php
public function result(): string
```


Return expressions (including local callbacks): `$this->lastResult`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function result(): string
    {
        return $this->lastResult;
    }
```


</details>

## Related types

- [cli\interfaces\CLICommand](Internals-Cli-Interfaces-CLICommand)

- [installer\package\Extractor](Internals-Installer-Package-Extractor)

- [installer\package\PackageInstaller](Internals-Installer-Package-PackageInstaller)

- [installer\package\PackageMover](Internals-Installer-Package-PackageMover)

- [installer\package\PackageStorageTreeGenerator](Internals-Installer-Package-PackageStorageTreeGenerator)

- [package\facade\PackageFacade](Internals-Package-Facade-PackageFacade)

- [uninstaller\PackageUninstaller](Internals-Uninstaller-PackageUninstaller)

- [vfs\storage\Storage](Internals-Vfs-Storage-Storage)

- [vfs\storage\StorageRepository](Internals-Vfs-Storage-StorageRepository)

- [vfs\storage\services\LocalFileSystemService](Internals-Vfs-Storage-Services-LocalFileSystemService)

- [vfs\transient\TransientStorage](Internals-Vfs-Transient-TransientStorage)

- [vfs\transient\TransientStorageEntry](Internals-Vfs-Transient-TransientStorageEntry)
