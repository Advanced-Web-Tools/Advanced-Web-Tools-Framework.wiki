# `vfs\transient\enums\ETransientType`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources)

## Purpose

Defines the named choices used by virtual filesystem. Case declarations below show the backing values, if any.

## How it works

Separate internal resource lookup, public HTTP asset access, persistent storage metadata, cache pools, and transient files. Resolving a physical resource internally does not make it publicly accessible. Storage middleware runs before delivery.

## Declaration and source

Source: [awt_src/classes/vfs/transient/enums/ETransientType.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/vfs/transient/enums/ETransientType.php) (declaration near line 5).

```php
enum ETransientType: string
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `PHP`

```php
case PHP = 'php';
```

Declared value: `'php'`.

### `JSON`

```php
case JSON = 'json';
```

Declared value: `'json'`.

### `XML`

```php
case XML = 'xml';
```

Declared value: `'xml'`.

### `TXT`

```php
case TXT = 'txt';
```

Declared value: `'txt'`.

### `HTML`

```php
case HTML = 'html';
```

Declared value: `'html'`.

### `JS`

```php
case JS = 'js';
```

Declared value: `'js'`.

### `CACHE`

```php
case CACHE = 'cache';
```

Declared value: `'cache'`.

### `IMAGE`

```php
case IMAGE = 'image';
```

Declared value: `'image'`.

### `VIDEO`

```php
case VIDEO = 'video';
```

Declared value: `'video'`.

### `DOCUMENT`

```php
case DOCUMENT = 'document';
```

Declared value: `'document'`.

### `ARCHIVE`

```php
case ARCHIVE = 'archive';
```

Declared value: `'archive'`.

### `FILE`

```php
case FILE = 'file';
```

Declared value: `'file'`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `fromPath()`

Resolve enum from file path

```php
public static function fromPath(string $path): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $path` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$ext = strtolower(pathinfo($path, PATHINFO_EXTENSION));
        return self::fromExtension($ext);
```

</details>

### `fromExtension()`

Resolve enum from extension

```php
public static function fromExtension(string $extension): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $extension` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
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
```

</details>

### `getDefaultExtension()`

Returns `match ($this) { self::PHP => 'php', self::JSON => 'json', self::XML => 'xml', self::TXT => 'txt', self::HTML => 'html', self::JS => 'js', self::CACHE => 'cache', self::IMAGE => 'png', self::VIDEO => 'mp4', self::DOCUMENT => 'pdf', self::ARCHIVE => 'zip', self::FILE => '', }`.

```php
public function getDefaultExtension(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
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
```

</details>

### `matchesExtension()`

Returns `self::fromExtension($extension) === $this`.

```php
public function matchesExtension(string $extension): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $extension` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return self::fromExtension($extension) === $this;
```

</details>

### `isBinary()`

Returns `match ($this) { self::IMAGE, self::VIDEO, self::ARCHIVE, self::DOCUMENT => true, default => false, }`.

```php
public function isBinary(): bool
```

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return match ($this) {
            self::IMAGE,
            self::VIDEO,
            self::ARCHIVE,
            self::DOCUMENT => true,
            default => false,
        };
```

</details>

### `isText()`

Returns `!$this->isBinary()`.

```php
public function isText(): bool
```

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return !$this->isBinary();
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace vfs\transient\enums;

$choice = \vfs\transient\enums\ETransientType::PHP;
$name = $choice->name;
```

For a complete feature workflow, see [Virtual filesystem guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources).
