# Extending the framework

Prefer a package runtime, event listener, or existing interface when adding application behavior. Constructor-injected collaborators make specific responsibilities replaceable without rewriting the bootstrap.

## Choose the boundary

- A RuntimeAPI subclass starts package services; router/controller/linker bases add their respective capabilities.
- IProvider/ICache replace SQL execution/result caching; ITransactionalProvider is an optional transaction capability.
- IPackageRepository/IPackageService separate persistence from package object hydration.
- SenderInterface supplies a MIME response delivery implementation.
- IFileSystemService and owner strategies customize storage operations/placement; inject a manager when its strategy set differs from defaults.
- IEventListener reacts to named events; IMiddleware controls request access before actions.

Do not treat every public property as a general extension point. Runtime and render objects require coherent initialized state. Private/protected reference entries explain implementation for contributors rather than authorizing callers to bypass lifecycle methods.

## Delayed construction

ObjectFactory can use a class name, a file, or both. create constructs with positional constructor arguments, checks the configured expected type, assigns configured properties, then performs method calls in order. addProperty accepts strings; setProperties accepts an array and is appropriate when values include objects. DEBUG controls several failure branches, and create can return null; expected controller type and valid configuration matter.

Factories are reusable configuration objects, although a Router replaces its factory with the created instance after first dispatch. ObjectCollection can enforce item types and key/sort objects independently of persistence.

Core references: [ObjectFactory](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Object-ObjectFactory), [SenderInterface](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Interface-SenderInterface), [SenderRegistry](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Response-Registry-SenderRegistry), [IMiddleware](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Middleware-IMiddleware).

## Example: replace response delivery

This sender demonstrates dependency replacement with a structured response envelope supplied by Response:

```php
final class CustomJsonSender implements \response\interface\SenderInterface
{
    public function supportedMimes(): array { return ['application/json']; }
    public function send(mixed $payload, int $statusCode, array $headers = []): void
    {
        http_response_code($statusCode);
        foreach ($headers as $name => $value) { header($name . ': ' . $value); }
        header('Content-Type: application/json; charset=utf-8');
        echo json_encode($payload, JSON_THROW_ON_ERROR);
    }
}

$registry = new \response\registry\SenderRegistry();
$registry->register(new CustomJsonSender());
\response\Response::setRegistry($registry);
\response\Response::make()->data(['ok' => true])->asJson()->send();
```

A replacement registry must register every MIME type the application needs. Response still owns the JSON status/message/data envelope; the sender delivers the payload it receives.
