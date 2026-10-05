# `response\interface\SenderInterface`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Defines the SenderInterface contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Response resolves a MIME type, then delegates delivery to a registry sender. Forced MIME wins over file-extension resolution and Accept negotiation. JSON array data gains a status/message/data envelope. File and media senders emit headers and bytes.

## Declaration and source

Source: [awt_src/classes/response/interface/SenderInterface.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/response/interface/SenderInterface.php) (declaration near line 5).

```php
interface SenderInterface
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `send()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function send(mixed $payload, int $status, array $headers): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `mixed $payload` | Raw data, file path, or structured array. |
| `int $status` | HTTP status code. |
| `array $headers` | Extra headers to emit before sending body. |

Return contract: `void`.

### `supportedMimes()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function supportedMimes(): array
```

Return contract: `array`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace response\interface;

// Integration helper: caller supplies the initialized component and inputs.
function useSenderInterface(\response\interface\SenderInterface $component, mixed $payload, int $status, array $headers): void
{
    $component->send($payload, $status, $headers);
}
```

For a complete feature workflow, see [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
