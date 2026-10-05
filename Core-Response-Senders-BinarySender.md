# `response\senders\BinarySender`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Provides BinarySender operations within http responses. The declarations and implementation notes below describe the current behavior.

## How it works

Response resolves a MIME type, then delegates delivery to a registry sender. Forced MIME wins over file-extension resolution and Accept negotiation. JSON array data gains a status/message/data envelope. File and media senders emit headers and bytes.

## Declaration and source

Source: [awt_src/classes/response/senders/BinarySender.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/response/senders/BinarySender.php) (declaration near line 5).

```php
class BinarySender extends AbstractSender
```

Related contracts and collaborators (including the parent reference where available):

- [`response\senders\AbstractSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-AbstractSender)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `supportedMimes()`

Returns `['application/octet-stream']`.

```php
public function supportedMimes(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ['application/octet-stream'];
```

</details>

### `send()`

$payload must be a file path. Forces a file-download dialog in the browser. Uses `requireReadable()`, `fileSize()`, `emitStatus()`, `emitContentType()`, `emitHeaders()`, `streamFile()`.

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

        $size     = $this->fileSize($path);
        $filename = basename($path);

        $this->emitStatus($status);
        $this->emitContentType('application/octet-stream');
        header("Content-Length: $size");

        if (!isset($headers['Content-Disposition'])) {
            header("Content-Disposition: attachment; filename=\"$filename\"");
        }

        $this->emitHeaders($headers);
        $this->streamFile($path);
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace response\senders;

// Integration helper: caller supplies the initialized component and inputs.
function useBinarySender(\response\senders\BinarySender $component): void
{
    $component->supportedMimes();
}
```

For a complete feature workflow, see [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
