# `response\Response`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Fluent HTTP response facade. Resolves a MIME sender and envelopes array JSON payloads as status/message/data.

## How it works

Response resolves a MIME type, then delegates delivery to a registry sender. Forced MIME wins over file-extension resolution and Accept negotiation. JSON array data gains a status/message/data envelope. File and media senders emit headers and bytes.

## Declaration and source

Source: [awt_src/classes/response/Response.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/response/Response.php) (declaration near line 43).

```php
class Response implements ResponseInterface
```

Related contracts and collaborators (including the parent reference where available):

- [`response\interface\ResponseInterface`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Interface-ResponseInterface)
- [`response\interface\SenderInterface`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Interface-SenderInterface)
- [`response\registry\SenderRegistry`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Registry-SenderRegistry)
- [`response\resolvers\MimeResolver`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Resolvers-MimeResolver)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$statusCode`

```php
private int     $statusCode = 200;
```

Declared default: `200`.

Used by `status()`, `send()`. These operations describe how the state is initialized, read, or changed.

### `$statusMessage`

```php
private string  $statusMessage = 'OK';
```

Declared default: `'OK'`.

Used by `message()`, `send()`. These operations describe how the state is initialized, read, or changed.

### `$headers`

```php
private array   $headers    = [];
```

Declared default: `[]`.

Used by `header()`, `send()`. These operations describe how the state is initialized, read, or changed.

### `$payload`

```php
private mixed   $payload    = null;
```

Declared default: `null`.

Used by `data()`, `file()`, `send()`, `resolveMime()`. These operations describe how the state is initialized, read, or changed.

### `$forcedMime`

```php
private ?string $forcedMime = null;
```

Declared default: `null`.

Used by `{closure}()`, `resolveMime()`. These operations describe how the state is initialized, read, or changed.

### `$registry`

```php
private static ?SenderRegistry $registry = null;
```

Declared default: `null`.

Used by `registry()`, `setRegistry()`. These operations describe how the state is initialized, read, or changed.

### `$resolver`

```php
private static ?MimeResolver   $resolver = null;
```

Declared default: `null`.

Used by `resolver()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `make()`

Runs the make operation.

```php
public static function make(int $status = 200, string $message = 'OK'): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $status = 200` | See signature for accepted type and optional default. |
| `string $message = 'OK'` | See signature for accepted type and optional default. |

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$instance = new static();
        $instance->statusCode    = $status;
        $instance->statusMessage = $message;
        return $instance;
```

</details>

### `status()`

Runs the status operation. Updates `$this->statusCode`. Returns this instance for chaining on the successful path.

```php
public function status(int $code): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $code` | See signature for accepted type and optional default. |

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->statusCode = $code;
        return $this;
```

</details>

### `message()`

Runs the message operation. Updates `$this->statusMessage`. Returns this instance for chaining on the successful path.

```php
public function message(string $message): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $message` | See signature for accepted type and optional default. |

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->statusMessage = $message;
        return $this;
```

</details>

### `header()`

Runs the header operation. Updates `$this->headers[$name]`. Returns this instance for chaining on the successful path.

```php
public function header(string $name, string $value): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $value` | See signature for accepted type and optional default. |

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->headers[$name] = $value;
        return $this;
```

</details>

### `data()`

Set structured data payload (array). Updates `$this->payload`. Returns this instance for chaining on the successful path.

```php
public function data(array $data): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->payload = $data;
        return $this;
```

</details>

### `file()`

Set a file path as the payload; auto-resolves MIME from extension. Updates `$this->payload`. Returns this instance for chaining on the successful path.

```php
public function file(string $path): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->payload = $path;
        return $this;
```

</details>

### `{closure}()`

Force a specific MIME type, overriding auto-resolution. Updates `$this->forcedMime`. Returns this instance for chaining on the successful path.

```php
public function as(string $mimeType): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $mimeType` | See signature for accepted type and optional default. |

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->forcedMime = $mimeType;
        return $this;
```

</details>

### `asJson()`

Returns `$this->as('application/json')`.

```php
public function asJson(): static
```

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->as('application/json');
```

</details>

### `asHtml()`

Returns `$this->as('text/html')`.

```php
public function asHtml(): static
```

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->as('text/html');
```

</details>

### `asXml()`

Returns `$this->as('application/xml')`.

```php
public function asXml(): static
```

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->as('application/xml');
```

</details>

### `asCss()`

Returns `$this->as('text/css')`.

```php
public function asCss(): static
```

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->as('text/css');
```

</details>

### `asJs()`

Returns `$this->as('application/javascript')`.

```php
public function asJs(): static
```

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->as('application/javascript');
```

</details>

### `asText()`

Returns `$this->as('text/plain')`.

```php
public function asText(): static
```

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->as('text/plain');
```

</details>

### `asPdf()`

Returns `$this->as('application/pdf')`.

```php
public function asPdf(): static
```

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->as('application/pdf');
```

</details>

### `asFile()`

Returns `$this->as('application/octet-stream')`.

```php
public function asFile(): static
```

Return contract: `static`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->as('application/octet-stream');
```

</details>

### `redirect()`

Runs the redirect operation.

```php
public function redirect(string $url, int $statusCode = 302): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $url` | See signature for accepted type and optional default. |
| `int $statusCode = 302` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: HTTP headers/status, process termination.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
http_response_code($statusCode);
        header("Location: $url");
        exit;
```

</details>

### `send()`

Resolve the correct sender and emit the response.
 Resolution order: 1. Explicitly forced MIME via ->as() / ->asJson() / … 2. MIME inferred from the file extension (when ->file() was used). 3. MIME inferred from the HTTP Accept request header. 4. Default fallback: application/json. Uses `resolveMime()`.

```php
public function send(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$mime   = $this->resolveMime();
        $sender = static::registry()->resolve($mime);

        // Wrap plain arrays in a standard envelope when using JSON and no file.
        $payload = $this->payload;
        if (is_array($payload) && $mime === 'application/json') {
            $payload = [
                'status'  => $this->statusCode,
                'message' => $this->statusMessage,
                'data'    => $payload,
            ];
        }

        $sender->send($payload, $this->statusCode, $this->headers);
```

</details>

### `resolveMime()`

Runs the resolveMime operation.

```php
private function resolveMime(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// 1. Explicit override.
        if ($this->forcedMime !== null) {
            return $this->forcedMime;
        }

        // 2. File extension.
        if (is_string($this->payload) && $this->payload !== '') {
            $resolved = static::resolver()->fromPath($this->payload);
            if ($resolved !== null) {
                return $resolved;
            }
        }

        // 3. HTTP Accept header.
        $accept = $_SERVER['HTTP_ACCEPT'] ?? '';
        if ($accept !== '') {
            $resolved = static::resolver()->fromAccept($accept);
            if ($resolved !== null && static::registry()->has($resolved)) {
                return $resolved;
            }
        }

        // 4. Default.
        return 'application/json';
```

</details>

### `registry()`

Runs the registry operation.

```php
private static function registry(): SenderRegistry
```

Return contract: `SenderRegistry`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (static::$registry === null) {
            static::$registry = new SenderRegistry();
            static::$registry->register(new JsonSender());
            static::$registry->register(new HtmlSender());
            static::$registry->register(new CssSender());
            static::$registry->register(new JsSender());
            static::$registry->register(new XmlSender());
            static::$registry->register(new TextSender());
            static::$registry->register(new ImageSender());
            static::$registry->register(new VideoSender());
            static::$registry->register(new AudioSender());
            static::$registry->register(new PdfSender());
            static::$registry->register(new BinarySender());
        }
        return static::$registry;
```

</details>

### `resolver()`

Runs the resolver operation.

```php
private static function resolver(): MimeResolver
```

Return contract: `MimeResolver`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (static::$resolver === null) {
            static::$resolver = new MimeResolver();
        }
        return static::$resolver;
```

</details>

### `setRegistry()`

Swap the registry at runtime (useful for testing or custom senders).

```php
public static function setRegistry(SenderRegistry $registry): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `SenderRegistry $registry` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
static::$registry = $registry;
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace response;

use response\interface\ResponseInterface;
use response\interface\SenderInterface;
use response\registry\SenderRegistry;
use response\resolvers\MimeResolver;
use response\senders\{
    AudioSender,
    BinarySender,
    CssSender,
    HtmlSender,
    ImageSender,
    JsSender,
    JsonSender,
    PdfSender,
    TextSender,
    VideoSender,
    XmlSender
};

return \response\Response::make(200)
    ->data(['greeting' => 'Hello Ada'])
    ->asJson(); // bootstrap sends the returned response
```

For a complete feature workflow, see [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
