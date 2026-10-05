# `response\registry\SenderRegistry`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Maps MIME types to sender implementations and resolves a sender for the response facade.

## How it works

Response resolves a MIME type, then delegates delivery to a registry sender. Forced MIME wins over file-extension resolution and Accept negotiation. JSON array data gains a status/message/data envelope. File and media senders emit headers and bytes.

## Declaration and source

Source: [awt_src/classes/response/registry/SenderRegistry.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/response/registry/SenderRegistry.php) (declaration near line 11).

```php
class SenderRegistry
```

Related contracts and collaborators (including the parent reference where available):

- [`response\interface\SenderInterface`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Interface-SenderInterface)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$map`

```php
private array $map = [];
```

Declared default: `[]`.

Source annotation: `array<string, SenderInterface> mime → sender`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `register()`

Runs the register operation. Updates `$this->map[strtolower($mime)]`.

```php
public function register(SenderInterface $sender): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `SenderInterface $sender` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($sender->supportedMimes() as $mime) {
            $this->map[strtolower($mime)] = $sender;
        }
```

</details>

### `resolve()`

Runs the resolve operation.

```php
public function resolve(string $mime): SenderInterface
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $mime` | See signature for accepted type and optional default. |

Return contract: `SenderInterface`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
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
```

</details>

### `has()`

Runs the has operation. Uses `resolve()`.

```php
public function has(string $mime): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $mime` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
try {
            $this->resolve($mime);
            return true;
        } catch (\RuntimeException) {
            return false;
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace response\registry;

use response\interface\SenderInterface;

// Integration helper: caller supplies the initialized component and inputs.
function useSenderRegistry(\response\registry\SenderRegistry $component, SenderInterface $sender): void
{
    $component->register($sender);
}
```

For a complete feature workflow, see [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
