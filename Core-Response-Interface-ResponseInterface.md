# `response\interface\ResponseInterface`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Defines the ResponseInterface contract for interchangeable implementations. Its methods specify the required operations and PHP type constraints.

## How it works

Response resolves a MIME type, then delegates delivery to a registry sender. Forced MIME wins over file-extension resolution and Accept negotiation. JSON array data gains a status/message/data envelope. File and media senders emit headers and bytes.

## Declaration and source

Source: [awt_src/classes/response/interface/ResponseInterface.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/response/interface/ResponseInterface.php) (declaration near line 5).

```php
interface ResponseInterface
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `status()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function status(int $code): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $code` | See signature for accepted type and optional default. |

Return contract: `static`.

### `message()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function message(string $message): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $message` | See signature for accepted type and optional default. |

Return contract: `static`.

### `header()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function header(string $name, string $value): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `string $value` | See signature for accepted type and optional default. |

Return contract: `static`.

### `data()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function data(array $data): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `static`.

### `file()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function file(string $path): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `static`.

### `{closure}()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function as(string $mimeType): static
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $mimeType` | See signature for accepted type and optional default. |

Return contract: `static`.

### `send()`

Contract declaration: the implementation must supply this operation with the parameter and return types shown below.

```php
public function send(): void
```

Return contract: `void`.

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace response\interface;

// Integration helper: caller supplies the initialized component and inputs.
function useResponseInterface(\response\interface\ResponseInterface $component, int $code): void
{
    $component->status($code);
}
```

For a complete feature workflow, see [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
