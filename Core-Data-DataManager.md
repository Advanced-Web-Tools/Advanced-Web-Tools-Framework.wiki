# `data\DataManager`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Legacy media data guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Legacy data facade for registering, locating, and managing package media records.

## How it works

Legacy awt_data records remain supported for @data URLs. New persistent storage uses awt_storage. The installer compatibility helper preserves both formats rather than treating them as the same metadata schema.

## Declaration and source

Source: [awt_src/classes/data/DataManager.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/data/DataManager.php) (declaration near line 18).

```php
class DataManager
```

Related contracts and collaborators (including the parent reference where available):

- [`data\enums\EDataOwnerType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-Enums-EDataOwnerType)
- [`data\enums\EDataType`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-Enums-EDataType)
- [`data\models\DataModel`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Data-Models-DataModel)
- [`database\DatabaseManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Database-DatabaseManager)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$data`

```php
public array $data = [];
```

Declared default: `[]`.

Used by `addDataToArray()`, `getData()`, `purgeByOwnerId()`, `deleteData()`. These operations describe how the state is initialized, read, or changed.

### `$database`

```php
private DatabaseManager $database;
```

Used by `__construct()`, `fetchData()`, `fetchByOwnerId()`, `uploadData()`, `purgeByOwnerId()`. These operations describe how the state is initialized, read, or changed.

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
```

</details>

### `fetchData()`

Fetches data from the database. If an ID is provided, it retrieves a specific record; otherwise, it retrieves all data records. The data is then processed and stored in the `$data` property of the object. Uses `addDataToArray()`. Returns this instance for chaining on the successful path.

```php
public function fetchData(?int $id = null): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $id = null` | The ID of the data to fetch (optional). |

Return contract: `self`.

Source PHPDoc declares: `ErrorException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->database->reset();
        if ($id === null) {
            $data = $this->database->table("awt_data")->select()->where(["1" => "1"])->get();
        } else {
            $data = $this->database->table("awt_data")->select()->where(["id" => $id])->get();
        }


        foreach ($data as $key => $d) {
            $model = new DataModel($d['id']);

            $this->addDataToArray($model, $d['id']);
        }

        return $this;
```

</details>

### `fetchByOwnerId()`

Fetches data by a specific owner's ID and processes the fetched data into `Data` objects, adding them to the `$data` property. Uses `addDataToArray()`. Returns this instance for chaining on the successful path.

```php
public function fetchByOwnerId(int $id): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | The ID of the owner whose data should be fetched. |

Return contract: `self`.

Source PHPDoc declares: `ErrorException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$data = $this->database->table("awt_data")->select()->where(["ownerId" => $id])->get();

        foreach ($data as $key => $d) {
            $model = new DataModel($d['id']);
            $this->addDataToArray($model, $d['id']);
        }

        return $this;
```

</details>

### `addDataToArray()`

Adds a `Data` object to the `$data` array. If an ID is provided, the data is stored with that key; otherwise, it appends the data to the array. Updates `$this->data[$id]`, `$this->data[]`. Returns this instance for chaining on the successful path.

```php
public function addDataToArray(DataModel $data, ?int $id = null): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `DataModel $data` | The data object to be added. |
| `?int $id = null` | The optional ID for indexing the data. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($id !== null) {
            $this->data[$id] = $data;
            return $this;
        }
        $this->data[] = $data;
        return $this;
```

</details>

### `getData()`

Retrieves data from the `$data` array. If an ID is provided, it returns the specific data object; otherwise, it returns the entire array of data.

```php
public function getData(?int $id = null): array|DataModel
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?int $id = null` | The ID of the data to retrieve (optional). |

Return contract: `array&#124;DataModel`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($id === null) {
            return $this->data;
        }
        return $this->data[$id];
```

</details>

### `deleteOwnerDirectories()`

Deletes the directories associated with an owner's name across different subdirectories like "audio", "image", "video", etc.

```php
public function deleteOwnerDirectories(string $name): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The owner's name to delete the directories for. |

Return contract: `bool`.

Direct effects visible in this implementation: filesystem writes/moves/deletes, output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$subDirs = [
            "audio",
            "image",
            "video",
            "icon",
            "other",
            "document",
        ];

        foreach ($subDirs as $subDir) {
            $path = DATA . "packages/media/" . $subDir . "/" . $name;
            var_dump($path);
            if (file_exists($path)) {

                rmdir($path);
            } else {
                return false;
            }
        }

        return true;
```

</details>

### `createOwnerDirectories()`

Runs the createOwnerDirectories operation.

```php
public function createOwnerDirectories(string $name): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$subDirs = [
            "audio",
            "image",
            "video",
            "icon",
            "other",
            "document",
        ];

        foreach ($subDirs as $subDir) {
            $path = DATA . "media/packages/" . $subDir . "/" . $name;
            if (!file_exists($path)) {
                mkdir($path, 0775);
            }
        }
```

</details>

### `uploadData()`

Uploads data (e.g., a file) and stores its metadata in the database.

```php
public function uploadData(array $file, string $fileName, string $dataType, string $ownerType = "System", string $ownerName = "AWT", bool $local = false): DataModel|bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $file` | The file to be uploaded, typically containing details such as the temporary file path. |
| `string $fileName` | The name of the file to be saved. |
| `string $dataType` | The type of data (e.g., Image, Video, Audio). |
| `string $ownerType = "System"` | The type of owner for the data, defaulting to System. |
| `string $ownerName = "AWT"` | The name of the owner, defaulting to "Advanced Web Tools". |
| `bool $local = false` | * @return DataModel|bool Returns true if the upload is successful, otherwise false. |

Return contract: `DataModel&#124;bool`.

Source PHPDoc declares: `ErrorException`. Refer to the implementation below for the actual branches.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($ownerName === "AWT") {
            $ownerId = 1;
        } else {
            $package = $this->database->table("awt_package")->select(["*"])->where(["name" => $ownerName])->get();

            if (count($package) === 0) {
                return false;
            }

            $ownerId = $package[0]["id"];
        }

        $upload = ["ownerType" => $ownerType,
            "ownerName" => $ownerName,
            "ownerId" => $ownerId,
            "dataName" => $fileName,
            "dataType" => $dataType
        ];

        $id = $this->database->table("awt_data")->insert($upload)->executeInsert();

        $data = new DataModel();
        $data->buildFromArray($upload);

        if (!$local) {
            move_uploaded_file($file["tmp_name"], $data->getLocation());
        } else {
            rename($file["tmp_name"], $data->getLocation());
        }

        $data->id = $id;
        return $data;
```

</details>

### `purgeByOwnerId()`

Purges all data associated with a given owner ID. It deletes the data from both the database and the file system (directories) and clears the relevant entries from the `$data` array. Uses `fetchByOwnerId()`, `deleteOwnerDirectories()`.

```php
public function purgeByOwnerId(int $id): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | The ID of the owner whose data should be purged. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->fetchByOwnerId($id);

        $ownerName = $this->data[array_key_first($this->data)]->ownerName;

        foreach ($this->data as $key => $d) {
            $status = $d->deleteData($d->id);

            unset($this->data[$key]);

            if (!$status)
                return false;
        }



        if(empty($ownerName))
            return false;

        $result = $this->deleteOwnerDirectories($ownerName);

        if (!$result)
            return false;

        $this->database->table("awt_data")->where(["ownerId" => $id])->delete();

        return true;
```

</details>

### `deleteData()`

Runs the deleteData operation.

```php
public function deleteData(int $dataId): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $dataId` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->data[$dataId]->setModelId($dataId);
        return $this->data[$dataId]->deleteData();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace data;

use data\enums\EDataOwnerType;
use data\enums\EDataType;
use data\models\DataModel;
use database\DatabaseManager;
use ErrorException;

// Integration helper: caller supplies the initialized component and inputs.
function useDataManager(\data\DataManager $component, ?int $id = null): void
{
    $component->fetchData($id);
}
```

For a complete feature workflow, see [Legacy media data guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
