# `bootstrap\controllers\StorageController`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Bootstrap controllers guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Architecture)

## Purpose

Handles built-in /storage downloads and exact public /awt_packages asset requests.

## How it works

The built-in storage controller is required explicitly during default-route creation. It is not found through the awt_src namespace autoloader. Its routes handle persistent storage and restricted public package assets.

## Declaration and source

Source: [bootstrap/controllers/StorageController.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/bootstrap/controllers/StorageController.php) (declaration near line 12).

```php
class StorageController extends Controller
```

Related contracts and collaborators (including the parent reference where available):

- [`controller\Controller`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Controller-Controller)
- [`response\Response`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Response)
- [`vfs\resource\PublicResource`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Resource-PublicResource)
- [`vfs\storage\StorageAccess`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageAccess)
- [`vfs\storage\StorageAccessDenied`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageAccessDenied)
- [`vfs\storage\StorageRepository`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Vfs-Storage-StorageRepository)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$controllerName`

```php
public string $controllerName = 'DefaultStorageController';
```

Declared default: `'DefaultStorageController'`.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `index()`

Runs the index operation. Uses `fileResponse()`.

```php
public function index(array|string $params): Response
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array&#124;string $params` | See signature for accepted type and optional default. |

Return contract: `Response`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!is_array($params) || !isset($params['id']) || !ctype_digit((string) $params['id'])) return Response::make(404);
        try {
            // Always hydrate current metadata and authorize before serving, including database cache hits.
            $entry = (new StorageRepository())->fetchById((int) $params['id']);
            StorageAccess::authorize($entry);
        } catch (\OutOfBoundsException $e) {
            return Response::make(404);
        } catch (StorageAccessDenied $e) {
            return Response::make(403);
        }
        $path = $entry->getPath();
        if (!is_file($path) || !is_readable($path)) return Response::make(404);
        return $this->fileResponse($path);
```

</details>

### `Resource()`

Runs the Resource operation. Uses `fileResponse()`.

```php
public function Resource(array|string $params): Response
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array&#124;string $params` | See signature for accepted type and optional default. |

Return contract: `Response`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!is_array($params)) return Response::make(404);
        $package = $params['package'] ?? 'System';
        if (!is_string($package) || !preg_match('/^[a-zA-Z0-9_.-]+$/D', $package) || $package === '.' || $package === '..') return Response::make(404);
        $segments = [];
        for ($i = 0; isset($params['resource' . $i]); $i++) $segments[] = rawurldecode($params['resource' . $i]);
        $segments[] = rawurldecode($params['file'] ?? '');
        $relative = implode('/', $segments);
        // Resolve the exact URL path; filename-only recursive lookup is reserved for internal callers.
        $directory = rtrim(PACKAGES, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR . $package;
        $path = $directory . DIRECTORY_SEPARATOR . $relative;
        foreach (explode('/', $relative) as $segment) {
            if ($segment === '' || $segment === '.' || $segment === '..' || str_contains($segment, '\\') || str_contains($segment, "\0")) return Response::make(404);
        }
        if (!PublicResource::allows($package, $path)) return Response::make(404);
        return $this->fileResponse($path);
```

</details>

### `fileResponse()`

Runs the fileResponse operation.

```php
private function fileResponse(string $path): Response
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `Response`.

Direct effects visible in this implementation: HTTP headers/status.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$response = Response::make(200)->file($path)->header('X-Content-Type-Options', 'nosniff');
        // Unknown extensions are binary files, regardless of the request Accept header.
        if ((new \response\resolvers\MimeResolver())->fromPath($path) === null) $response->asFile();
        return $response;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace bootstrap\controllers;

use controller\Controller;
use response\Response;
use vfs\resource\PublicResource;
use vfs\storage\StorageAccess;
use vfs\storage\StorageAccessDenied;
use vfs\storage\StorageRepository;

// Integration helper: caller supplies the initialized component and inputs.
function useStorageController(\bootstrap\controllers\StorageController $component, array|string $params): void
{
    $component->index($params);
}
```

For a complete feature workflow, see [Bootstrap controllers guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Architecture).
