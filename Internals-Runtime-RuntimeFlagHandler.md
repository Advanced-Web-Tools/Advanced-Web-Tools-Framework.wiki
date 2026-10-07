# runtime\RuntimeFlagHandler

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-Runtime) · [Developer guide](Developer-Guide-Runtimes)

Source: [awt_src/classes/runtime/RuntimeFlagHandler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeFlagHandler.php) · Snapshot `8411f4287706`.

Runtime state, package API classes, loader, executor and orchestrator have separate responsibilities. Dependency validation precedes package code and nested execution restores context.

## Imports and dependencies

```php
use runtime\enums\ERuntimeFlags;
use runtime\interface\IRuntimeFlagHandler;
```


## RuntimeFlagHandler

### Declaration and architectural role

```php
final class RuntimeFlagHandler implements IRuntimeFlagHandler
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [normalize](#method-normalize) | `public function normalize(array $flags): array` |

<a id="method-normalize"></a>

### `normalize`

[Source line 10](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/runtime/RuntimeFlagHandler.php#L10)

```php
public function normalize(array $flags): array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$flags` | `array $flags` | List of runtime flag cases; invalid non-enum entries fail normalization. |


Validate and deduplicate native runtime flags.

Return expressions (including local callbacks): `array_values($normalized)`.

Explicit exceptions: `\InvalidArgumentException`. The guards in the implementation below show when each is raised; exceptions from collaborators also propagate unless caught.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
/** Validate and deduplicate native runtime flags. */
    public function normalize(array $flags): array
    {
        $normalized = [];
        foreach ($flags as $flag) {
            if (!$flag instanceof ERuntimeFlags) {
                throw new \InvalidArgumentException('Runtime flags must be ERuntimeFlags cases.');
            }
            $normalized[$flag->name] = $flag;
        }
        return array_values($normalized);
    }
```


</details>

## Related types

- [runtime\enums\ERuntimeFlags](Internals-Runtime-Enums-ERuntimeFlags)

- [runtime\interface\IRuntime](Internals-Runtime-Interface-IRuntime)

- [runtime\interface\IRuntimeFlagHandler](Internals-Runtime-Interface-IRuntimeFlagHandler)
