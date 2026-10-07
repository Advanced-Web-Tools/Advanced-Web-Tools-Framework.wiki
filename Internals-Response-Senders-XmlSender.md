# response\senders\XmlSender

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Responses) · [Developer guide](Developer-Guide-Responses-and-Errors)

Source: [awt_src/classes/response/senders/XmlSender.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/senders/XmlSender.php) · Snapshot `8411f4287706`.

Response builds status, headers and data/file payloads, chooses a MIME sender, and emits HTTP output. JSON arrays are wrapped in a status/message/data envelope.

## XmlSender

### Declaration and architectural role

```php
class XmlSender extends AbstractSender
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [supportedMimes](#method-supportedmimes) | `public function supportedMimes(): array` |
| [send](#method-send) | `public function send(mixed $payload, int $status, array $headers): void` |
| [arrayToXml](#method-arraytoxml) | `private function arrayToXml(array $data, string $rootElement = 'response'): string` |
| [buildXml](#method-buildxml) | `private function buildXml(\SimpleXMLElement $xml, array $data): void` |

<a id="method-supportedmimes"></a>

### `supportedMimes`

[Source line 7](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/senders/XmlSender.php#L7)

```php
public function supportedMimes(): array
```


Return expressions (including local callbacks): `['application/xml', 'text/xml']`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function supportedMimes(): array
    {
        return ['application/xml', 'text/xml'];
    }
```


</details>

<a id="method-send"></a>

### `send`

[Source line 18](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/senders/XmlSender.php#L18)

```php
public function send(mixed $payload, int $status, array $headers): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$payload` | `mixed $payload` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$status` | `int $status` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$headers` | `array $headers` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


$payload may be:
 - string path to an .xml file
 - string raw XML
 - array  → auto-converted to XML

Delegates to `emitStatus()`, `emitContentType()`, `emitHeaders()`, `arrayToXml()`, `streamFile()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * $payload may be:
     *  - string path to an .xml file
     *  - string raw XML
     *  - array  → auto-converted to XML
     */
    public function send(mixed $payload, int $status, array $headers): void
    {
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
    }
```


</details>

<a id="method-arraytoxml"></a>

### `arrayToXml`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/senders/XmlSender.php#L33)

```php
private function arrayToXml(array $data, string $rootElement = 'response'): string
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |
| `$rootElement` | `string $rootElement = 'response'` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Return expressions (including local callbacks): `$dom->saveXML()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function arrayToXml(array $data, string $rootElement = 'response'): string
    {
        $xml = new \SimpleXMLElement("<?xml version=\"1.0\" encoding=\"UTF-8\"?><$rootElement/>");
        $this->buildXml($xml, $data);
        $dom = dom_import_simplexml($xml)->ownerDocument;
        $dom->formatOutput = true;
        return $dom->saveXML();
    }
```


</details>

<a id="method-buildxml"></a>

### `buildXml`

[Source line 42](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/response/senders/XmlSender.php#L42)

```php
private function buildXml(\SimpleXMLElement $xml, array $data): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$xml` | `\SimpleXMLElement $xml` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$data` | `array $data` | Input data array or payload; see allowed fields and validation guards below. |


Delegates to `buildXml()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function buildXml(\SimpleXMLElement $xml, array $data): void
    {
        foreach ($data as $key => $value) {
            $tag = is_numeric($key) ? 'item' : $key;
            if (is_array($value)) {
                $child = $xml->addChild($tag);
                $this->buildXml($child, $value);
            } else {
                $xml->addChild($tag, htmlspecialchars((string) $value, ENT_XML1));
            }
        }
    }
```


</details>

## Related types

- [response\senders\AbstractSender](Internals-Response-Senders-AbstractSender)
