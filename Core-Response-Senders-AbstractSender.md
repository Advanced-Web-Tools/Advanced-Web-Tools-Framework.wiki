# `response\senders\AbstractSender`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Shared sender helpers for HTTP headers, file delivery, and partial/range requests.

## How it works

Response resolves a MIME type, then delegates delivery to a registry sender. Forced MIME wins over file-extension resolution and Accept negotiation. JSON array data gains a status/message/data envelope. File and media senders emit headers and bytes.

## Declaration and source

Source: [awt_src/classes/response/senders/AbstractSender.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/response/senders/AbstractSender.php) (declaration near line 7).

```php
abstract class AbstractSender implements SenderInterface
```

Related contracts and collaborators (including the parent reference where available):

- [`response\interface\SenderInterface`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Interface-SenderInterface)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `emitStatus()`

Runs the emitStatus operation.

```php
protected function emitStatus(int $status): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $status` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: HTTP headers/status.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
http_response_code($status);
```

</details>

### `emitHeaders()`

Runs the emitHeaders operation.

```php
protected function emitHeaders(array $headers): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $headers` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: HTTP headers/status.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($headers as $name => $value) {
            header("$name: $value");
        }
```

</details>

### `emitContentType()`

Runs the emitContentType operation.

```php
protected function emitContentType(string $mime): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $mime` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: HTTP headers/status.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
header("Content-Type: $mime");
```

</details>

### `requireReadable()`

Runs the requireReadable operation.

```php
protected function requireReadable(string $path): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!file_exists($path)) {
            throw new \RuntimeException("File not found: '$path'.");
        }
        if (!is_readable($path)) {
            throw new \RuntimeException("File not readable: '$path'.");
        }
```

</details>

### `fileSize()`

Runs the fileSize operation.

```php
protected function fileSize(string $path): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `int`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$size = filesize($path);
        if ($size === false) {
            throw new \RuntimeException("Cannot determine file size: '$path'.");
        }
        return $size;
```

</details>

### `streamFile()`

Stream a whole file in 8 KB chunks. Uses `requireReadable()`.

```php
protected function streamFile(string $path): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->requireReadable($path);
        $handle = fopen($path, 'rb');
        if ($handle === false) {
            throw new \RuntimeException("Cannot open file: '$path'.");
        }
        while (!feof($handle)) {
            echo fread($handle, 8192);
            flush();
        }
        fclose($handle);
```

</details>

### `streamRange()`

Stream a byte range from a file (for Range requests).

```php
protected function streamRange(string $path, int $start, int $length): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |
| `int $start` | See signature for accepted type and optional default. |
| `int $length` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$handle = fopen($path, 'rb');
        if ($handle === false) {
            throw new \RuntimeException("Cannot open file: '$path'.");
        }
        fseek($handle, $start);
        $remaining = $length;
        while ($remaining > 0 && !feof($handle)) {
            $chunk      = min(8192, $remaining);
            $data       = fread($handle, $chunk);
            $remaining -= strlen($data);
            echo $data;
            flush();
        }
        fclose($handle);
```

</details>

### `parseRange()`

Parse an HTTP Range header → [start, end].

```php
protected function parseRange(string $range, int $fileSize): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $range` | See signature for accepted type and optional default. |
| `int $fileSize` | See signature for accepted type and optional default. |

Return contract: `array`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: HTTP headers/status.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!preg_match('/bytes=(\d*)-(\d*)/', $range, $m)) {
            throw new \RuntimeException("Malformed Range header: '$range'.");
        }
        $start = $m[1] !== '' ? (int) $m[1] : 0;
        $end   = $m[2] !== '' ? (int) $m[2] : $fileSize - 1;

        if ($start > $end || $end >= $fileSize) {
            http_response_code(416);
            header("Content-Range: bytes */$fileSize");
            throw new \RuntimeException("Range not satisfiable.");
        }
        return [$start, $end];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace response\senders;

use response\interface\SenderInterface;

// Placeholder declaration; no operations are currently implemented.
$placeholder = new \response\senders\AbstractSender();
```

For a complete feature workflow, see [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
