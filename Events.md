# Event System — Technical Reference

> **Applies to:** AWT Framework · Event-Driven Architecture · v1.0
> **Namespace(s):** `event`, `event\interfaces`
> **Last updated:** 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
   - 2.1 [Design Principles](#21-design-principles)
   - 2.2 [Class Hierarchy](#22-class-hierarchy)
   - 2.3 [Component Map](#23-component-map)
3. [Interfaces](#3-interfaces)
   - 3.1 [IEvent](#31-ievent)
   - 3.2 [IEventListener](#32-ieventlistener)
4. [Core Components](#4-core-components)
   - 4.1 [EventDispatcher](#41-eventdispatcher)
5. [Lifecycle](#5-lifecycle)
   - 5.1 [Phase 1: addListener()](#51-phase-1-addlistener)
   - 5.2 [Phase 2: dispatch()](#52-phase-2-dispatch)
   - 5.3 [Phase 3: handle()](#53-phase-3-handle)
   - 5.4 [Full Lifecycle Trace](#54-full-lifecycle-trace)
6. [Error Handling](#6-error-handling)
7. [Known Limitations](#7-known-limitations)
   - 7.1 [Architecture](#71-architecture)
   - 7.2 [Scalability](#72-scalability)
   - 7.3 [Testing](#73-testing)
   - 7.4 [Feature Gaps](#74-feature-gaps)
8. [Usage Guide](#8-usage-guide)
   - 8.1 [Wiring and Setup](#81-wiring-and-setup)
   - 8.2 [Registering a Listener](#82-registering-a-listener)
   - 8.3 [Dispatching an Event](#83-dispatching-an-event)
   - 8.4 [Removing Listeners](#84-removing-listeners)
9. [Glossary](#9-glossary)

---

## 1. Overview

The AWT Event System provides a lightweight, decoupled publish-subscribe mechanism for the AWT PHP framework. It allows any part of an application to broadcast named events and for one or more listener objects to react to those events without the broadcaster holding any direct dependency on the receivers. This decoupling is the primary problem the system solves: components can notify the rest of the application that something has happened without knowing or caring what, if anything, will respond.

The system is built around three collaborators. `EventDispatcher` acts as the central broker, maintaining a registry of listeners keyed by event name and routing dispatched events to every matching listener. The `IEvent` interface defines the contract that every event object must fulfil: a canonical name by which the dispatcher routes it, and a data bundle that listeners can inspect. The `IEventListener` interface defines the contract every listener must fulfil: a single `handle()` method that receives the event and returns a result array.

The core responsibilities of the system are:

- Registering listener objects against named event strings via `EventDispatcher::addListener()`.
- Routing a dispatched `IEvent` instance to every listener registered under its name via `EventDispatcher::dispatch()`.
- Collecting and returning the result arrays produced by each listener in dispatch order.
- Removing all listeners for a named event on demand via `EventDispatcher::removeListeners()`.
- Enforcing structural contracts on both events and listeners through the `IEvent` and `IEventListener` interfaces.

---

## 2. Architecture

### 2.1 Design Principles

| **Principle** | **How It Is Applied** |
|---|---|
| Single Responsibility | `EventDispatcher` exclusively manages listener registration and event routing. It never constructs events, interprets event data, or executes application logic. Event data packaging is the sole responsibility of `IEvent` implementors, and response logic is the sole responsibility of `IEventListener` implementors. |
| Open/Closed | The dispatcher is open for extension through new `IEvent` and `IEventListener` implementations without any modification to `EventDispatcher` itself. Adding a new event type or a new listener requires no changes to the dispatching infrastructure. |
| Liskov Substitution | `EventDispatcher::addListener()` and `EventDispatcher::dispatch()` accept `IEventListener` and `IEvent` by interface, respectively. Any conforming implementation can be substituted without altering the dispatcher's behaviour. |
| Interface Segregation | `IEvent` and `IEventListener` are kept as two separate, narrow interfaces. An event object is never forced to implement listener behaviour, and a listener is never forced to implement event-description behaviour. |
| Dependency Inversion | `EventDispatcher` depends on the `IEvent` and `IEventListener` abstractions, not on any concrete event or listener class. All concrete collaborators are injected at the call site. |

---

### 2.2 Class Hierarchy

```
event\interfaces
├── IEvent              (interface)
└── IEventListener      (interface)

event
└── EventDispatcher     (concrete class)
```

`EventDispatcher` uses both interfaces but does not extend or implement either of them. Concrete event classes and concrete listener classes belong to application code and are not defined in this subsystem.

---

### 2.3 Component Map

```
┌─────────────────────────────────────────────────────────────┐
│                     Calling Code                            │
└────────────┬───────────────────────┬────────────────────────┘
             │ addListener(name, L)  │ dispatch(event)
             ▼                       ▼
┌────────────────────────────────────────────────────────────┐
│                    EventDispatcher                         │
│  listeners: array  ──────────────────────────────────────  │
│  addListener() ──→ listeners[$eventName][] = $listener     │
│  dispatch()    ──→ $event->getName()                       │
│                    ──→ foreach listeners as $listener       │
│  removeListeners() ──→ unset(listeners[$eventName])        │
└──────────────────────────────┬─────────────────────────────┘
                               │ handle($event)
                               ▼
            ┌──────────────────────────────────┐
            │       IEventListener             │
            │  (concrete listener classes)     │
            │  handle(IEvent): array           │
            └──────────────┬───────────────────┘
                           │ $event->getName()
                           │ $event->bundle()
                           ▼
            ┌──────────────────────────────────┐
            │           IEvent                 │
            │  (concrete event classes)        │
            │  getName(): string               │
            │  bundle(): array                 │
            └──────────────────────────────────┘
```

---

## 3. Interfaces

### 3.1 `IEvent`

**File:** `IEvent.php`
**Namespace:** `event\interfaces`

`IEvent` defines the structural contract that every event object in the AWT system must satisfy. It does not carry any default implementation, state, or routing logic. Concrete event classes implement this interface to present a canonical name to the dispatcher and to package their associated data for consumption by listeners.

| **Method** | **Return Type** | **Contract** |
|---|---|---|
| `getName()` | `string` | Returns the unique string identifier of the event. The dispatcher uses this value as the key when looking up registered listeners. The value must be stable: the same event class must return the same string on every call. |
| `bundle()` | `array` | Returns an associative array of all data the event carries. Listeners call this method to access event payload. The shape of the array is defined by the concrete event class. Returning an empty array is valid when the event signals occurrence only, with no associated data. |

> Implementations of `getName()` should return a constant or a class-level string literal, not a value computed from mutable state. A listener registered under `"user.created"` will never be invoked if the event returns `"User.Created"` or a differently formatted variant.

---

### 3.2 `IEventListener`

**File:** `IEventListener.php`
**Namespace:** `event\interfaces`

`IEventListener` defines the single-method contract that every listener in the AWT system must satisfy. `EventDispatcher::dispatch()` calls `handle()` on every registered listener in insertion order. The interface imposes no constraint on what the listener does internally: it may write to a database, enqueue a job, update in-memory state, or produce a return value for the caller.

| **Method** | **Parameter** | **Return Type** | **Contract** |
|---|---|---|---|
| `handle()` | `IEvent $event` | `array` | Processes the given event and returns an array of results. The array may be empty. The dispatcher collects all returned arrays and surfaces them to the original caller of `dispatch()`. The listener must not suppress exceptions: any uncaught exception propagates up through `dispatch()` and halts processing of subsequent listeners. |

> A listener that intentionally produces no meaningful output must still return an array, even if empty (`return []`). Returning a non-array value violates the interface contract and causes a `TypeError` at the call site in `EventDispatcher::dispatch()`.

---

## 4. Core Components

### 4.1 `EventDispatcher`

**File:** `EventDispatcher.php`
**Namespace:** `event`

`EventDispatcher` maintains the listener registry and routes dispatched events to their registered handlers. It is the only stateful component in the system: its `$listeners` array grows as `addListener()` is called and shrinks as `removeListeners()` is called. It holds no application logic and never inspects event data beyond reading the event name for routing.

| **Property** | **Type** | **Description** |
|---|---|---|
| `$listeners` | `array` | Associative array keyed by event name string. Each value is a numerically indexed array of `IEventListener` instances registered for that event, in insertion order. Declared `public`; consumer code can read it directly to inspect the current registry, though mutating it directly bypasses encapsulation. |

| **Method** | **Signature** | **Behaviour** |
|---|---|---|
| `addListener()` | `addListener(string $eventName, IEventListener $listener): void` | Appends `$listener` to the array at `$listeners[$eventName]`. If no listeners have been registered for `$eventName` yet, PHP initialises the sub-array automatically on the first append. Calling this method with the same listener instance multiple times registers it multiple times; `dispatch()` calls it once per registration. |
| `dispatch()` | `dispatch(IEvent $event): array` | Calls `$event->getName()` to resolve the routing key, then iterates over `$listeners[$eventName]` in insertion order, calling `handle($event)` on each listener. Each return value is appended to a local `$result` array. Returns `$result` to the caller. If no listeners are registered for the event name, returns an empty array without error. |
| `removeListeners()` | `removeListeners(string $eventName): void` | Removes the entire listener sub-array for `$eventName` via `unset()`. If `$eventName` has no registered listeners, the method exits silently. It is not possible to remove a single listener from a named event using this method. |

Listener order within `$listeners[$eventName]` is strictly insertion order. The system provides no priority mechanism. If listener A must run before listener B, `addListener()` must be called for A before B.

If a listener's `handle()` method throws an exception, `dispatch()` does not catch it. The exception propagates to the caller of `dispatch()`, and any listeners that have not yet been called are skipped silently.

---

## 5. Lifecycle

### 5.1 Phase 1: `addListener()`

**Called by:** Application bootstrap code or a service container.
**State available:** `EventDispatcher` has been instantiated. `$listeners` is empty or partially populated from earlier calls.
**Expected action:** Register every `IEventListener` implementation against its target event name before any events are dispatched. A listener registered after `dispatch()` has already been called for its event name will not be invoked retroactively.
**Must NOT do:** Dispatch events during the registration phase. Registering the same listener instance twice for the same event name is permitted but causes it to be invoked twice per dispatch; avoid this unless intentional.

---

### 5.2 Phase 2: `dispatch()`

**Called by:** Any application code that raises an event, passing a concrete `IEvent` instance.
**State available:** All relevant listeners have been registered via `addListener()`.
**Expected action:** Construct a concrete `IEvent` object, pass it to `EventDispatcher::dispatch()`, and optionally consume the returned results array.
**Must NOT do:** Mutate `EventDispatcher::$listeners` from within a listener's `handle()` method while dispatch is in progress. Because `dispatch()` iterates over the listeners array with `foreach`, adding or removing listeners during iteration does not affect the current dispatch cycle but may produce unexpected state for future dispatches.

---

### 5.3 Phase 3: `handle()`

**Called by:** `EventDispatcher::dispatch()`, once per registered listener, in insertion order.
**State available:** The full `IEvent` instance, including `getName()` and `bundle()`.
**Expected action:** Inspect `$event->bundle()` to extract payload data, execute the listener's application logic, and return a result array. Returning an empty array is valid.
**Must NOT do:** Throw exceptions that are not meaningful to the original `dispatch()` caller. Any uncaught exception aborts the remaining listeners in the current dispatch cycle.

---

### 5.4 Full Lifecycle Trace

```
CallingCode::bootstrap()
  → EventDispatcher::addListener("user.created", $listenerA)   // registers listenerA
  → EventDispatcher::addListener("user.created", $listenerB)   // registers listenerB
  → EventDispatcher::addListener("order.placed", $listenerC)   // different event

CallingCode::raiseEvent()
  → EventDispatcher::dispatch($userCreatedEvent)
      → $userCreatedEvent->getName()                           // returns "user.created"
      → foreach listeners["user.created"] as $listener
          → $listenerA->handle($userCreatedEvent)
              → $userCreatedEvent->bundle()                    // listener reads payload
              ← return ["listenerA result"]
          → $listenerB->handle($userCreatedEvent)
              → $userCreatedEvent->bundle()                    // listener reads payload
              ← return ["listenerB result"]
      ← return [["listenerA result"], ["listenerB result"]]    // aggregated results

CallingCode::cleanup()
  → EventDispatcher::removeListeners("user.created")           // unsets both listenerA and listenerB
```

---

## 6. Error Handling

| **Scenario** | **Behaviour** | **Notes** |
|---|---|---|
| `dispatch()` called for an event name with no registered listeners | Returns an empty array silently. No exception, no warning. | This is intentional and valid. Callers that must guarantee at least one listener ran should check that `count($result) > 0` after dispatch. |
| A listener's `handle()` throws an uncaught exception | The exception propagates out of `dispatch()` to the original caller. All listeners that have not yet run are silently skipped. | Wrap `dispatch()` in a try/catch at the call site if partial execution must be detected or recovered from. Consider wrapping individual `handle()` calls in defensive listener wrappers if isolation is required. |
| `removeListeners()` called for an event name that has no listeners | Exits silently. No exception, no warning. | Safe to call unconditionally before re-registering a fresh set of listeners. |
| `addListener()` called with the same listener instance twice for the same event | Registers the listener twice. `dispatch()` calls `handle()` twice on that instance. | No de-duplication guard exists. Callers must track registration state themselves if duplicate calls are possible. |
| `handle()` returns a non-array value | A `TypeError` is raised by PHP's strict return-type enforcement. | `IEventListener::handle()` declares `array` as its return type. All implementations must honour this. |
| `$listeners` property mutated directly by external code | The registry changes immediately. No validation or normalisation is applied. | The property is declared `public`. Treat it as read-only from outside `EventDispatcher` to avoid corrupting dispatch state. |

---

## 7. Known Limitations

### 7.1 Architecture

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `$listeners` is `public` | External code can corrupt the registry by writing arbitrary values directly to the array, bypassing `addListener()` validation. | Change visibility to `private` or `protected` and add a `getListeners(string $eventName): array` accessor if read access is required. |
| No single-listener removal method | `removeListeners()` removes all listeners for an event at once. There is no way to deregister one specific listener while leaving others intact. | Add a `removeListener(string $eventName, IEventListener $listener): void` method that splices the target instance from the sub-array using `array_filter` or `array_search`. |
| Listener exceptions abort subsequent listeners | A throwing listener silently prevents all later listeners in the same event from running. The caller has no way to distinguish "all listeners ran" from "some listeners were skipped due to an exception". | Wrap each `handle()` call in a try/catch inside `dispatch()` and collect errors alongside results, or document that listeners must handle their own exceptions. |

---

### 7.2 Scalability

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| No asynchronous dispatch | All listeners execute synchronously in the same request cycle. A slow listener (e.g. one performing a network call) blocks subsequent listeners and the caller. | Introduce an async dispatch path that enqueues event payloads to a job queue. Listeners run as background workers rather than inline. |
| No event priority mechanism | Listener order is entirely determined by registration order. There is no way to declare that listener B must always run after listener A without controlling the bootstrap sequence. | Add an optional integer priority parameter to `addListener()` and sort `$listeners[$eventName]` by priority descending before dispatching. |
| All listeners run for every dispatch | There is no conditional filtering. A listener registered for `"order.placed"` runs for every `"order.placed"` event regardless of payload content. | Implement a `canHandle(IEvent $event): bool` method in `IEventListener` and check it in `dispatch()` before calling `handle()`. |

---

### 7.3 Testing

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| `$listeners` is public and untyped beyond array | Unit tests cannot verify the internal structure of the registry without relying on the public property, which ties tests to implementation details. | Expose a typed `getListeners()` method and test only through the public API (`addListener`, `dispatch`, `removeListeners`). |
| No event logging or observability hook | There is no way to trace which listeners were invoked, in what order, or what they returned, without modifying the dispatcher or the listeners themselves. | Add an optional `LoggerInterface` dependency to `EventDispatcher` and emit a log entry before and after each `handle()` call. |

---

### 7.4 Feature Gaps

| **Limitation** | **Impact** | **Notes** |
|---|---|---|
| No wildcard or pattern-based listener registration | A listener cannot subscribe to all events, to a namespace of events (`"user.*"`), or to events matching a regex. Each listener must be registered for each exact event name individually. | Add a `addWildcardListener(string $pattern, IEventListener $listener): void` method that matches against event names using `fnmatch()` or a regex during dispatch. |
| No event propagation control | Once dispatched, an event cannot be stopped mid-cycle. A listener cannot signal "I handled this; do not call the remaining listeners". | Add a `stopPropagation()` method to `IEvent` and a corresponding flag check in the `foreach` loop inside `dispatch()`. |
| `IEvent::bundle()` returns a plain untyped array | Listeners receive no type guarantees about payload shape. Accessing a missing key silently returns `null` in PHP unless the listener adds its own guards. | Define per-event typed value objects or data transfer objects instead of raw arrays, or enforce a schema validation step inside `bundle()` implementations. |

---

## 8. Usage Guide

### 8.1 Wiring and Setup

Instantiate `EventDispatcher` once per application lifecycle, typically in the service container or bootstrap file. Inject it into any class that needs to dispatch or register listeners.

```php
// file: bootstrap.php
require_once 'vendor/autoload.php';

use event\EventDispatcher;

$dispatcher = new EventDispatcher();
```

---

### 8.2 Registering a Listener

Implement `IEventListener` in a concrete class, then register it with `addListener()` before any events are dispatched.

```php
// file: listeners/UserCreatedListener.php
namespace app\listeners;

use event\interfaces\IEvent;
use event\interfaces\IEventListener;

class UserCreatedListener implements IEventListener
{
    public function handle(IEvent $event): array
    {
        $data = $event->bundle();
        // Act on $data['userId'], $data['email'], etc.
        return ['status' => 'welcome_email_queued', 'userId' => $data['userId']];
    }
}
```

```php
// file: bootstrap.php
use app\listeners\UserCreatedListener;

$dispatcher->addListener('user.created', new UserCreatedListener());
```

---

### 8.3 Dispatching an Event

Implement `IEvent` in a concrete class. Construct it with the relevant payload and pass it to `EventDispatcher::dispatch()`. Consume the returned results array as needed.

```php
// file: events/UserCreatedEvent.php
namespace app\events;

use event\interfaces\IEvent;

class UserCreatedEvent implements IEvent
{
    public function __construct(
        private readonly int    $userId,
        private readonly string $email
    ) {}

    public function getName(): string
    {
        return 'user.created';
    }

    public function bundle(): array
    {
        return [
            'userId' => $this->userId,
            'email'  => $this->email,
        ];
    }
}
```

```php
// file: services/UserService.php
use app\events\UserCreatedEvent;

$event   = new UserCreatedEvent(42, 'alice@example.com');
$results = $dispatcher->dispatch($event);

// $results is [ ['status' => 'welcome_email_queued', 'userId' => 42] ]
foreach ($results as $listenerResult) {
    // process each listener's return value
}
```

---

### 8.4 Removing Listeners

Call `removeListeners()` to deregister all listeners for a specific event name. This is useful when tearing down a context or resetting state between test cases.

```php
// file: tests/UserServiceTest.php
$dispatcher->addListener('user.created', new UserCreatedListener());

// ... run test assertions ...

$dispatcher->removeListeners('user.created');
// All listeners for 'user.created' are now gone.
// Dispatching 'user.created' returns [] until new listeners are added.
```

---

## 9. Glossary

| **Term** | **Definition** |
|---|---|
| **Event** | A named value object implementing `IEvent` that signals that something has occurred in the application. It carries a string identifier and an optional data payload via `bundle()`. |
| **Event name** | The string returned by `IEvent::getName()`. Used by `EventDispatcher` as the registry key to look up which listeners should receive the event. Must be stable and consistent for a given event class. |
| **Listener** | A class implementing `IEventListener` that performs application logic in response to a specific event. It is registered with `EventDispatcher::addListener()` and invoked by `EventDispatcher::dispatch()`. |
| **Dispatch** | The act of submitting an `IEvent` instance to `EventDispatcher::dispatch()`, which routes it to every listener registered under the event's name and returns their aggregated results. |
| **Listener registry** | The `EventDispatcher::$listeners` array. Stores all registered `IEventListener` instances grouped by event name in insertion order. |
| **bundle()** | The `IEvent` method that returns the event's payload as an associative array. Listeners call this to read the data the event carries. |
| **Propagation** | The sequential invocation of each listener in the registry for a given event name during a single call to `dispatch()`. The current implementation does not support stopping propagation mid-cycle. |
| **Insertion order** | The order in which listeners were registered via `addListener()`. `EventDispatcher` preserves and respects this order when invoking listeners during `dispatch()`. |
| **Result aggregation** | The process inside `EventDispatcher::dispatch()` whereby the return value of each listener's `handle()` call is appended to a local array, which is returned to the original caller after all listeners have run. |

---

