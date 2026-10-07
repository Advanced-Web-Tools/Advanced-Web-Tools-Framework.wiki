# response\senders\PdfSender

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Responses) · [Developer guide](Developer-Guide-Responses-and-Errors)

Source: [awt_src/classes/response/senders/PdfSender.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/senders/PdfSender.php) · Snapshot `8411f4287706`.

Response builds status, headers and data/file payloads, chooses a MIME sender, and emits HTTP output. JSON arrays are wrapped in a status/message/data envelope.

## PdfSender

### Declaration and architectural role

```php
class PdfSender extends AbstractSender
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [supportedMimes](#method-supportedmimes) | `public function supportedMimes(): array` |
| [send](#method-send) | `public function send(mixed $payload, int $status, array $headers): void` |

<a id="method-supportedmimes"></a>

### `supportedMimes`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/senders/PdfSender.php#L7)

```php
public function supportedMimes(): array
```


Return expressions (including local callbacks): `['application/pdf']`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function supportedMimes(): array
    {
        return ['application/pdf'];
    }
```


</details>

<a id="method-send"></a>

### `send`

[Source line 17](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/senders/PdfSender.php#L17)

```php
public function send(mixed $payload, int $status, array $headers): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$payload` | `mixed $payload` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$status` | `int $status` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$headers` | `array $headers` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


$payload must be a file path.
Pass header 'Content-Disposition: attachment; filename="file.pdf"'
via $headers if you want a forced download rather than inline view.

External effects include `header`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * $payload must be a file path.
     * Pass header 'Content-Disposition: attachment; filename="file.pdf"'
     * via $headers if you want a forced download rather than inline view.
     */
    public function send(mixed $payload, int $status, array $headers): void
    {
        $path = (string) $payload;
        $this->requireReadable($path);

        $size = $this->fileSize($path);

        $this->emitStatus($status);
        $this->emitContentType('application/pdf');
        header("Content-Length: $size");

        // Default to inline viewing unless the caller sets Content-Disposition.
        if (!isset($headers['Content-Disposition'])) {
            $filename = basename($path);
            header("Content-Disposition: inline; filename=\"$filename\"");
        }

        $this->emitHeaders($headers);
        $this->streamFile($path);
    }
```


</details>

## Related types

- [response\senders\AbstractSender](Internals-Response-Senders-AbstractSender)
