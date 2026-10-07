# vfs\transient\enums\ETransientType

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Storage) · [Developer guide](Developer-Guide-Storage-and-Caching)

Source: [awt_src/classes/vfs/transient/enums/ETransientType.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/enums/ETransientType.php) · Snapshot `8411f4287706`.

VFS includes package resource lookup, database-backed file metadata, filesystem collaborators, transient pools and persistent PHP-array caches.

## ETransientType

### Declaration and architectural role

```php
enum ETransientType: string
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| case PHP | `case PHP = 'php';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case JSON | `case JSON = 'json';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case XML | `case XML = 'xml';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case TXT | `case TXT = 'txt';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case HTML | `case HTML = 'html';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case JS | `case JS = 'js';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case CACHE | `case CACHE = 'cache';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case IMAGE | `case IMAGE = 'image';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case VIDEO | `case VIDEO = 'video';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case DOCUMENT | `case DOCUMENT = 'document';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case ARCHIVE | `case ARCHIVE = 'archive';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |
| case FILE | `case FILE = 'file';` | State or definition consumed by the methods below; reads and writes are preserved in their implementation traces. |

### Method index

| Method | Signature |
| --- | --- |
| [fromPath](#method-frompath) | `public static function fromPath(string $path): self` |
| [fromExtension](#method-fromextension) | `public static function fromExtension(string $extension): self` |
| [getDefaultExtension](#method-getdefaultextension) | `public function getDefaultExtension(): string` |
| [matchesExtension](#method-matchesextension) | `public function matchesExtension(string $extension): bool` |
| [isBinary](#method-isbinary) | `public function isBinary(): bool` |
| [isText](#method-istext) | `public function isText(): bool` |

<a id="method-frompath"></a>

### `fromPath`

[Source line 26](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/enums/ETransientType.php#L26)

```php
public static function fromPath(string $path): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Resolve enum from file path

Return expressions (including local callbacks): `self::fromExtension($ext)`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Resolve enum from file path
     */
    public static function fromPath(string $path): self
    {
        $ext = strtolower(pathinfo($path, PATHINFO_EXTENSION));
        return self::fromExtension($ext);
    }
```


</details>

<a id="method-fromextension"></a>

### `fromExtension`

[Source line 35](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/enums/ETransientType.php#L35)

```php
public static function fromExtension(string $extension): self
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$extension` | `string $extension` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Resolve enum from extension

Return expressions (including local callbacks): `match (true) { /* CODE / TEXT */ in_array($extension, ['php']) => self::PHP, in_array($extension, ['json']) => self::JSON, in_array($extension, ['xml']) => self::XML, in_array($extension, ['txt', 'log', 'md']) => self::TXT, in_array($extension, ['html', 'htm']) => self::HTML, in_array($extension, ['js', 'mjs', 'cjs']) => self::JS, /* IMAGES */ in_array($extension, [ 'jpg','jpeg','png','gif','webp','bmp','svg','tiff','ico','avif' ]) => self::IMAGE, /* VIDEOS */ in_array($extension, [ 'mp4','webm','mkv','avi','mov','wmv','flv','m4v','3gp' ]) => self::VIDEO, /* DOCUMENTS */ in_array($extension, [ 'pdf','doc','docx','xls','xlsx','ppt','pptx','odt','ods','odp','rtf' ]) => self::DOCUMENT, /* ARCHIVES */ in_array($extension, [ 'zip','rar','7z','tar','gz','bz2','xz','tgz','tar.gz' ]) => self::ARCHIVE, /* CACHE */ $extension === 'cache' => self::CACHE, default => self::FILE }`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Resolve enum from extension
     */
    public static function fromExtension(string $extension): self
    {
        $extension = strtolower(trim($extension, '.'));

        return match (true) {

            /* CODE / TEXT */
            in_array($extension, ['php']) => self::PHP,
            in_array($extension, ['json']) => self::JSON,
            in_array($extension, ['xml']) => self::XML,
            in_array($extension, ['txt', 'log', 'md']) => self::TXT,
            in_array($extension, ['html', 'htm']) => self::HTML,
            in_array($extension, ['js', 'mjs', 'cjs']) => self::JS,

            /* IMAGES */
            in_array($extension, [
                'jpg','jpeg','png','gif','webp','bmp','svg','tiff','ico','avif'
            ]) => self::IMAGE,

            /* VIDEOS */
            in_array($extension, [
                'mp4','webm','mkv','avi','mov','wmv','flv','m4v','3gp'
            ]) => self::VIDEO,

            /* DOCUMENTS */
            in_array($extension, [
                'pdf','doc','docx','xls','xlsx','ppt','pptx','odt','ods','odp','rtf'
            ]) => self::DOCUMENT,

            /* ARCHIVES */
            in_array($extension, [
                'zip','rar','7z','tar','gz','bz2','xz','tgz','tar.gz'
            ]) => self::ARCHIVE,

            /* CACHE */
            $extension === 'cache' => self::CACHE,

            default => self::FILE
        };
    }
```


</details>

<a id="method-getdefaultextension"></a>

### `getDefaultExtension`

[Source line 79](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/enums/ETransientType.php#L79)

```php
public function getDefaultExtension(): string
```


Get canonical extension for this type

Return expressions (including local callbacks): `match ($this) { self::PHP => 'php', self::JSON => 'json', self::XML => 'xml', self::TXT => 'txt', self::HTML => 'html', self::JS => 'js', self::CACHE => 'cache', self::IMAGE => 'png', self::VIDEO => 'mp4', self::DOCUMENT => 'pdf', self::ARCHIVE => 'zip', self::FILE => '', }`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Get canonical extension for this type
     */
    public function getDefaultExtension(): string
    {
        return match ($this) {
            self::PHP => 'php',
            self::JSON => 'json',
            self::XML => 'xml',
            self::TXT => 'txt',
            self::HTML => 'html',
            self::JS => 'js',
            self::CACHE => 'cache',
            self::IMAGE => 'png',
            self::VIDEO => 'mp4',
            self::DOCUMENT => 'pdf',
            self::ARCHIVE => 'zip',
            self::FILE => '',
        };
    }
```


</details>

<a id="method-matchesextension"></a>

### `matchesExtension`

[Source line 100](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/enums/ETransientType.php#L100)

```php
public function matchesExtension(string $extension): bool
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$extension` | `string $extension` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Check if extension belongs to this type

Return expressions (including local callbacks): `self::fromExtension($extension) === $this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Check if extension belongs to this type
     */
    public function matchesExtension(string $extension): bool
    {
        return self::fromExtension($extension) === $this;
    }
```


</details>

<a id="method-isbinary"></a>

### `isBinary`

[Source line 108](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/enums/ETransientType.php#L108)

```php
public function isBinary(): bool
```


Helper checks

Return expressions (including local callbacks): `match ($this) { self::IMAGE, self::VIDEO, self::ARCHIVE, self::DOCUMENT => true, default => false, }`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * Helper checks
     */
    public function isBinary(): bool
    {
        return match ($this) {
            self::IMAGE,
            self::VIDEO,
            self::ARCHIVE,
            self::DOCUMENT => true,
            default => false,
        };
    }
```


</details>

<a id="method-istext"></a>

### `isText`

[Source line 119](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/vfs/transient/enums/ETransientType.php#L119)

```php
public function isText(): bool
```


Return expressions (including local callbacks): `!$this->isBinary()`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function isText(): bool
    {
        return !$this->isBinary();
    }
```


</details>
