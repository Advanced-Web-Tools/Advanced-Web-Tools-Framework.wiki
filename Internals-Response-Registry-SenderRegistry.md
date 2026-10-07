# response\registry\SenderRegistry

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Responses) · [Developer guide](Developer-Guide-Responses-and-Errors)

Source: [awt_src/classes/response/registry/SenderRegistry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/registry/SenderRegistry.php) · Snapshot `8411f4287706`.

Response builds status, headers and data/file payloads, chooses a MIME sender, and emits HTTP output. JSON arrays are wrapped in a status/message/data envelope.

## Imports and dependencies

```php
use response\interface\SenderInterface;
```


## SenderRegistry

### Declaration and architectural role

```php
class SenderRegistry
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Open/Closed: add new types by registering a new SenderInterface.
No existing class needs modification.

### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $map | `private array $map = [];` | @var array<string, SenderInterface> mime → sender |

### Method index

| Method | Signature |
| --- | --- |
| [register](#method-register) | `public function register(SenderInterface $sender): void` |
| [resolve](#method-resolve) | `public function resolve(string $mime): SenderInterface` |
| [has](#method-has) | `public function has(string $mime): bool` |

<a id="method-register"></a>

### `register`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/registry/SenderRegistry.php#L16)

```php
public function register(SenderInterface $sender): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$sender` | `SenderInterface $sender` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->map[strtolower($mime)]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function register(SenderInterface $sender): void
    {
        foreach ($sender->supportedMimes() as $mime) {
            $this->map[strtolower($mime)] = $sender;
        }
    }
```


</details>

<a id="method-resolve"></a>

### `resolve`

[Source line 26](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/registry/SenderRegistry.php#L26)

```php
public function resolve(string $mime): SenderInterface
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$mime` | `string $mime` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


@throws \RuntimeException when no sender handles the given MIME.

Return expressions (including local callbacks): `$this->map[$key]`; `$sender`.

Explicit exceptions: `\RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @throws \RuntimeException when no sender handles the given MIME.
     */
    public function resolve(string $mime): SenderInterface
    {
        $key = strtolower(strtok($mime, ';')); // strip parameters like "; charset=utf-8"

        if (isset($this->map[$key])) {
            return $this->map[$key];
        }

        // Partial match on type group (e.g. "image/*").
        [$group] = explode('/', $key);
        foreach ($this->map as $registeredMime => $sender) {
            if (str_starts_with($registeredMime, $group . '/')) {
                return $sender;
            }
        }

        throw new \RuntimeException("No sender registered for MIME type '$mime'.");
    }
```


</details>

<a id="method-has"></a>

### `has`

[Source line 45](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/registry/SenderRegistry.php#L45)

```php
public function has(string $mime): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$mime` | `string $mime` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `true`; `false`.

Failure handling catches `\RuntimeException`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function has(string $mime): bool
    {
        try {
            $this->resolve($mime);
            return true;
        } catch (\RuntimeException) {
            return false;
        }
    }
```


</details>

## Related types

- [response\interface\SenderInterface](Internals-Response-Interface-SenderInterface)
