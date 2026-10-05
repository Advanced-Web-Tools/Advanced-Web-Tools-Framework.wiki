# `response\senders\AudioSender`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Provides AudioSender operations within http responses. The declarations and implementation notes below describe the current behavior.

## How it works

Response resolves a MIME type, then delegates delivery to a registry sender. Forced MIME wins over file-extension resolution and Accept negotiation. JSON array data gains a status/message/data envelope. File and media senders emit headers and bytes.

## Declaration and source

Source: [awt_src/classes/response/senders/AudioSender.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/response/senders/AudioSender.php) (declaration near line 5).

```php
class AudioSender extends AbstractSender
```

Related contracts and collaborators (including the parent reference where available):

- [`response\senders\AbstractSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-AbstractSender)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `MIMES`

```php
private const MIMES = [
        'audio/mpeg',
        'audio/ogg',
        'audio/wav',
        'audio/webm',
        'audio/aac',
        'audio/flac',
        'audio/x-m4a',
    ];
```

Declared value: `[ 'audio/mpeg', 'audio/ogg', 'audio/wav', 'audio/webm', 'audio/aac', 'audio/flac', 'audio/x-m4a', ]`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `supportedMimes()`

Returns `self::MIMES`.

```php
public function supportedMimes(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::MIMES;
```

</details>

### `send()`

$payload must be a file path. Handles HTTP Range requests for audio seeking. Uses `requireReadable()`, `mimeFromPath()`, `fileSize()`, `parseRange()`, `emitContentType()`, `emitHeaders()`, `streamRange()`, `emitStatus()`, `streamFile()`.

```php
public function send(mixed $payload, int $status, array $headers): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `mixed $payload` | See signature for accepted type and optional default. |
| `int $status` | See signature for accepted type and optional default. |
| `array $headers` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: HTTP headers/status.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$path = (string) $payload;
        $this->requireReadable($path);

        $mime     = $this->mimeFromPath($path);
        $fileSize = $this->fileSize($path);
        $range    = $_SERVER['HTTP_RANGE'] ?? null;

        if ($range) {
            [$start, $end] = $this->parseRange($range, $fileSize);
            $length        = $end - $start + 1;

            http_response_code(206);
            $this->emitContentType($mime);
            header("Content-Length: $length");
            header("Content-Range: bytes $start-$end/$fileSize");
            header('Accept-Ranges: bytes');
            $this->emitHeaders($headers);

            $this->streamRange($path, $start, $length);
        } else {
            $this->emitStatus($status);
            $this->emitContentType($mime);
            header("Content-Length: $fileSize");
            header('Accept-Ranges: bytes');
            $this->emitHeaders($headers);

            $this->streamFile($path);
        }
```

</details>

### `mimeFromPath()`

Runs the mimeFromPath operation.

```php
private function mimeFromPath(string $path): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `string`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$ext = strtolower(pathinfo($path, PATHINFO_EXTENSION));
        return match ($ext) {
            'mp3'         => 'audio/mpeg',
            'ogg', 'oga'  => 'audio/ogg',
            'wav'         => 'audio/wav',
            'weba'        => 'audio/webm',
            'aac'         => 'audio/aac',
            'flac'        => 'audio/flac',
            'm4a'         => 'audio/x-m4a',
            default       => throw new \RuntimeException("Unsupported audio extension: '.$ext'."),
        };
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace response\senders;

// Integration helper: caller supplies the initialized component and inputs.
function useAudioSender(\response\senders\AudioSender $component): void
{
    $component->supportedMimes();
}
```

For a complete feature workflow, see [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
