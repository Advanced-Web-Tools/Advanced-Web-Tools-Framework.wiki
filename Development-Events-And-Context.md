# Events and context

Events allow components to collaborate through a named operation and payload. Context identifies the package currently executing and supplies its root path/name/ID to resource and exception workflows.

## Dispatch contract

An event implements IEvent with getName(): string and bundle(): array. A listener implements IEventListener with handle(IEvent): array. EventDispatcher keeps listeners keyed by event name, invokes them synchronously in registration order, and collects each result. There is no background queue. A thrown exception interrupts dispatch.

Payloads can also be mutable: context request listeners populate fields on the event. Callers should know whether they consume returned arrays or fields changed on the event. removeListeners removes all listeners for the name, not one selected listener.

## Active package context

RuntimeExecutor replaces context.get responders when activating a package and restores the caller’s context after dependency execution. Before main it updates the VFS context responder. Router adds its controller’s context responder and emits route.enter before the action. render.ready runs after view compilation and exposes the renderer for DOM manipulation.

Context constructor parameters are promoted public state. They are identity information, not a filesystem authorization decision. Public asset containment and storage middleware are checked separately.

Core references: [EventDispatcher](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-EventDispatcher), [IEvent](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEvent), [IEventListener](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Event-Interfaces-IEventListener), [Context](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Context), [GetContextEvent](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Context-Events-GetContextEvent).

## Example: feature event

```php
final class GreetingCreated implements \event\interfaces\IEvent
{
    public function __construct(public readonly string $name) {}
    public function getName(): string { return 'hello.created'; }
    public function bundle(): array { return ['name' => $this->name]; }
}

final class GreetingListener implements \event\interfaces\IEventListener
{
    public function handle(\event\interfaces\IEvent $event): array
    {
        return ['greeting' => 'Hello ' . $event->bundle()['name']];
    }
}

$dispatcher = new \event\EventDispatcher();
$dispatcher->addListener('hello.created', new GreetingListener());
$results = $dispatcher->dispatch(new GreetingCreated('Ada'));
// [['greeting' => 'Hello Ada']]
```
