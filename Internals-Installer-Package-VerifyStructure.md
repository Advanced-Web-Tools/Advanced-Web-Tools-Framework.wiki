# installer\package\VerifyStructure

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/package/VerifyStructure.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyStructure.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use installer\interfaces\package\IVerifyStructure;
use RuntimeException;
```


## VerifyStructure

### Declaration and architectural role

```php
class VerifyStructure implements IVerifyStructure
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| $required | `private array $required;` | Used by `addFile()`, `addDirectory()`, `verify()`. |
| $scanned | `private array $scanned;` | Used by `__construct()`, `verify()`, `scanDirectory()`. |
| Constructor-promoted | `private readonly string $root` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private readonly string $root )` |
| [addFile](#method-addfile) | `public function addFile(string $file): IVerifyStructure` |
| [addDirectory](#method-adddirectory) | `public function addDirectory(string $dir): IVerifyStructure` |
| [verify](#method-verify) | `public function verify(): bool` |
| [generateStructure](#method-generatestructure) | `private function generateStructure(): void` |
| [scanDirectory](#method-scandirectory) | `private function scanDirectory(string $dir): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyStructure.php#L14)

```php
public function __construct(
        private readonly string $root
    )
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$root` | `private readonly string $root` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->scanned`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function __construct(
        private readonly string $root
    ){
        $this->scanned = [
            "directories" => [],
            "files" => []
        ];
    }
```


</details>

<a id="method-addfile"></a>

### `addFile`

[Source line 26](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyStructure.php#L26)

```php
public function addFile(string $file): IVerifyStructure
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$file` | `string $file` | Uploaded file array, file object or path according to the declared contract. |


State writes: `$this->required["files"][]`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function addFile(string $file): IVerifyStructure
    {
        $this->required["files"][] = $file;
        return $this;
    }
```


</details>

<a id="method-adddirectory"></a>

### `addDirectory`

[Source line 35](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyStructure.php#L35)

```php
public function addDirectory(string $dir): IVerifyStructure
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$dir` | `string $dir` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->required["directories"][]`.

Return expressions (including local callbacks): `$this`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function addDirectory(string $dir): IVerifyStructure
    {
        $this->required["directories"][] = $dir;
        return $this;
    }
```


</details>

<a id="method-verify"></a>

### `verify`

[Source line 44](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyStructure.php#L44)

```php
public function verify(): bool
```


Return expressions (including local callbacks): `false`; `true`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function verify(): bool
    {
        $this->generateStructure();

        foreach ($this->required["files"] ?? [] as $file) {
            if (!in_array($file, $this->scanned["files"], true)
                || !is_readable($this->root . DIRECTORY_SEPARATOR . $file)) {
                return false;
            }
        }

        foreach ($this->required["directories"] ?? [] as $dir) {
            if (!in_array($dir, $this->scanned["directories"], true)) {
                return false;
            }
        }

        return true;
    }
```


</details>

<a id="method-generatestructure"></a>

### `generateStructure`

[Source line 66](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyStructure.php#L66)

```php
private function generateStructure(): void
```


Explicit exceptions: `RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
//Helper function

    private function generateStructure(): void
    {
        if(!is_dir($this->root)) {
            throw new RuntimeException("Root directory of the package does not exist. $this->root");
        }

        $this->scanDirectory($this->root);

    }
```


</details>

<a id="method-scandirectory"></a>

### `scanDirectory`

[Source line 77](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/VerifyStructure.php#L77)

```php
private function scanDirectory(string $dir): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$dir` | `string $dir` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->scanned["directories"][]`, `$this->scanned["files"][]`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
private function scanDirectory(string $dir): void
    {
        $scan = scandir($dir);
        unset($scan[0], $scan[1]);

        foreach($scan as $entry) {
            $fullPath = $dir . DIRECTORY_SEPARATOR . $entry;
            $relativePath = substr($fullPath, strlen($this->root) + 1);

            if(is_dir($fullPath)) {
                $this->scanned["directories"][] = $relativePath;
                $this->scanDirectory($fullPath);
            } else {
                $this->scanned["files"][] = $relativePath;
            }
        }
    }
```


</details>

## Related types

- [installer\interfaces\package\IVerifyStructure](Internals-Installer-Interfaces-Package-IVerifyStructure)
