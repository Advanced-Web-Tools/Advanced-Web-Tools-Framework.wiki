# context\events\GetContextEvent

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Events-and-Context) · [Developer guide](Developer-Guide-Events-and-Objects)

Source: [awt_src/classes/context/events/GetContextEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/context/events/GetContextEvent.php) · Snapshot `8411f4287706`.

Context carries the current package root, name and ID. Context events let consumers request or replace that information through the dispatcher.

## Imports and dependencies

```php
use context\Context;
use event\interfaces\IEvent;
```


## GetContextEvent

### Declaration and architectural role

```php
final class GetContextEvent implements IEvent
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $context | `private Context $context;` | Used by `getContext()`, `setContext()`. |

### Method index

| Method | Signature |
| --- | --- |
| [getContext](#method-getcontext) | `public function getContext(): Context` |
| [setContext](#method-setcontext) | `public function setContext(Context $context): void` |
| [getName](#method-getname) | `public function getName(): string` |
| [bundle](#method-bundle) | `public function bundle(): array` |

<a id="method-getcontext"></a>

### `getContext`

[Source line 11](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/context/events/GetContextEvent.php#L11)

```php
public function getContext(): Context
```


Return expressions (including local callbacks): `$this->context`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getContext(): Context
    {
        return $this->context;
    }
```


</details>

<a id="method-setcontext"></a>

### `setContext`

[Source line 16](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/context/events/GetContextEvent.php#L16)

```php
public function setContext(Context $context): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$context` | `Context $context` | Package context object or package name according to the declared type. |


State writes: `$this->context`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function setContext(Context $context): void
    {
        $this->context = $context;
    }
```


</details>

<a id="method-getname"></a>

### `getName`

[Source line 21](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/context/events/GetContextEvent.php#L21)

```php
public function getName(): string
```


Return expressions (including local callbacks): `'context.get'`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function getName(): string
    {
        return 'context.get';
    }
```


</details>

<a id="method-bundle"></a>

### `bundle`

[Source line 26](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/context/events/GetContextEvent.php#L26)

```php
public function bundle(): array
```


Return expressions (including local callbacks): `["context" => $this]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function bundle(): array
    {
        return ["context" => $this];
    }
```


</details>

## Related types

- [context\Context](Internals-Context-Context)

- [event\interfaces\IEvent](Internals-Event-Interfaces-IEvent)
