# `object\ObjectFactory`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Object creation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Extending-The-Framework)

## Purpose

Describes deferred object creation: class file/name, expected type, constructor arguments, properties, then ordered method calls.

## How it works

ObjectFactory delays construction until create(), applies configured properties, then calls configured methods. ObjectHandler discovers classes declared by a file, including previously included files. ObjectCollection is an in-memory typed/indexed container.

## Declaration and source

Source: [awt_src/classes/object/ObjectFactory.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/object/ObjectFactory.php) (declaration near line 11).

```php
class ObjectFactory
```

Related contracts and collaborators (including the parent reference where available):

- [`model\Model`](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Model-Model)

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `$classPath`

```php
private ?string $classPath;
```

Used by `__construct()`, `setClassPath()`, `setProperty()`, `callMethods()`, `create()`, `__destruct()`. These operations describe how the state is initialized, read, or changed.

### `$className`

```php
private ?string $className;
```

Used by `__construct()`, `setClassName()`, `create()`, `__destruct()`. These operations describe how the state is initialized, read, or changed.

### `$type`

```php
public ?string $type;
```

Used by `__construct()`, `setType()`, `create()`, `__destruct()`. These operations describe how the state is initialized, read, or changed.

### `$constructorArgs`

```php
private array $constructorArgs;
```

Used by `__construct()`, `setConstructorArgs()`, `create()`, `__destruct()`. These operations describe how the state is initialized, read, or changed.

### `$methodCalls`

```php
private array $methodCalls;
```

Used by `__construct()`, `setMethodCalls()`, `addMethodCall()`, `callMethods()`, `__destruct()`. These operations describe how the state is initialized, read, or changed.

### `$methodArgs`

```php
private array $methodArgs;
```

Used by `__construct()`, `setMethodArgs()`, `addMethodArgs()`, `callMethods()`, `__destruct()`. These operations describe how the state is initialized, read, or changed.

### `$properties`

```php
private array $properties;
```

Used by `__construct()`, `setProperties()`, `addProperty()`, `setProperty()`, `__destruct()`. These operations describe how the state is initialized, read, or changed.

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
$this->classPath = null;
        $this->className = null;
        $this->type = null;
        $this->constructorArgs = [];
        $this->methodCalls = [];
        $this->methodArgs = [];
        $this->properties = [];
```

</details>

### `setClassPath()`

Sets a path to the class which will be initialized. Updates `$this->classPath`. Returns this instance for chaining on the successful path.

```php
public function setClassPath(string $classPath): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $classPath` | * @return self |

Return contract: `self`.

Direct exception construction: `\Exception`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!file_exists($classPath))
            throw new \Exception("File $classPath does not exist");


        $this->classPath = $classPath;
        return $this;
```

</details>

### `setType()`

Sets type of the given class for stricter checking. Updates `$this->type`. Returns this instance for chaining on the successful path.

```php
public function setType(string $type): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $type` | * @return self |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->type = $type;
        return $this;
```

</details>

### `setConstructorArgs()`

Sets constructor arguments which will be passed on object creation.
 Array must be in format: ["arg1", "arg2"...] Updates `$this->constructorArgs`. Returns this instance for chaining on the successful path.

```php
public function setConstructorArgs(array $constructorArgs): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $constructorArgs` | * @return self |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->constructorArgs = $constructorArgs;
        return $this;
```

</details>

### `setProperties()`

Sets $this->properties from given array.
 Array must be in format ["key" => "value"]. Where key is property name. Updates `$this->properties`. Returns this instance for chaining on the successful path.

```php
public function setProperties(array $properties): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $properties` | * @return $this |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->properties = $properties;
        return $this;
```

</details>

### `addProperty()`

Dynamically adds property to the properties Updates `$this->properties[$name]`. Returns this instance for chaining on the successful path.

```php
public function addProperty(string $name, string $value): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | * @param string $value |
| `string $value` | * @return $this |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->properties[$name] = $value;
        return $this;
```

</details>

### `setMethodCalls()`

Sets the method calls array. Updates `$this->methodCalls`. Returns this instance for chaining on the successful path.

```php
public function setMethodCalls(array $methodCalls): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $methodCalls` | * @return self |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->methodCalls = $methodCalls;
        return $this;
```

</details>

### `setMethodArgs()`

Sets the method arguments. Updates `$this->methodArgs`. Returns this instance for chaining on the successful path.

```php
public function setMethodArgs(array $methodArgs): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $methodArgs` | * @return self |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->methodArgs = $methodArgs;
        return $this;
```

</details>

### `setProperty()`

Sets values from $properties to the object.

```php
protected function setProperty(object $object): object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `object $object` | * @return self |

Return contract: `object`.

Direct exception construction: `\Exception`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (count($this->properties) === 0)
            return $object;

        foreach ($this->properties as $property => $value) {
            if (property_exists($object, $property) || $object instanceof Model) {
                $object->{$property} = $value;
            } else {
                if (DEBUG)
                    throw new \Exception(get_class($object) . '::$' . $property . ' does not exist in ' . $this->classPath);
            }
        }

        return $object;
```

</details>

### `addMethodCall()`

Adds a method call to the internal list. Updates `$this->methodCalls[]`. Returns this instance for chaining on the successful path.

```php
public function addMethodCall(string $name): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | The name of the method to add. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->methodCalls[] = $name;
        return $this;
```

</details>

### `addMethodArgs()`

Adds arguments for a specific method. Updates `$this->methodArgs[$method]`. Returns this instance for chaining on the successful path.

```php
public function addMethodArgs(string $method, array $args): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $method` | The name of the method. |
| `array $args` | The arguments to associate with the method. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->methodArgs[$method] = $args;
        return $this;
```

</details>

### `setClassName()`

Sets the class name for the current instance. Updates `$this->className`. Returns this instance for chaining on the successful path.

```php
public function setClassName(string $class): self
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $class` | The name of the class to set. |

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->className = $class;
        return $this;
```

</details>

### `checkType()`

Checks if passed object matches the given type.

```php
public function checkType(object $object, string $type): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `object $object` | * @param string $type |
| `string $type` | * @return bool |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($object instanceof $type)
            return true;

        return false;
```

</details>

### `callMethods()`

Calls a method from `methodCalls` array. If same method exists in `methodArgs` args will be passed in order they were set.
 Array: $methodCalls = ['method1', 'method2'] Array: $methodArgs = ['method1' => ['arg1', true, 'arg2']] Result: $object->{$methodCall}($arg1, $arg2, $arg3), $object->{$methodCall}()

```php
protected function callMethods(object $object): object
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `object $object` | * @return self |

Return contract: `object`.

Direct exception construction: `\Exception`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (count($this->methodCalls) === 0)
            return $object;

        foreach ($this->methodCalls as $methodCall) {

            if (method_exists($object, $methodCall)) {

                if (isset($this->methodArgs[$methodCall])) {

                    $args = $this->methodArgs[$methodCall];

                    if (!is_array($args)) {
                        $args = [$args];
                    }

                    $object->{$methodCall}(...$args);

                } else {
                    $object->{$methodCall}();
                }

            } else {
                if (DEBUG)
                    throw new \Exception(get_class($object) . '::' . $methodCall . ' does not exist in ' . $this->classPath);
            }
        }

        return $object;
```

</details>

### `create()`

Creates and returns an instance of a class based on the provided class name, file path, or type. Attempts to dynamically load and instantiate a class from the specified path or directly by name. Throws exceptions or returns null in cases where class loading or instantiation fails, depending on the debug mode. Uses `checkType()`, `setProperty()`, `callMethods()`.

```php
public function create(): ?object
```

Return contract: `?object`.

Direct exception construction: `\Exception`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$classToInstantiate = null;

        if ($this->className !== null) {
            if ($this->classPath !== null && !class_exists($this->className)) {
                include_once $this->classPath;
            }
            $classToInstantiate = $this->className;
        } elseif ($this->classPath !== null) {
            $classToInstantiate = ObjectHandler::classFromFile($this->classPath);

        }

        if ($classToInstantiate === null) {
            if (DEBUG)
                throw new \Exception("Could not determine class to instantiate from the provided path or name.");
            return null;
        }

        try {
            $reflection = new ReflectionClass($classToInstantiate);
        } catch (ReflectionException $e) {
            if (DEBUG)
                throw new \Exception("Class '{$classToInstantiate}' not found or could not be reflected.", 0, $e);
            return null;
        }

        if ($reflection->isAbstract()) {
            if (DEBUG)
                throw new \Exception("Cannot create an instance of abstract class {$classToInstantiate}.");
            return null;
        }

        $object = (count($this->constructorArgs) > 0)
            ? $reflection->newInstanceArgs($this->constructorArgs)
            : $reflection->newInstance();

        if ($this->type !== null && !$this->checkType($object, $this->type)) {
            if (DEBUG) throw new \Exception("Object of class " . get_class($object) . " is not an instance of expected type {$this->type}");
            return null;
        }

        $object = $this->setProperty($object);
        $object = $this->callMethods($object);
        return $object;
```

</details>

### `__destruct()`

Runs the __destruct operation. Updates `$this->classPath`, `$this->className`, `$this->type`, `$this->constructorArgs`, `$this->methodCalls`, `$this->methodArgs`, `$this->properties`.

```php
public function __destruct()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->classPath = null;
        $this->className = null;
        $this->type = null;
        $this->constructorArgs = [];
        $this->methodCalls = [];
        $this->methodArgs = [];
        $this->properties = [];
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace object;

use model\Model;
use ReflectionClass;
use ReflectionException;

$factory = (new \object\ObjectFactory())
    ->setClassPath($controllerFile)
    ->setType(\controller\Controller::class)
    ->setProperties(['controllerName' => 'Hello']);
$controller = $factory->create();
```

For a complete feature workflow, see [Object creation guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Extending-The-Framework).
