# vfs\cache\enums\ECacheValidation

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/cache/enums/ECacheValidation.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/cache/enums/ECacheValidation.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## ECacheValidation

### Declaration and architectural role

```php
enum ECacheValidation: string
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| case NONE | `case NONE = 'none';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case EXPIRE | `case EXPIRE = 'expire';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case EXPIRE_LONGER | `case EXPIRE_LONGER = 'expire_longer';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case MODIFIED | `case MODIFIED = 'modified';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case HASH | `case HASH = 'hash';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
