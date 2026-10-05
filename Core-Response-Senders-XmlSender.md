# `response\senders\XmlSender`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Provides XmlSender operations within http responses. The declarations and implementation notes below describe the current behavior.

## How it works

Response resolves a MIME type, then delegates delivery to a registry sender. Forced MIME wins over file-extension resolution and Accept negotiation. JSON array data gains a status/message/data envelope. File and media senders emit headers and bytes.

## Declaration and source

Source: [awt_src/classes/response/senders/XmlSender.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/response/senders/XmlSender.php) (declaration near line 5).

```php
class XmlSender extends AbstractSender
```

Related contracts and collaborators (including the parent reference where available):

- [`response\senders\AbstractSender`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Senders-AbstractSender)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

No properties, constants, or enum cases are declared directly.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `supportedMimes()`

Returns `['application/xml', 'text/xml']`.

```php
public function supportedMimes(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ['application/xml', 'text/xml'];
```

</details>

### `send()`

$payload may be: - string path to an .xml file - string raw XML - array  → auto-converted to XML Uses `emitStatus()`, `emitContentType()`, `emitHeaders()`, `arrayToXml()`, `streamFile()`.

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

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->emitStatus($status);
        $this->emitContentType('application/xml; charset=UTF-8');
        $this->emitHeaders($headers);

        if (is_array($payload)) {
            echo $this->arrayToXml($payload);
        } elseif (is_string($payload) && file_exists($payload)) {
            $this->streamFile($payload);
        } else {
            echo (string) $payload;
        }
```

</details>

### `arrayToXml()`

Runs the arrayToXml operation. Uses `buildXml()`.

```php
private function arrayToXml(array $data, string $rootElement = 'response'): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $data` | See signature for accepted type and optional default. |
| `string $rootElement = 'response'` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$xml = new \SimpleXMLElement("<?xml version=\"1.0\" encoding=\"UTF-8\"?><$rootElement/>");
        $this->buildXml($xml, $data);
        $dom = dom_import_simplexml($xml)->ownerDocument;
        $dom->formatOutput = true;
        return $dom->saveXML();
```

</details>

### `buildXml()`

Runs the buildXml operation. Uses `buildXml()`.

```php
private function buildXml(\SimpleXMLElement $xml, array $data): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `\SimpleXMLElement $xml` | See signature for accepted type and optional default. |
| `array $data` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($data as $key => $value) {
            $tag = is_numeric($key) ? 'item' : $key;
            if (is_array($value)) {
                $child = $xml->addChild($tag);
                $this->buildXml($child, $value);
            } else {
                $xml->addChild($tag, htmlspecialchars((string) $value, ENT_XML1));
            }
        }
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace response\senders;

// Integration helper: caller supplies the initialized component and inputs.
function useXmlSender(\response\senders\XmlSender $component): void
{
    $component->supportedMimes();
}
```

For a complete feature workflow, see [HTTP responses guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
