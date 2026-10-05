# `response\resolvers\MimeResolver`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Resolves MIME types from file extensions and the HTTP Accept header.

## How it works

Response resolves a MIME type, then delegates delivery to a registry sender. Forced MIME wins over file-extension resolution and Accept negotiation. JSON array data gains a status/message/data envelope. File and media senders emit headers and bytes.

## Declaration and source

Source: [awt_src/classes/response/resolvers/MimeResolver.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/response/resolvers/MimeResolver.php) (declaration near line 5).

```php
class MimeResolver
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `EXT_MAP`

```php
private const EXT_MAP = [

        'json'        => 'application/json',
        'html'        => 'text/html',
        'htm'         => 'text/html',
        'css'         => 'text/css',
        'js'          => 'application/javascript',
        'mjs'         => 'application/javascript',
        'xml'         => 'application/xml',
        'txt'         => 'text/plain',
        'csv'         => 'text/csv',

        'pdf'         => 'application/pdf',

        'jpg'         => 'image/jpeg',
        'jpeg'        => 'image/jpeg',
        'png'         => 'image/png',
        'gif'         => 'image/gif',
        'webp'        => 'image/webp',
        'svg'         => 'image/svg+xml',
        'ico'         => 'image/x-icon',
        'bmp'         => 'image/bmp',
        'tiff'        => 'image/tiff',
        'tif'         => 'image/tiff',
        'avif'        => 'image/avif',

        'mp3'         => 'audio/mpeg',
        'wav'         => 'audio/wav',
        'ogg'         => 'audio/ogg',
        'oga'         => 'audio/ogg',
        'aac'         => 'audio/aac',
        'flac'        => 'audio/flac',
        'm4a'         => 'audio/x-m4a',
        'weba'        => 'audio/webm',

        'mp4'         => 'video/mp4',
        'webm'        => 'video/webm',
        'ogv'         => 'video/ogg',
        'mov'         => 'video/quicktime',
        'avi'         => 'video/x-msvideo',
        'mkv'         => 'video/x-matroska',
        '3gp'         => 'video/3gpp',
    ];
```

Declared value: `[ 'json' => 'application/json', 'html' => 'text/html', 'htm' => 'text/html', 'css' => 'text/css', 'js' => 'application/javascript', 'mjs' => 'application/javascript', 'xml' => 'application/xml', 'txt' => 'text/plain', 'csv' => 'text/csv', 'pdf' => 'application/pdf', 'jpg' => 'image/jpeg', 'jpeg' => 'image/jpeg', 'png' => 'image/png', 'gif' => 'image/gif', 'webp' => 'image/webp', 'svg' => 'image/svg+xml', 'ico' => 'image/x-icon', 'bmp' => 'image/bmp', 'tiff' => 'image/tiff', 'tif' => 'image/tiff', 'avif' => 'image/avif', 'mp3' => 'audio/mpeg', 'wav' => 'audio/wav', 'ogg' => 'audio/ogg', 'oga' => 'audio/ogg', 'aac' => 'audio/aac', 'flac' => 'audio/flac', 'm4a' => 'audio/x-m4a', 'weba' => 'audio/webm', 'mp4' => 'video/mp4', 'webm' => 'video/webm', 'ogv' => 'video/ogg', 'mov' => 'video/quicktime', 'avi' => 'video/x-msvideo', 'mkv' => 'video/x-matroska', '3gp' => 'video/3gpp', ]`.

Map of file extension → MIME type.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `fromPath()`

Resolve MIME from a file path's extension. Returns null when extension is unknown.

```php
public function fromPath(string $path): ?string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$ext = strtolower(pathinfo($path, PATHINFO_EXTENSION));
        return self::EXT_MAP[$ext] ?? null;
```

</details>

### `fromAccept()`

Resolve the best MIME from an HTTP Accept header string.
 Picks the first accepted type that we recognise, respecting q-values. Falls back to null when nothing matches.

```php
public function fromAccept(string $accept): ?string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $accept` | See signature for accepted type and optional default. |

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$known = array_unique(array_values(self::EXT_MAP));
        $parts = array_map('trim', explode(',', $accept));

        // Build [ mime => q ] with q-value sorting.
        $weighted = [];
        foreach ($parts as $part) {
            [$type, $params] = array_pad(explode(';', $part, 2), 2, '');
            $type = strtolower(trim($type));
            $q    = 1.0;
            if (preg_match('/q=([\d.]+)/', (string) $params, $m)) {
                $q = (float) $m[1];
            }
            $weighted[$type] = $q;
        }
        arsort($weighted);

        foreach (array_keys($weighted) as $accepted) {
            // Exact match.
            if (in_array($accepted, $known, true)) {
                return $accepted;
            }
            // Wildcard: e.g. "text/*" matches "text/html".
            if (str_ends_with($accepted, '/*')) {
                $prefix = substr($accepted, 0, -1); // "text/"
                foreach ($known as $mime) {
                    if (str_starts_with($mime, $prefix)) {
                        return $mime;
                    }
                }
            }
        }

        return null;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace response\resolvers;

// Integration helper: caller supplies the initialized component and inputs.
function useMimeResolver(\response\resolvers\MimeResolver $component, string $path): void
{
    $component->fromPath($path);
}
```

For a complete feature workflow, see [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
