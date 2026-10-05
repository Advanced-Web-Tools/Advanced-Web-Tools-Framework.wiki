# `vfs\storage\StorageManager`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Coordinates file operations, repository persistence, and owner-specific placement strategies.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/storage/StorageManager.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/storage/StorageManager.php) (declaration near line 11).

```php
class StorageManager implements IStorageManager
```

Related contracts and collaborators (including the parent reference where available):

- [`context\events\GetContextEvent`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Events-GetContextEvent)
- [`vfs\storage\interfaces\IFileSystemService`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IFileSystemService)
- [`vfs\storage\interfaces\IOwnerStorageStrategy`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IOwnerStorageStrategy)
- [`vfs\storage\interfaces\IStorageManager`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IStorageManager)
- [`vfs\storage\interfaces\IStorageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-Interfaces-IStorageRepository)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$strategies`

```php
private array $strategies = [];
```

Declared default: `[]`.

Used by `registerStrategy()`, `registerLocal()`. These operations describe how the state is initialized, read, or changed.

### `$repository`

```php
private readonly IStorageRepository $repository;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `get()`, `relocate()`, `delete()`, `copy()`. These operations describe how the state is initialized, read, or changed.

### `$fileSystem`

```php
private readonly IFileSystemService $fileSystem;
```

Constructor-promoted property: initialized from the corresponding constructor argument. A default on that argument applies when omitted.

Used by `move()`, `relocate()`, `restore()`, `delete()`, `copy()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct(
        private readonly IStorageRepository $repository,
        private readonly IFileSystemService $fileSystem,
        array $strategies = []
    )
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `private readonly IStorageRepository $repository` | See signature for accepted type and optional default. |
| `private readonly IFileSystemService $fileSystem` | See signature for accepted type and optional default. |
| `array $strategies = []` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($strategies as $strategy) $this->registerStrategy($strategy);
```

</details>

### `registerStrategy()`

Runs the registerStrategy operation. Updates `$this->strategies[$strategy->supports()->value]`.

```php
public function registerStrategy(IOwnerStorageStrategy $strategy): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `IOwnerStorageStrategy $strategy` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->strategies[$strategy->supports()->value] = $strategy;
```

</details>

### `get()`

Returns `$this->repository->fetchById($id)`.

```php
public function get(int $id): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: `StorageEntry`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->repository->fetchById($id);
```

</details>

### `move()`

Runs the move operation. Uses `get()`, `relocate()`.

```php
public function move(int $id, string $location): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |
| `string $location` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$entry = $this->get($id);
        if (!$this->fileSystem->makeDirectory($location)) return false;
        return $this->relocate($entry, FileName::unique($location, $entry->getPath()));
```

</details>

### `rename()`

Runs the rename operation. Uses `get()`, `relocate()`.

```php
public function rename(int $id, string $name): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |
| `string $name` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$entry = $this->get($id);
        return $this->relocate($entry, FileName::unique(dirname($entry->getPath()), $entry->getPath()), $name);
```

</details>

### `relocate()`

Runs the relocate operation. Uses `restore()`.

```php
private function relocate(StorageEntry $entry, string $destination, ?string $name = null): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |
| `string $destination` | See signature for accepted type and optional default. |
| `?string $name = null` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$oldPath = $entry->getPath();
        $oldName = $entry->getName();
        $oldUrl = $entry->url;
        if (!$this->fileSystem->move($oldPath, $destination)) return false;
        try {
            $entry->setPath($destination);
            if ($name !== null) {
                $entry->setName($name);
                if ($oldUrl === null || $oldUrl === '/storage/' . $entry->id . '/' . rawurlencode($oldName)
                    || $oldUrl === '/storage/' . $entry->id . '/' . $oldName) $entry->setUrl();
            }
            if ($this->repository->update($entry)) return true;
        } catch (\Throwable $e) {
            $this->restore($destination, $oldPath);
            $entry->setPath($oldPath)->setName($oldName);
            $entry->url = $oldUrl;
            throw $e;
        }
        $this->restore($destination, $oldPath);
        $entry->setPath($oldPath)->setName($oldName);
        $entry->url = $oldUrl;
        return false;
```

</details>

### `restore()`

Runs the restore operation.

```php
private function restore(string $source, string $destination): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $source` | See signature for accepted type and optional default. |
| `string $destination` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$this->fileSystem->move($source, $destination)) {
            throw new \RuntimeException("Could not restore file to {$destination}; file remains at {$source}.");
        }
```

</details>

### `delete()`

Runs the delete operation. Uses `get()`, `restore()`.

```php
public function delete(int $id): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: `bool`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$entry = $this->get($id);
        $path = $entry->getPath();
        $backup = FileName::unique(dirname($path), $path);
        if (!$this->fileSystem->move($path, $backup)) return false;
        try {
            $deleted = $this->repository->delete($entry);
        } catch (\Throwable $e) {
            $this->restore($backup, $path);
            throw $e;
        }
        if (!$deleted) { $this->restore($backup, $path); return false; }
        if (!$this->fileSystem->delete($backup)) {
            throw new \RuntimeException("Storage record deleted, but file cleanup failed: {$backup}");
        }
        return true;
```

</details>

### `copy()`

Runs the copy operation. Uses `get()`.

```php
public function copy(int $id): StorageEntry
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $id` | See signature for accepted type and optional default. |

Return contract: `StorageEntry`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$entry = $this->get($id);
        $path = FileName::unique(dirname($entry->getPath()), $entry->getPath());
        if (!$this->fileSystem->copy($entry->getPath(), $path)) throw new \RuntimeException('Could not copy storage file.');
        try {
            $copy = (new StorageEntry())->setPath($path)->setName('copy_' . $entry->getName())
                ->setSize($this->fileSystem->fileSize($path))->setLastModified($this->fileSystem->lastModified($path))
                ->setOwnerType($entry->getOwnerType())->setOwnerId($entry->getOwnerId())
                ->setMiddleware($entry->getMiddleware());
            return $this->repository->create($copy);
        } catch (\Throwable $e) {
            if (!$this->fileSystem->delete($path)) throw new \RuntimeException("Could not clean up failed copy: {$path}", previous: $e);
            throw $e;
        }
```

</details>

### `registerLocal()`

Runs the registerLocal operation.

```php
public function registerLocal(StorageEntry $entry, ?string $ownerName = null): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `StorageEntry $entry` | See signature for accepted type and optional default. |
| `?string $ownerName = null` | See signature for accepted type and optional default. |

Return contract: `bool`.

Direct exception construction: `\RuntimeException`, `\LogicException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$ownerType = $entry->getOwnerType();
        if ($ownerType === null || !isset($this->strategies[$ownerType->value])) {
            throw new \RuntimeException('No storage strategy registered for owner type: ' . ($ownerType?->value ?? 'null'));
        }
        if ($ownerName === null) {
            global $eventDispatcher;
            if (!isset($eventDispatcher)) throw new \LogicException('Supply an owner name when no context dispatcher is available.');
            $event = new GetContextEvent();
            $eventDispatcher->dispatch($event);
            $context = $event->getContext();
            $ownerName = $context->contextName;
            if ($entry->getOwnerId() === null) $entry->setOwnerId($context->contextId);
        }
        return $this->strategies[$ownerType->value]->register($entry, $ownerName);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\storage;

use context\events\GetContextEvent;
use vfs\storage\interfaces\IFileSystemService;
use vfs\storage\interfaces\IOwnerStorageStrategy;
use vfs\storage\interfaces\IStorageManager;
use vfs\storage\interfaces\IStorageRepository;

// Integration helper: caller supplies the initialized component and inputs.
function useStorageManager(\vfs\storage\StorageManager $component, IOwnerStorageStrategy $strategy): void
{
    $component->registerStrategy($strategy);
}
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
