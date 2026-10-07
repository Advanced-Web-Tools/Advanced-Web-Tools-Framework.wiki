# response\interface\SenderInterface

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Responses) · [Developer guide](Developer-Guide-Responses-and-Errors)

Source: [awt_src/classes/response/interface/SenderInterface.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/interface/SenderInterface.php) · Snapshot `8411f4287706`.

Response builds status, headers and data/file payloads, chooses a MIME sender, and emits HTTP output. JSON arrays are wrapped in a status/message/data envelope.

## SenderInterface

### Declaration and architectural role

```php
interface SenderInterface
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [send](#method-send) | `public function send(mixed $payload, int $status, array $headers): void` |
| [supportedMimes](#method-supportedmimes) | `public function supportedMimes(): array` |

<a id="method-send"></a>

### `send`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/interface/SenderInterface.php#L14)

```php
public function send(mixed $payload, int $status, array $headers): void;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$payload` | `mixed $payload` | Raw data, file path, or structured array. |
| `$status` | `int $status` | HTTP status code. |
| `$headers` | `array $headers` | Extra headers to emit before sending body. |


Emit the response to the client.

@param mixed  $payload  Raw data, file path, or structured array.
@param int    $status   HTTP status code.
@param array  $headers  Extra headers to emit before sending body.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-supportedmimes"></a>

### `supportedMimes`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/interface/SenderInterface.php#L21)

```php
public function supportedMimes(): array;
```


MIME types this sender is responsible for.

@return string[]

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
