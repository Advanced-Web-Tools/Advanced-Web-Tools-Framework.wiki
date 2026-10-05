# `object\ObjectCollection`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Object creation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Extending-The-Framework)

## Purpose

Stores objects with configurable strict type, identity key, sorting, lookup, and array conversion.

## How it works

ObjectFactory delays construction until create(), applies configured properties, then calls configured methods. ObjectHandler discovers classes declared by a file, including previously included files. ObjectCollection is an in-memory typed/indexed container.

## Declaration and source

Source: [awt_src/classes/object/ObjectCollection.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/object/ObjectCollection.php) (declaration near line 10).

```php
class ObjectCollection
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$collection`

```php
private array $collection = [];
```

Declared default: `[]`.

Source annotation: `array<int, object> Collection of objects`.

### `$key`

```php
private string $key = 'id';
```

Declared default: `'id'`.

Source annotation: `string Property name for sortByKey()`.

### `$orderSort`

```php
private string $orderSort = 'asc';
```

Declared default: `'asc'`.

Source annotation: `string "asc" or "desc"`.

### `$sortProperties`

```php
private array $sortProperties = [];
```

Declared default: `[]`.

Source annotation: `string[] Ordered list of properties for multi-property sortByValue()`.

### `$valueOrder`

```php
private array $valueOrder = [];
```

Declared default: `[]`.

Source annotation: `array<string, array<string&#124;int, int>> Optional custom value -> priority maps`.

### `$className`

```php
private ?string $className = null;
```

Declared default: `null`.

Source annotation: `?string Class name of first added object`.

### `$strictType`

```php
private bool $strictType = false;
```

Declared default: `false`.

Source annotation: `bool Allow only one object type`.

### `$type`

```php
private string $type = '';
```

Declared default: `''`.

Source annotation: `string Allowed object type when strictType is true`.

### `$propertyAccessor`

```php
private ?string $propertyAccessor = null;
```

Declared default: `null`.

Source annotation: `callable&#124;null Custom property accessor (object, string): mixed`.

### `$isSortedByValue`

```php
private bool $isSortedByValue = false;
```

Declared default: `false`.

Source annotation: `bool True when last sort was sortByValue() (multi-property domain-aware sort)`.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// defaults already initialized in property declarations
```

</details>

### `setStrictType()`

Enable strict typing for collection items.
 When strict type is set, only instances of the provided class name will be accepted by add(). Updates `$this->strictType`, `$this->type`. Returns this instance for chaining on the successful path.

```php
public function setStrictType(string $type): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $type` | Fully-qualified class name to enforce. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->strictType = true;
        $this->type = $type;
        return $this;
```

</details>

### `setOrder()`

Set sorting order for subsequent sorts.
 Accepts "asc" or "desc" (case-insensitive). Throws InvalidArgumentException for any other value. Updates `$this->orderSort`. Returns this instance for chaining on the successful path.

```php
public function setOrder(string $order): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $order` | "asc" or "desc" |

Return contract: `self`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$order = strtolower($order);
        if ($order !== 'asc' && $order !== 'desc') {
            throw new \InvalidArgumentException('Order must be "asc" or "desc".');
        }
        $this->orderSort = $order;
        return $this;
```

</details>

### `setKey()`

Set the primary property name used by sortByKey() and default sortByValue(). Updates `$this->key`. Returns this instance for chaining on the successful path.

```php
public function setKey(string $key): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $key` | Property name (e.g. "id", "name") |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->key = $key;
        return $this;
```

</details>

### `setSortProperties()`

Define the ordered list of properties for multi-property sorting.
 The provided array determines priority: first element is highest priority. Updates `$this->sortProperties`. Returns this instance for chaining on the successful path.

```php
public function setSortProperties(array $properties): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $properties` | List of property names. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->sortProperties = array_values($properties);
        return $this;
```

</details>

### `setValueOrder()`

Provide custom mapping(s) from property values to integer priorities.
 Useful for non-alphabetical or domain-specific orderings (e.g. status => priority). Format: ['propertyName' => ['valueA' => 1, 'valueB' => 2, ...], ...] Updates `$this->valueOrder`. Returns this instance for chaining on the successful path.

```php
public function setValueOrder(array $maps): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $maps` | See signature for accepted type and optional default. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->valueOrder = $maps;
        return $this;
```

</details>

### `setPropertyAccessor()`

Set a custom property accessor.
 The accessor must be a callable receiving (object $obj, string $prop) and returning the property value. When set, this accessor is used instead of direct property access or getter methods.
 Example: fn($obj, $prop) => $obj->data[$prop] ?? null Updates `$this->propertyAccessor`. Returns this instance for chaining on the successful path.

```php
public function setPropertyAccessor(callable $accessor): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $accessor` | Callable (object, string): mixed |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->propertyAccessor = $accessor;
        return $this;
```

</details>

### `add()`

Add an object to the collection.
 If strict typing is enabled, the object must be an instance of the configured type. The class of the first added object is recorded in $className. Updates `$this->className`, `$this->collection[]`, `$this->isSortedByValue`. Returns this instance for chaining on the successful path.

```php
public function add(object $object): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `object $object` | * @return $this |

Return contract: `self`.

Direct exception construction: `\InvalidArgumentException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->strictType && !($object instanceof $this->type)) {
            throw new \InvalidArgumentException("Object must be an instance of {$this->type}.");
        }
        if ($this->className === null) {
            $this->className = get_class($object);
        }
        $this->collection[] = $object;
        // adding an item invalidates previous sort-by-value guarantee
        $this->isSortedByValue = false;
        return $this;
```

</details>

### `toArray()`

Returns `$this->collection`.

```php
public function toArray(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->collection;
```

</details>

### `sortByKey()`

Sort the collection by a single key (property).
 Uses array_multisort on a precomputed values array for stability and speed. Note: this method sets isSortedByValue to false because it performs a key-based sort (it is not the multi-property, domain-aware sort used by sortByValue()). Updates `$this->isSortedByValue`. Uses `getPropertyValue()`.

```php
public function sortByKey(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$key = $this->key;
        $order = $this->orderSort;
        $accessor = $this->propertyAccessor;

        // Precompute values to avoid repeated property lookups
        $values = [];
        foreach ($this->collection as $idx => $obj) {
            $values[$idx] = $accessor ? ($accessor)($obj, $key) : $this->getPropertyValue($obj, $key);
        }

        array_multisort(
            $values,
            $order === 'asc' ? SORT_ASC : SORT_DESC,
            $this->collection
        );

        $this->isSortedByValue = false;
```

</details>

### `sortByValue()`

Sort the collection by one or multiple properties.
 - If sortProperties is empty, the collection is sorted by $this->key. - Supports custom value->priority maps for domain-specific ordering. - Handles numeric and string comparisons and nulls.
 After this method runs, isSortedByValue is set to true. Updates `$this->isSortedByValue`. Uses `getPropertyValue()`, `mapPriority()`.

```php
public function sortByValue(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$props = !empty($this->sortProperties) ? $this->sortProperties : [$this->key];
        $maps = $this->valueOrder;
        $order = $this->orderSort;
        $accessor = $this->propertyAccessor;

        // Precompute values keyed by spl_object_id for O(1) lookup in comparator.
        $values = [];
        foreach ($this->collection as $obj) {
            $id = spl_object_id($obj);
            foreach ($props as $prop) {
                $values[$id][$prop] = $accessor ? ($accessor)($obj, $prop) : $this->getPropertyValue($obj, $prop);
            }
        }

        usort($this->collection, function ($a, $b) use ($props, $maps, $order, $values) {
            $idA = spl_object_id($a);
            $idB = spl_object_id($b);

            foreach ($props as $prop) {
                $av = $values[$idA][$prop] ?? null;
                $bv = $values[$idB][$prop] ?? null;

                if (isset($maps[$prop])) {
                    $aPri = $this->mapPriority($av, $maps[$prop]);
                    $bPri = $this->mapPriority($bv, $maps[$prop]);
                    if ($aPri !== $bPri) return $order === 'asc' ? $aPri <=> $bPri : $bPri <=> $aPri;
                    continue; // same priority -> check next property
                }

                if ($av === $bv) continue;
                if ($av === null) return $order === 'asc' ? -1 : 1;
                if ($bv === null) return $order === 'asc' ? 1 : -1;

                $isANum = is_int($av) || (is_string($av) && ctype_digit($av));
                $isBNum = is_int($bv) || (is_string($bv) && ctype_digit($bv));
                $cmp = ($isANum && $isBNum) ? ((int)$av <=> (int)$bv) : strcmp((string)$av, (string)$bv);
                return $order === 'asc' ? $cmp : -$cmp;
            }

            return 0;
        });

        $this->isSortedByValue = true;
```

</details>

### `find()`

Find an object in the collection.
 Behavior: - If the collection is not flagged as sorted by value, this performs a direct lookup using the provided $key as an array index (i.e. $collection[$key] if exists). NOTE: this preserves previous behaviour but is only meaningful when the collection has been indexed by integer keys externally.
 - If the collection is sorted by value (isSortedByValue === true), this performs a binary search over the collection, comparing the given property values using the same comparison rules as sortByValue() (including custom value maps).
 Comparison rules: - If a value map exists for the searched property, numeric priorities from the map are compared. - Nulls are considered lower than any non-null when order is 'asc'. - Numeric-like values are compared numerically; otherwise string comparison is used. Uses `getPropertyValue()`, `compareValues()`.

```php
public function find(string $key, string $value): ?object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $key` | Property name to compare (e.g. "id", "username") |
| `string $value` | Value to search for (compared using collection's comparison rules) |

Return contract: `?object`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// If not sorted by value, keep legacy/direct-access behavior.
        if (!$this->isSortedByValue) {
            // preserve previous behaviour: allow integer indexes or associative keys if present
            return $this->collection[$key] ?? null;
        }

        $count = count($this->collection);
        if ($count === 0) return null;

        $low = 0;
        $high = $count - 1;
        $maps = $this->valueOrder;
        $order = $this->orderSort;
        $accessor = $this->propertyAccessor;

        while ($low <= $high) {
            $mid = intdiv($low + $high, 2);
            $obj = $this->collection[$mid];
            $midVal = $accessor ? ($accessor)($obj, $key) : $this->getPropertyValue($obj, $key);

            // Compare midVal to search value using same semantics as sorting.
            $cmp = $this->compareValues($midVal, $value, $key, $maps);

            if ($cmp === 0) {
                // found exact match
                return $obj;
            }

            // cmp < 0 means midVal < value
            if ($order === 'asc') {
                if ($cmp < 0) {
                    $low = $mid + 1;
                } else {
                    $high = $mid - 1;
                }
            } else { // desc
                // when sorted descending, direction is reversed
                if ($cmp < 0) {
                    $high = $mid - 1;
                } else {
                    $low = $mid + 1;
                }
            }
        }

        return null;
```

</details>

### `getPropertyValue()`

Retrieve a property value from an object.
 Resolution order: 1. Direct public property access if property_exists() 2. Getter method named get{Prop} if it exists 3. Returns null if not accessible

```php
private function getPropertyValue(object $o, string $prop)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `object $o` | * @param string $prop |
| `string $prop` | * @return mixed|null |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (property_exists($o, $prop)) return $o->{$prop};
        $getter = 'get' . ucfirst($prop);
        if (method_exists($o, $getter)) return $o->{$getter}();
        return null;
```

</details>

### `mapPriority()`

Map a value to an integer priority using a provided map.
 If the exact key is not found, the string-casted version is checked. When nothing matches, returns PHP_INT_MAX as a very low priority.

```php
private function mapPriority($value, array $map): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @param array<string|int, int> $map |
| `array $map` | See signature for accepted type and optional default. |

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (array_key_exists($value, $map)) return (int)$map[$value];
        $sv = (string)$value;
        if (array_key_exists($sv, $map)) return (int)$map[$sv];
        return PHP_INT_MAX;
```

</details>

### `compareValues()`

Compare two values using the same rules as sortByValue().
 Returns: -1 if $a < $b 0 if $a == $b 1 if $a > $b
 Supports custom maps (valueOrder), numeric-like comparisons, and string compare. Uses `mapPriority()`.

```php
private function compareValues($a, $b, string $prop, array $maps): int
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$a` | * @param mixed $b |
| `$b` | * @param string $prop property name (used to lookup maps) |
| `string $prop` | property name (used to lookup maps) |
| `array $maps` | See signature for accepted type and optional default. |

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// If map exists for this property, compare by mapped priority.
        if (isset($maps[$prop])) {
            $ap = $this->mapPriority($a, $maps[$prop]);
            $bp = $this->mapPriority($b, $maps[$prop]);
            return $ap <=> $bp;
        }

        if ($a === $b) return 0;
        if ($a === null) return -1;
        if ($b === null) return 1;

        $isANum = is_int($a) || (is_string($a) && ctype_digit($a));
        $isBNum = is_int($b) || (is_string($b) && ctype_digit($b));

        if ($isANum && $isBNum) {
            return ((int)$a) <=> ((int)$b);
        }

        // fallback to string comparison
        return strcmp((string)$a, (string)$b) <=> 0; // ensure -1/0/1
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace object;

// The caller supplies an initialized ObjectCollection implementation/instance.
function inspectObjectCollection(\object\ObjectCollection $component): mixed
{
    return $component->toArray();
}
```

For a complete feature workflow, see [Object creation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Extending-The-Framework).
