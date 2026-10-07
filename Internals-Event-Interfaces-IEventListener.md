# event\interfaces\IEventListener

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Events-and-Context) · [Developer guide](Developer-Guide-Events-and-Objects)

Source: [awt_src/classes/event/interfaces/IEventListener.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/event/interfaces/IEventListener.php) · Snapshot `8411f4287706`.

The request-wide event dispatcher calls listeners synchronously in registration order and collects their arrays. Listener exceptions propagate.

## IEventListener

### Declaration and architectural role

```php
interface IEventListener
```


Source description (behavioral corrections are recorded in [Known discrepancies](Documentation-Discrepancies)):

Interface IEventListener

The IEventListener interface defines the contract for event listener classes
that handle specific events in the event-driven architecture. Any class
implementing this interface must provide an implementation for the
`handle` method to process incoming events.

### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [handle](#method-handle) | `public function handle(IEvent $event): array` |

<a id="method-handle"></a>

### `handle`

[Source line 26](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/event/interfaces/IEventListener.php#L26)

```php
public function handle(IEvent $event): array;
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$event` | `IEvent $event` | The event to handle. |


Handles the specified event.

This method is called when an event is dispatched. It receives an
instance of IEvent, allowing the listener to process the event
and perform any necessary actions based on the event data.

@param IEvent $event The event to handle.
@return array An array of results or responses from the event handling.

Contract only: implementations supply the behavior. Parameter and return types are enforced by PHP; caller and implementation constraints follow the subsystem overview.
