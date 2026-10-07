# installer\package\Extractor

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Installation) · [Developer guide](Developer-Guide-Package-Lifecycle)

Source: [awt_src/classes/installer/package/Extractor.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/Extractor.php) · Snapshot `8411f4287706`.

Installation validates archives and manifests, moves files, persists metadata, copies data into storage, invokes an optional hook and emits an event. These operations do not form one atomic transaction.

## Imports and dependencies

```php
use installer\interfaces\package\IExtractor;
use RuntimeException;
use vfs\transient\interfaces\ITransientStorageEntry;
use ZipArchive;
```


## Extractor

### Declaration and architectural role

```php
class Extractor implements IExtractor
```


### Constants, enum cases, traits and properties

Declarations below preserve visibility, type, default and modifiers exactly. A typed property without an initializer remains uninitialized until its constructor or another method assigns it. Mutable fields belong to this instance unless marked `static`; readonly fields can be initialized once. Constructor-promoted properties are also listed below.

| Member | Declaration | Purpose or source contract |
| --- | --- | --- |
| Constructor-promoted | `private ZipArchive $zip` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private ITransientStorageEntry $target` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |
| Constructor-promoted | `private string $destination` | Initialized from the constructor argument; default expression is evaluated when the argument is omitted. |

### Method index

| Method | Signature |
| --- | --- |
| [__construct](#method-__construct) | `public function __construct( private ZipArchive $zip, private ITransientStorageEntry $target, private string $destination )` |
| [extract](#method-extract) | `public function extract(): void` |
| [getZip](#method-getzip) | `public function getZip(): ZipArchive` |
| [getTarget](#method-gettarget) | `public function getTarget(): ITransientStorageEntry` |
| [getDestination](#method-getdestination) | `public function getDestination(): string` |
| [setTarget](#method-settarget) | `public function setTarget(ITransientStorageEntry $target): void` |
| [setDestination](#method-setdestination) | `public function setDestination(string $destination): void` |
| [zipVerify](#method-zipverify) | `public function zipVerify(): void` |
| [makeDestination](#method-makedestination) | `private function makeDestination(): void` |

<a id="method-__construct"></a>

### `__construct`

[Source line 14](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/Extractor.php#L14)

```php
public function __construct(
        private ZipArchive $zip,
        private ITransientStorageEntry $target,
        private string $destination
    );
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$zip` | `private ZipArchive $zip` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$target` | `private ITransientStorageEntry $target` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$destination` | `private string $destination` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


Concrete no-op/default hook: this method performs no work. Override it where the lifecycle or extension contract calls for behavior.

<a id="method-extract"></a>

### `extract`

[Source line 24](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/Extractor.php#L24)

```php
public function extract(): void
```


@throws \RuntimeException

Explicit exceptions: `RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     * @throws \RuntimeException
     */
    public function extract(): void
    {
        $this->destination .= hash("md5", $this->target->getName());
        $this->makeDestination();

        $result = $this->zip->open($this->target->getPath());
        if ($result !== true) throw new RuntimeException("Could not open package archive (ZIP error {$result}).");
        try {
            $this->zipVerify();
            if (!$this->zip->extractTo($this->destination)) throw new RuntimeException('Could not extract package archive.');
        } finally {
            $this->zip->close();
        }
    }
```


</details>

<a id="method-getzip"></a>

### `getZip`

[Source line 42](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/Extractor.php#L42)

```php
public function getZip(): ZipArchive
```


Return expressions (including local callbacks): `$this->zip`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function getZip(): ZipArchive
    {
        return $this->zip;
    }
```


</details>

<a id="method-gettarget"></a>

### `getTarget`

[Source line 50](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/Extractor.php#L50)

```php
public function getTarget(): ITransientStorageEntry
```


Return expressions (including local callbacks): `$this->target`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function getTarget(): ITransientStorageEntry
    {
        return $this->target;
    }
```


</details>

<a id="method-getdestination"></a>

### `getDestination`

[Source line 58](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/Extractor.php#L58)

```php
public function getDestination(): string
```


Return expressions (including local callbacks): `$this->destination`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function getDestination(): string
    {
        return $this->destination;
    }
```


</details>

<a id="method-settarget"></a>

### `setTarget`

[Source line 66](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/Extractor.php#L66)

```php
public function setTarget(ITransientStorageEntry $target): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$target` | `ITransientStorageEntry $target` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->target`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function setTarget(ITransientStorageEntry $target): void
    {
        $this->target = $target;
    }
```


</details>

<a id="method-setdestination"></a>

### `setDestination`

[Source line 74](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/Extractor.php#L74)

```php
public function setDestination(string $destination): void
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$destination` | `string $destination` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |


State writes: `$this->destination`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function setDestination(string $destination): void
    {
        $this->destination = $destination;
    }
```


</details>

<a id="method-zipverify"></a>

### `zipVerify`

[Source line 82](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/Extractor.php#L82)

```php
public function zipVerify(): void
```


Explicit exceptions: `RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/**
     * @inheritDoc
     */
    public function zipVerify(): void
    {
        if($this->zip->status !== ZipArchive::ER_OK){
            throw new RuntimeException("There was an error extracting the package. ZIP status: {$this->zip->status}");
        }
    }
```


</details>

<a id="method-makedestination"></a>

### `makeDestination`

[Source line 92](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/installer/package/Extractor.php#L92)

```php
private function makeDestination(): void
```


Explicit exceptions: `RuntimeException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

External effects include `mkdir`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
//Helpers

    private function makeDestination(): void
    {
        if(!is_dir($this->destination) && !mkdir($concurrentDirectory = $this->destination, 0755, true) && !is_dir($concurrentDirectory)) {
            throw new RuntimeException(sprintf('Directory "%s" was not created', $concurrentDirectory));
        }
    }
```


</details>

## Related types

- [installer\interfaces\package\IExtractor](Internals-Installer-Interfaces-Package-IExtractor)

- [vfs\transient\interfaces\ITransientStorage](Internals-Vfs-Transient-Interfaces-ITransientStorage)

- [vfs\transient\interfaces\ITransientStorageEntry](Internals-Vfs-Transient-Interfaces-ITransientStorageEntry)
