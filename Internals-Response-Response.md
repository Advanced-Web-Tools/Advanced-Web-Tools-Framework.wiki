# response\Response

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Responses) · [Developer guide](Developer-Guide-Responses-and-Errors)

Source: [awt_src/classes/response/Response.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php) · Snapshot `8411f4287706`.

Response builds status, headers and data/file payloads, chooses a MIME sender, and emits HTTP output. JSON arrays are wrapped in a status/message/data envelope.

## Imports and dependencies

```php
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
```


## Response

### Declaration and architectural role

```php
class Response implements ResponseInterface
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Fluent HTTP Response Facade.

Instantiate via the static factory or new directly.

Examples
────────

// Auto-resolve sender from the request's Accept header:
Response::make(200)->data(['users' => []])->send();

// Explicit type helpers:
Response::make(200)->data(['ok' => true])->asJson()->send();
Response::make(200)->file('/var/www/clip.mp4')->send();
Response::make(201)->data(['id' => 42])->asXml()->send();

// Custom header + redirect:
Response::make(302)->header('Location', '/home')->send();
Response::make()->redirect('/login');

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $statusCode | `private int $statusCode = 200;` | Used by `make()`, `status()`, `send()`. |
| $statusMessage | `private string $statusMessage = 'OK';` | Used by `make()`, `message()`, `send()`. |
| $headers | `private array $headers = [];` | Used by `header()`, `send()`. |
| $payload | `private mixed $payload = null;` | Used by `data()`, `file()`, `send()`, `resolveMime()`. |
| $forcedMime | `private ?string $forcedMime = null;` | Used by `as()`, `resolveMime()`. |
| $registry | `private static ?SenderRegistry $registry = null;` | Used by `registry()`, `setRegistry()`. |
| $resolver | `private static ?MimeResolver $resolver = null;` | Used by `resolver()`. |

### Method index

| Method | Signature |
| --- | --- |
| [make](#method-make) | `public static function make(int $status = 200, string $message = 'OK'): static` |
| [status](#method-status) | `public function status(int $code): static` |
| [message](#method-message) | `public function message(string $message): static` |
| [header](#method-header) | `public function header(string $name, string $value): static` |
| [data](#method-data) | `public function data(array $data): static` |
| [file](#method-file) | `public function file(string $path): static` |
| [as](#method-as) | `public function as(string $mimeType): static` |
| [asJson](#method-asjson) | `public function asJson(): static` |
| [asHtml](#method-ashtml) | `public function asHtml(): static` |
| [asXml](#method-asxml) | `public function asXml(): static` |
| [asCss](#method-ascss) | `public function asCss(): static` |
| [asJs](#method-asjs) | `public function asJs(): static` |
| [asText](#method-astext) | `public function asText(): static` |
| [asPdf](#method-aspdf) | `public function asPdf(): static` |
| [asFile](#method-asfile) | `public function asFile(): static` |
| [redirect](#method-redirect) | `public function redirect(string $url, int $statusCode = 302): void` |
| [send](#method-send) | `public function send(): void` |
| [resolveMime](#method-resolvemime) | `private function resolveMime(): string` |
| [registry](#method-registry) | `private static function registry(): SenderRegistry` |
| [resolver](#method-resolver) | `private static function resolver(): MimeResolver` |
| [setRegistry](#method-setregistry) | `public static function setRegistry(SenderRegistry $registry): void` |

<a id="method-make"></a>

### `make`

[Source line 60](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L60)

```php
public static function make(int $status = 200, string $message = 'OK'): static
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$status` | `int $status = 200` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$message` | `string $message = 'OK'` | Response or exception message text. |


Return expressions (including local callbacks): `$instance`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// ── Factory ───────────────────────────────────────────────────────────────

    public static function make(int $status = 200, string $message = 'OK'): static
    {
        $instance = new static();
        $instance->statusCode    = $status;
        $instance->statusMessage = $message;
        return $instance;
    }
```


</details>

<a id="method-status"></a>

### `status`

[Source line 70](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L70)

```php
public function status(int $code): static
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$code` | `int $code` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->statusCode`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// ── Chainable builder methods ─────────────────────────────────────────────

    public function status(int $code): static
    {
        $this->statusCode = $code;
        return $this;
    }
```


</details>

<a id="method-message"></a>

### `message`

[Source line 76](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L76)

```php
public function message(string $message): static
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$message` | `string $message` | Response or exception message text. |


State writes: `$this->statusMessage`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function message(string $message): static
    {
        $this->statusMessage = $message;
        return $this;
    }
```


</details>

<a id="method-header"></a>

### `header`

[Source line 82](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L82)

```php
public function header(string $name, string $value): static
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$name` | `string $name` | Named key/label selected by this API; its exact scope is shown by the implementation trace. |
| `$value` | `string $value` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->headers[$name]`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function header(string $name, string $value): static
    {
        $this->headers[$name] = $value;
        return $this;
    }
```


</details>

<a id="method-data"></a>

### `data`

[Source line 89](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L89)

```php
public function data(array $data): static
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Set structured data payload (array).

State writes: `$this->payload`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Set structured data payload (array). */
    public function data(array $data): static
    {
        $this->payload = $data;
        return $this;
    }
```


</details>

<a id="method-file"></a>

### `file`

[Source line 96](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L96)

```php
public function file(string $path): static
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Set a file path as the payload; auto-resolves MIME from extension.

State writes: `$this->payload`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Set a file path as the payload; auto-resolves MIME from extension. */
    public function file(string $path): static
    {
        $this->payload = $path;
        return $this;
    }
```


</details>

<a id="method-as"></a>

### `as`

[Source line 103](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L103)

```php
public function as(string $mimeType): static
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$mimeType` | `string $mimeType` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Force a specific MIME type, overriding auto-resolution.

State writes: `$this->forcedMime`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Force a specific MIME type, overriding auto-resolution. */
    public function as(string $mimeType): static
    {
        $this->forcedMime = $mimeType;
        return $this;
    }
```


</details>

<a id="method-asjson"></a>

### `asJson`

[Source line 111](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L111)

```php
public function asJson(): static
```


Return expressions (including local callbacks): `$this->as('application/json')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// ── Convenience type aliases (readable & IDE-friendly) ────────────────────

    public function asJson(): static  { return $this->as('application/json'); }
```


</details>

<a id="method-ashtml"></a>

### `asHtml`

[Source line 112](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L112)

```php
public function asHtml(): static
```


Return expressions (including local callbacks): `$this->as('text/html')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function asHtml(): static  { return $this->as('text/html'); }
```


</details>

<a id="method-asxml"></a>

### `asXml`

[Source line 113](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L113)

```php
public function asXml(): static
```


Return expressions (including local callbacks): `$this->as('application/xml')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function asXml(): static   { return $this->as('application/xml'); }
```


</details>

<a id="method-ascss"></a>

### `asCss`

[Source line 114](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L114)

```php
public function asCss(): static
```


Return expressions (including local callbacks): `$this->as('text/css')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function asCss(): static   { return $this->as('text/css'); }
```


</details>

<a id="method-asjs"></a>

### `asJs`

[Source line 115](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L115)

```php
public function asJs(): static
```


Return expressions (including local callbacks): `$this->as('application/javascript')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function asJs(): static    { return $this->as('application/javascript'); }
```


</details>

<a id="method-astext"></a>

### `asText`

[Source line 116](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L116)

```php
public function asText(): static
```


Return expressions (including local callbacks): `$this->as('text/plain')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function asText(): static  { return $this->as('text/plain'); }
```


</details>

<a id="method-aspdf"></a>

### `asPdf`

[Source line 117](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L117)

```php
public function asPdf(): static
```


Return expressions (including local callbacks): `$this->as('application/pdf')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function asPdf(): static   { return $this->as('application/pdf'); }
```


</details>

<a id="method-asfile"></a>

### `asFile`

[Source line 118](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L118)

```php
public function asFile(): static
```


Return expressions (including local callbacks): `$this->as('application/octet-stream')`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function asFile(): static  { return $this->as('application/octet-stream'); }
```


</details>

<a id="method-redirect"></a>

### `redirect`

[Source line 122](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L122)

```php
public function redirect(string $url, int $statusCode = 302): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$url` | `string $url` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$statusCode` | `int $statusCode = 302` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


External effects include `http_response_code`, `header`, `exit`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// ── Redirect shortcut ─────────────────────────────────────────────────────

    public function redirect(string $url, int $statusCode = 302): void
    {
        http_response_code($statusCode);
        header("Location: $url");
        exit;
    }
```


</details>

<a id="method-send"></a>

### `send`

[Source line 140](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L140)

```php
public function send(): void
```


Resolve the correct sender and emit the response.

Resolution order:
 1. Explicitly forced MIME via ->as() / ->asJson() / …
 2. MIME inferred from the file extension (when ->file() was used).
 3. MIME inferred from the HTTP Accept request header.
 4. Default fallback: application/json.

Delegates to `resolveMime()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// ── Core send ─────────────────────────────────────────────────────────────

    /**
     * Resolve the correct sender and emit the response.
     *
     * Resolution order:
     *  1. Explicitly forced MIME via ->as() / ->asJson() / …
     *  2. MIME inferred from the file extension (when ->file() was used).
     *  3. MIME inferred from the HTTP Accept request header.
     *  4. Default fallback: application/json.
     */
    public function send(): void
    {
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
    }
```


</details>

<a id="method-resolvemime"></a>

### `resolveMime`

[Source line 160](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L160)

```php
private function resolveMime(): string
```


Return expressions (including local callbacks): `$this->forcedMime`; `$resolved`; `'application/json'`.

External effects include `header`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// ── Private: MIME resolution ──────────────────────────────────────────────

    private function resolveMime(): string
    {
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
    }
```


</details>

<a id="method-registry"></a>

### `registry`

[Source line 190](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L190)

```php
private static function registry(): SenderRegistry
```


State writes: `static::$registry`.

Return expressions (including local callbacks): `static::$registry`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
// ── Private: lazy singleton infrastructure ────────────────────────────────

    private static function registry(): SenderRegistry
    {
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
    }
```


</details>

<a id="method-resolver"></a>

### `resolver`

[Source line 209](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L209)

```php
private static function resolver(): MimeResolver
```


State writes: `static::$resolver`.

Return expressions (including local callbacks): `static::$resolver`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private static function resolver(): MimeResolver
    {
        if (static::$resolver === null) {
            static::$resolver = new MimeResolver();
        }
        return static::$resolver;
    }
```


</details>

<a id="method-setregistry"></a>

### `setRegistry`

[Source line 220](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/Response.php#L220)

```php
public static function setRegistry(SenderRegistry $registry): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$registry` | `SenderRegistry $registry` | Registration or lookup collaborator. |


Swap the registry at runtime (useful for testing or custom senders).

State writes: `static::$registry`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Swap the registry at runtime (useful for testing or custom senders).
     */
    public static function setRegistry(SenderRegistry $registry): void
    {
        static::$registry = $registry;
    }
```


</details>

## Related types

- [response\interface\ResponseInterface](Internals-Response-Interface-ResponseInterface)

- [response\interface\SenderInterface](Internals-Response-Interface-SenderInterface)

- [response\registry\SenderRegistry](Internals-Response-Registry-SenderRegistry)

- [response\resolvers\MimeResolver](Internals-Response-Resolvers-MimeResolver)
