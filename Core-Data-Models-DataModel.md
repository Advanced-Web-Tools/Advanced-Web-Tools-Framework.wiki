# `data\models\DataModel`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy media data guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Models legacy awt_data records used by package data URLs.

## How it works

Legacy awt_data records remain supported for @data URLs. New persistent storage uses awt_storage. The installer compatibility helper preserves both formats rather than treating them as the same metadata schema.

## Declaration and source

Source: [awt_src/classes/data/models/DataModel.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/data/models/DataModel.php) (declaration near line 7).

```php
class DataModel extends Model
```

Related contracts and collaborators (including the parent reference where available):

- [`model\Model`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Model)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$id`

```php
public ?int $id;
```

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$file_location`

```php
public ?string $file_location = null;
```

Declared default: `null`.

Used by `setFileLocation()`, `getLocation()`, `deleteData()`. These operations describe how the state is initialized, read, or changed.

### `$dataName`

```php
public ?string $dataName = null;
```

Declared default: `null`.

Used by `buildLocation()`. These operations describe how the state is initialized, read, or changed.

### `$dataType`

```php
public ?string $dataType = null;
```

Declared default: `null`.

Used by `buildLocation()`. These operations describe how the state is initialized, read, or changed.

### `$ownerId`

```php
public ?int $ownerId = null;
```

Declared default: `null`.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$ownerName`

```php
public ?string $ownerName = null;
```

Declared default: `null`.

Used by `buildLocation()`. These operations describe how the state is initialized, read, or changed.

### `$ownerType`

```php
public ?string $ownerType = null;
```

Declared default: `null`.

Used by `buildLocation()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(?int $id = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $id = null` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
parent::__construct();

        if ($id !== null) {
            $this->selectByID($id, "awt_data");
            $this->buildLocation();
        }
```

</details>

### `buildFromArray()`

Runs the buildFromArray operation. Uses `buildLocation()`. Returns this instance for chaining on the successful path.

```php
public function buildFromArray(array $array): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $array` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($array as $key => $value) {
            $this->$key = $value;
        }

        $this->buildLocation();
        return $this;
```

</details>

### `buildLocation()`

Runs the buildLocation operation. Updates `$this->ownerType`, `$this->ownerType`, `$this->ownerType`. Uses `setFileLocation()`. Returns this instance for chaining on the successful path.

```php
private function buildLocation(bool $local = false): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `bool $local = false` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$workDir = "";
        $subDir = "";

        if ($this->ownerType === "System") {
            $workDir = "awt_data/";
        }

        if ($this->ownerType === "User") {
            $workDir = "awt_data/media/uploads/";
        }

        if ($this->ownerType === "Package") {
            $workDir = "awt_data/media/packages/";
            $subDir = $this->ownerName . "/";
        }

        if ($local)
            $workdir = "/" . $workDir;

        $workDir .= $this->dataType . "/" . $subDir . $this->dataName;

        $this->setFileLocation($workDir);


        return $this;
```

</details>

### `setFileLocation()`

Runs the setFileLocation operation. Updates `$this->file_location`. Returns this instance for chaining on the successful path.

```php
public function setFileLocation(string $location): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $location` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->file_location = $location;
        return $this;
```

</details>

### `getLocation()`

Runs the getLocation operation. Uses `buildLocation()`.

```php
public function getLocation(bool $local = false): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `bool $local = false` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->buildLocation($local);
        return $this->file_location;
```

</details>

### `deleteData()`

Runs the deleteData operation. Updates `$this->file_location`. Uses `deleteModel()`, `buildLocation()`.

```php
public function deleteData(): bool
```

Return contract: `bool`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$result = $this->deleteModel();
        if (!$result)
            return false;

        $this->buildLocation(true);
        if ($this->file_location == null)
            return false;

        $res = unlink($this->file_location);

        if (!$res)
            return false;

        return true;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace data\models;

use model\Model;

// Integration helper: caller supplies the initialized component and inputs.
function useDataModel(\data\models\DataModel $component, array $array): void
{
    $component->buildFromArray($array);
}
```

For a complete feature workflow, see [Legacy media data guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
