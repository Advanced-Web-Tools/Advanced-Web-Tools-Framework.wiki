# event\interfaces\IEvent

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Events-and-Context) · [Developer guide](Developer-Guide-Events-and-Objects)

Source: [awt_src/classes/event/interfaces/IEvent.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/event/interfaces/IEvent.php) · Snapshot `8411f4287706`.

The request-wide event dispatcher calls listeners synchronously in registration order and collects their arrays. Listener exceptions propagate.

## IEvent

### Declaration and architectural role

```php
interface IEvent
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Interface IEvent

The IEvent interface defines the structure for event objects within
the event-driven architecture. It specifies the methods that any
event class must implement to be used with the event system.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [getName](#method-getname) | `public function getName(): string` |
| [bundle](#method-bundle) | `public function bundle(): array` |

<a id="method-getname"></a>

### `getName`

[Source line 22](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/event/interfaces/IEvent.php#L22)

```php
public function getName(): string;
```


Retrieves the name of the event.

This method returns the unique name of the event, which can be used
to identify the event when it is dispatched or listened to.

@return string The name of the event.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.

<a id="method-bundle"></a>

### `bundle`

[Source line 33](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/event/interfaces/IEvent.php#L33)

```php
public function bundle(): array;
```


Returns an array of event data.

This method returns an associative array containing any relevant
data associated with the event. This data can be used by listeners
to process the event accordingly.

@return array An array of event-related data.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
