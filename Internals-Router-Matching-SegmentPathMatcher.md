# router\matching\SegmentPathMatcher

[Framework Internals](Framework-Internals) · [Subsystem overview](Internals-HTTP) · [Developer guide](Developer-Guide-Routing-and-Controllers)

Source: [awt_src/classes/router/matching/SegmentPathMatcher.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/matching/SegmentPathMatcher.php) · Snapshot `8411f4287706`.

Routing separates definition, HTTP request snapshot, matching, method policy, execution and error responses. Collaborators can be replaced through constructor injection.

## Imports and dependencies

```php
use router\interface\IPathMatcher;
```


## SegmentPathMatcher

### Declaration and architectural role

```php
final class SegmentPathMatcher implements IPathMatcher
```


### Constants, enum cases, traits and properties

No own constants, enum cases, traits or property declarations. Inherited members are documented on the parent reference page.

### Method index

| Method | Signature |
| --- | --- |
| [match](#method-match) | `public function match(string $pattern, string $path): ?array` |

<a id="method-match"></a>

### `match`

[Source line 9](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/8411f4287706f7cb60b2642a6fe4a693522cf8f4/awt_src/classes/router/matching/SegmentPathMatcher.php#L9)

```php
public function match(string $pattern, string $path): ?array
```

#### Parameters

| Parameter | Type, modifiers and default | Purpose |
| --- | --- | --- |
| `$pattern` | `string $pattern` | Operation input; the exact use, validation and propagation are shown in the implementation trace. |
| `$path` | `string $path` | Filesystem or route path as defined by the owning component; no universal path normalization is implied. |


Return expressions (including local callbacks): `null`; `$params`.

<details>

<summary>Implementation, validation guards and interaction order</summary>



```php
public function match(string $pattern, string $path): ?array
    {
        $segments = explode('/', $pattern);
        $requested = explode('/', $path);
        if (count($segments) !== count($requested)) {
            return null;
        }

        $params = [];
        foreach ($segments as $index => $segment) {
            if (str_starts_with($segment, '{') && str_ends_with($segment, '}')) {
                $params[trim($segment, '{}')] = $requested[$index];
            } elseif ($segment !== $requested[$index]) {
                return null;
            }
        }
        return $params;
    }
```


</details>

## Related types

- [router\interface\IPathMatcher](Internals-Router-Interface-IPathMatcher)
