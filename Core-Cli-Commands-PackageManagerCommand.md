# `cli\commands\PackageManagerCommand`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli)

## Purpose

Implements the CLICommand contract for the packagemanager command: command name/help, execution, and buffered result.

## How it works

The CLI uses the same package bootstrap as web requests but skips request routing. Packages can register commands before dispatch. The handler calls execute(command,args), then prints result(). The interactive loop continues until EOF.

## Declaration and source

Source: [awt_src/classes/cli/commands/PackageManagerCommand.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/cli/commands/PackageManagerCommand.php) (declaration near line 12).

```php
class PackageManagerCommand implements CLICommand
```

Related contracts and collaborators (including the parent reference where available):

- [`cli\commands\PackageManager\Install`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Commands-PackageManager-Install)
- [`cli\interfaces\CLICommand`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Interfaces-CLICommand)
- [`packages\enums\EPackageStatus`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Enums-EPackageStatus)
- [`packages\installer\PackageInstaller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Installer-PackageInstaller)
- [`packages\manager\PackageManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Packages-Manager-PackageManager)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$lastResult`

```php
private string $lastResult = '';
```

Declared default: `''`.

Used by `execute()`, `install()`, `remove()`, `enable()`, `disable()`, `listPackages()`, `result()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `getCommand()`

Returns `'pm'`.

```php
public function getCommand(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return 'pm';
```

</details>

### `getHelp()`

Returns `"Initiates package manager\nUse it to manage packages."`.

```php
public function getHelp(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return "Initiates package manager\nUse it to manage packages.";
```

</details>

### `getArguments()`

Returns `[ "install" => "Installs a package", "remove" => "Removes a package", "enable" => "Enables a package", "disable" => "Disables a package", "<path> or <id>" => "For installation, provide a path or URL to a package. For removal, enabling, or disabling, provide package ID.", "list" => "Lists all installed packages." ]`.

```php
public function getArguments(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return [
            "install" => "Installs a package",
            "remove" => "Removes a package",
            "enable" => "Enables a package",
            "disable" => "Disables a package",
            "<path> or <id>" => "For installation, provide a path or URL to a package. For removal, enabling, or disabling, provide package ID.",
            "list" => "Lists all installed packages."
        ];
```

</details>

### `execute()`

Runs the execute operation. Updates `$this->lastResult`, `$this->lastResult`, `$this->lastResult`, `$this->lastResult`, `$this->lastResult`, `$this->lastResult`. Uses `remove()`, `listPackages()`, `enable()`, `disable()`.

```php
public function execute(string $command, array $args = []): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $command` | See signature for accepted type and optional default. |
| `array $args = []` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$action = $args[0] ?? '';
        $pathOrId = $args[1] ?? '';

        if (empty($action)) {
            $this->lastResult = "No action given.\nSpecify one of the following actions: install, remove, enable, disable, list.\n";
            return;
        }

        switch (strtolower($action)) {
            case 'install':
                if (empty($pathOrId)) {
                    $this->lastResult = "No path given.\nSpecify the path or URL to a zip package.\n";
                    return;
                }
                $installer = new Install($pathOrId);
                $installer->install();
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
                }
                $this->disable($pathOrId);
                break;
            default:
                $this->lastResult = "Unknown action: {$action}\nUse install or remove.\n";
                break;
        }
```

</details>

### `install()`

Runs the install operation. Updates `$this->lastResult`, `$this->lastResult`, `$this->lastResult`, `$this->lastResult`, `$this->lastResult`.

```php
private function install(string $path): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if(str_contains($path, '"'))
            $path = str_replace('"', '', $path);

        if (!str_starts_with($path, 'http') && !file_exists($path)) {
            $this->lastResult = "File not found: {$path}";
            return;
        }

        $tmpFile = tempnam(TEMP, "awt_zip_") . ".zip";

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
                copy($path, $tmpFile);
            }

            $fakeFile = [
                "name" => basename($path),
                "type" => "application/zip",
                "tmp_name" => $tmpFile,
                "error" => 0,
                "size" => filesize($tmpFile)
            ];

            $installer = new PackageInstaller($fakeFile);
            $installer
                ->setDataOwner("AWT")
                ->uploadPackage(true)
                ->extractPackage(true)
                ->installPackage()
                ->transferPackageFiles()
                ->extractData()
                ->cleanUp();

            $this->lastResult = "Package installed successfully.";

        } catch (Throwable $e) {
            $this->lastResult = "Failed to install package: {$e->getMessage()}";
        } finally {
            if (file_exists($tmpFile)) {
                unlink($tmpFile);
            }
        }
```

</details>

### `remove()`

Runs the remove operation. Updates `$this->lastResult`, `$this->lastResult`.

```php
private function remove(string $packageId): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $packageId` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
try {
            $manager = new PackageManager();
            $manager->fetchPackages();
            $manager->removePackage((int)$packageId, true);
            $this->lastResult = "Package {$packageId} removed successfully.";
        } catch (Throwable $e) {
            $this->lastResult = "Failed to remove package: {$e->getMessage()}";
        }
```

</details>

### `enable()`

Runs the enable operation. Updates `$this->lastResult`, `$this->lastResult`.

```php
private function enable(string $packageId): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $packageId` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
try {
            $manager = new PackageManager();
            $manager->fetchPackages();
            $manager->enablePackage((int)$packageId);
            $this->lastResult = "Package {$packageId} enabled.";
        } catch (Throwable $e) {
            $this->lastResult = "Failed to enable package: {$e->getMessage()}";
        }
```

</details>

### `disable()`

Runs the disable operation. Updates `$this->lastResult`, `$this->lastResult`.

```php
private function disable(string $packageId): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $packageId` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
try {
            $manager = new PackageManager();
            $manager->fetchPackages();
            $manager->disablePackage((int)$packageId);
            $this->lastResult = "Package {$packageId} disabled.";
        } catch (Throwable $e) {
            $this->lastResult = "Failed to disable package: {$e->getMessage()}";
        }
```

</details>

### `listPackages()`

Runs the listPackages operation. Updates `$this->lastResult`, `$this->lastResult`, `$this->lastResult`, `$this->lastResult`.

```php
private function listPackages(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$colors = [
            'id'         => "\033[1;34m",
            'name'       => "\033[1;32m",
            'version'    => "\033[1;33m",
            'min'        => "\033[1;34m",
            'max'        => "\033[1;34m",
            'license'    => "\033[1;36m",
            'author'     => "\033[1;35m",
            'installed'  => "\033[1;32m",
            'system'     => "\033[1;33m",
            'type'       => "\033[1;34m",
            'status'     => "\033[1;36m",
            'reset'      => "\033[0m"
        ];

        $colWidths = [
            'id'          => 5,
            'name'        => 20,
            'version'     => 10,
            'minAwt'      => 10,
            'maxAwt'      => 10,
            'license'     => 12,
            'author'      => 15,
            'installedBy' => 12,
            'system'      => 8,
            'type'        => 10,
            'status'      => 12
        ];

        $this->lastResult = "Installed packages:\n";

        // Header row
        $this->lastResult .= sprintf(
            "%-{$colWidths['id']}s ".
            "%-{$colWidths['name']}s ".
            "%-{$colWidths['version']}s ".
            "%-{$colWidths['minAwt']}s ".
            "%-{$colWidths['maxAwt']}s ".
            "%-{$colWidths['license']}s ".
            "%-{$colWidths['author']}s ".
            "%-{$colWidths['installedBy']}s ".
            "%-{$colWidths['system']}s ".
            "%-{$colWidths['type']}s ".
            "%-{$colWidths['status']}s\n",

            'ID', 'Name', 'Version', 'MinAWT', 'MaxAWT',
            'License', 'Author', 'InstalledBy', 'System', 'Type', 'Status'
        );

        $this->lastResult .= str_repeat('-', array_sum($colWidths) + 20) . "\n";

        $manager = new PackageManager();
        $manager->fetchPackages();
        $packages = $manager->getPackages();

        foreach ($packages as $package) {
            if (!is_object($package)) continue;

            $info = $package->getInfo();

            $this->lastResult .= sprintf(
                "%s%-{$colWidths['id']}s%s ".
                "%s%-{$colWidths['name']}s%s ".
                "%s%-{$colWidths['version']}s%s ".
                "%s%-{$colWidths['minAwt']}s%s ".
                "%s%-{$colWidths['maxAwt']}s%s ".
                "%s%-{$colWidths['license']}s%s ".
                "%s%-{$colWidths['author']}s%s ".
                "%s%-{$colWidths['installedBy']}s%s ".
                "%s%-{$colWidths['system']}s%s ".
                "%s%-{$colWidths['type']}s%s ".
                "%s%-{$colWidths['status']}s%s\n",

                $colors['id'],        $info['id'] ?? 'N/A',                $colors['reset'],
                $colors['name'],      $info['name'] ?? 'N/A',              $colors['reset'],
                $colors['version'],   $info['version'] ?? 'N/A',           $colors['reset'],
                $colors['min'],       $info['minimumAwtVersion'] ?? 'N/A', $colors['reset'],
                $colors['max'],       $info['maximumAwtVersion'] ?? 'N/A', $colors['reset'],
                $colors['license'],   $info['license'] ?? 'N/A',           $colors['reset'],
                $colors['author'],    $info['author'] ?? 'N/A',            $colors['reset'],
                $colors['installed'], $info['installedBy'] ?? 'N/A',       $colors['reset'],
                $colors['system'],    $info['system'] ?? 'N/A',            $colors['reset'],
                $colors['type'],      $info['type'] ?? 'N/A',              $colors['reset'],
                $colors['status'],    $info['status'] ?? 'N/A',            $colors['reset']
            );
        }
```

</details>

### `result()`

Returns `$this->lastResult`.

```php
public function result(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->lastResult;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace cli\commands;

use cli\commands\PackageManager\Install;
use cli\interfaces\CLICommand;
use packages\enums\EPackageStatus;
use packages\installer\PackageInstaller;
use packages\manager\PackageManager;
use Throwable;

// The caller supplies an initialized PackageManagerCommand implementation/instance.
function inspectPackageManagerCommand(\cli\commands\PackageManagerCommand $component): mixed
{
    return $component->getCommand();
}
```

For a complete feature workflow, see [CLI guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Configuration-And-Cli).
