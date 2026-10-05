# `render\TemplateEngine\BladeOne`

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference) · [Rendering guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses)

## Purpose

Integrated Blade compiler and renderer. This repository includes package asset/data/resource directives and cache invalidation changes.

## How it works

Render holds bundle/DOM state. View performs the Blade compile/run step. BladeOne supports the integrated .awt.php extension and package-specific @asset, @data, and @resource directives. Compiler helper methods belong to the internal extension surface.

## Declaration and source

Source: [awt_src/classes/render/TemplateEngine/BladeOne.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/classes/render/TemplateEngine/BladeOne.php) (declaration near line 41).

```php
class BladeOne
```

## Properties, constants, and enum cases

These are members declared in this file. Inherited members are documented on the parent reference. A typed property without a declaration default is uninitialized until assigned; constructor/setup assignments may initialize it. Private/protected members are implementation details.

### `VERSION`

```php
public const VERSION = '4.17.1';
```

Declared value: `'4.17.1'`.

### `MODE_AUTO`

```php
public const MODE_AUTO = 0;
```

Declared value: `0`.

Source annotation: `int BladeOne reads if the compiled file has changed. If it has changed,then the file is replaced.`.

### `MODE_SLOW`

```php
public const MODE_SLOW = 1;
```

Declared value: `1`.

Source annotation: `int Then compiled file is always replaced. It's slow and it's useful for development.`.

### `MODE_FAST`

```php
public const MODE_FAST = 2;
```

Declared value: `2`.

Source annotation: `int The compiled file is never replaced. It's fast and it's useful for production.`.

### `MODE_DEBUG`

```php
public const MODE_DEBUG = 5;
```

Declared value: `5`.

Source annotation: `int DEBUG MODE, the file is always compiled and the filename is identifiable.`.

### `$dictionary`

```php
public static array $dictionary = [];
```

Declared default: `[]`.

Source annotation: `array Hold dictionary of translations`.

### `$escapeStack0`

```php
public string $escapeStack0 = '-#1Z#-#2B#';
```

Declared default: `'-#1Z#-#2B#'`.

Source annotation: `string It is used to mark the start of the stack (regexp). This value must not be used for other purposes`.

### `$escapeStack1`

```php
public string $escapeStack1 = '#3R#-#4X#-';
```

Declared default: `'#3R#-#4X#-'`.

Source annotation: `string It is used to mark the end of the stack (regexp). This value must not be used for other purposes`.

### `$phpTag`

```php
public string $phpTag = '<?php ';
```

Declared default: `'<?php '`.

Source annotation: `string PHP tag. You could use < ?php or < ? (if shorttag is active in php.ini)`.

### `$phpTagEcho`

```php
protected string $phpTagEcho = '<?php' . ' echo ';
```

Declared default: `'<?php' . ' echo '`.

Source annotation: `string this line is used to easily echo a value`.

### `$currentUser`

```php
public ?string $currentUser;
```

Source annotation: `string&#124;null $currentUser Current user. Example: john`.

### `$currentRole`

```php
public ?string $currentRole;
```

Source annotation: `string&#124;null $currentRole Current role. Example: admin`.

### `$currentPermission`

```php
public ?array $currentPermission = [];
```

Declared default: `[]`.

Source annotation: `string[]&#124;null $currentPermission Current permission. Example ['edit','add']`.

### `$authCallBack`

```php
public $authCallBack;
```

Source annotation: `callable&#124;null callback of validation. It is used for @can,@cannot`.

### `$authAnyCallBack`

```php
public $authAnyCallBack;
```

Source annotation: `callable&#124;null callback of validation. It is used for @canany`.

### `$errorCallBack`

```php
public $errorCallBack;
```

Source annotation: `callable&#124;null callback of errors. It is used for @error`.

### `$throwOnError`

```php
public bool $throwOnError = false;
```

Declared default: `false`.

Source annotation: `bool if true then, if the operation fails, and it is critic, then it throws an error`.

### `$csrf_token`

```php
public string $csrf_token = '';
```

Declared default: `''`.

Source annotation: `string security token`.

### `$missingLog`

```php
public string $missingLog = '';
```

Declared default: `''`.

Source annotation: `string The path to the missing translations log file. If empty then every missing key is not saved.`.

### `$pipeEnable`

```php
public bool $pipeEnable = false;
```

Declared default: `false`.

Source annotation: `bool if true then pipes commands are available, example {{$a1&#124;strtolower}}`.

### `$aliasClasses`

```php
public array $aliasClasses = [];
```

Declared default: `[]`.

Source annotation: `array Alias (with or without namespace) of the classes`.

### `$hierarcy`

```php
protected array $hierarcy = [];
```

Declared default: `[]`.

State supplied through construction or exposed to collaborators; no direct own-method reference is present in this file.

### `$methods`

```php
protected array $methods = [];
```

Declared default: `[]`.

Source annotation: `callable[] associative array with the callable methods. The key must be the name of the method<br>`.

### `$controlStack`

```php
protected array $controlStack = [['name' => '', 'args' => [], 'parent' => 0]];
```

Declared default: `[['name' => '', 'args' => [], 'parent' => 0]]`.

Used by `addControlStackChild()`, `addControlStackSibling()`, `closeControlStack()`, `closeControlStackParent()`, `lastControlStack()`, `parentControlStack()`, `clearControlStack()`, `runChild()`. These operations describe how the state is initialized, read, or changed.

### `$controlStackParent`

```php
protected int $controlStackParent = 0;
```

Declared default: `0`.

Used by `addControlStackChild()`, `addControlStackSibling()`, `closeControlStack()`, `closeControlStackParent()`, `parentControlStack()`. These operations describe how the state is initialized, read, or changed.

### `$instance`

```php
public static BladeOne $instance;
```

Source annotation: `BladeOne it is used to get the last instance`.

### `$includeScope`

```php
public bool $includeScope = false;
```

Declared default: `false`.

Source annotation: `bool if true then the variables defined in the "include" as arguments are scoped to work only`.

### `$compileCallbacks`

```php
public array $compileCallbacks = [];
```

Declared default: `[]`.

Source annotation: `callable[] It allows to parse the compiled output using a function.`.

### `$extensions`

```php
protected array $extensions = [];
```

Declared default: `[]`.

Source annotation: `array All the registered extensions.`.

### `$sections`

```php
protected array $sections = [];
```

Declared default: `[]`.

Source annotation: `array All the finished, captured sections.`.

### `$fileName`

```php
protected string $fileName = "";
```

Declared default: `""`.

Source annotation: `string The template currently being compiled. For example "folder.template"`.

### `$currentView`

```php
protected string $currentView = "";
```

Declared default: `""`.

Used by `runInternal()`. These operations describe how the state is initialized, read, or changed.

### `$notFoundPath`

```php
protected string $notFoundPath = "";
```

Declared default: `""`.

Used by `locateTemplate()`, `getFile()`. These operations describe how the state is initialized, read, or changed.

### `$fileExtension`

```php
protected string $fileExtension = '.blade.php';
```

Declared default: `'.blade.php'`.

Source annotation: `string File extension for the template files.`.

### `$sectionStack`

```php
protected array $sectionStack = [];
```

Declared default: `[]`.

Source annotation: `array The stack of in-progress sections.`.

### `$loopsStack`

```php
protected array $loopsStack = [];
```

Declared default: `[]`.

Source annotation: `array The stack of in-progress loops.`.

### `$variables`

```php
protected array $variables = [];
```

Declared default: `[]`.

Source annotation: `array Dictionary of variables`.

### `$variablesGlobal`

```php
protected array $variablesGlobal = [];
```

Declared default: `[]`.

Source annotation: `array Dictionary of global variables`.

### `$compilers`

```php
protected array $compilers = [
        'Extensions',
        'Components',
        'Statements',
        'Comments',
        'Echos',
    ];
```

Declared default: `[ 'Extensions', 'Components', 'Statements', 'Comments', 'Echos', ]`.

Source annotation: `array All the available compiler functions.`.

### `$viewStack`

```php
protected ?string $viewStack = null;
```

Declared default: `null`.

Source annotation: `string&#124;null it allows to set the stack`.

### `$composerStack`

```php
protected array $composerStack = [];
```

Declared default: `[]`.

Source annotation: `array used by $this->composer()`.

### `$pushStack`

```php
protected array $pushStack = [];
```

Declared default: `[]`.

Source annotation: `array The stack of in-progress push sections.`.

### `$pushes`

```php
protected array $pushes = [];
```

Declared default: `[]`.

Source annotation: `array All the finished, captured push sections.`.

### `$renderCount`

```php
protected int $renderCount = 0;
```

Declared default: `0`.

Source annotation: `int The number of active rendering operations.`.

### `$templatePath`

```php
protected array $templatePath = [];
```

Declared default: `[]`.

Source annotation: `string[] Get the template path for the compiled views.`.

### `$compiledPath`

```php
protected ?string $compiledPath = null;
```

Declared default: `null`.

Source annotation: `string&#124;null Get the compiled path for the compiled views. If null then it uses the default path`.

### `$compileExtension`

```php
protected string $compileExtension = '.bladec';
```

Declared default: `'.bladec'`.

Source annotation: `string the extension of the compiled file.`.

### `$compileTypeFileName`

```php
protected string $compileTypeFileName = 'auto';
```

Declared default: `'auto'`.

Source annotation: `string=['auto','sha1','md5'][$i] It determines how the compiled filename will be called.<br>`.

### `$customDirectives`

```php
protected array $customDirectives = [];
```

Declared default: `[]`.

Source annotation: `array Custom "directive" dictionary. Those directives run at compile time.`.

### `$customDirectivesRT`

```php
protected array $customDirectivesRT = [];
```

Declared default: `[]`.

Source annotation: `bool[] Custom directive dictionary. Those directives run at runtime.`.

### `$injectResolver`

```php
protected $injectResolver;
```

Source annotation: `callable Function used for resolving injected classes.`.

### `$conditions`

```php
protected array $conditions = [];
```

Declared default: `[]`.

Source annotation: `array Used for conditional if.`.

### `$uidCounter`

```php
protected int $uidCounter = 0;
```

Declared default: `0`.

Source annotation: `int Unique counter. It's used for extends`.

### `$baseUrl`

```php
protected string $baseUrl = '.';
```

Declared default: `'.'`.

Source annotation: `string The main url of the system. Don't use raw $_SERVER values unless the value is sanitized`.

### `$baseDomain`

```php
protected ?string $baseDomain;
```

Source annotation: `string&#124;null The base domain of the system`.

### `$canonicalUrl`

```php
protected ?string $canonicalUrl;
```

Source annotation: `string&#124;null It stores the current canonical url.`.

### `$currentUrl`

```php
protected ?string $currentUrl;
```

Source annotation: `string&#124;null It stores the current url including arguments`.

### `$relativePath`

```php
protected string $relativePath = '';
```

Declared default: `''`.

Source annotation: `string it is a relative path calculated between baseUrl and the current url. Example ../../`.

### `$assetDict`

```php
protected array $assetDict = [];
```

Declared default: `[]`.

Source annotation: `string[] Dictionary of assets`.

### `$optimize`

```php
protected bool $optimize = true;
```

Declared default: `true`.

Source annotation: `bool if true then it removes tabs and unneeded spaces`.

### `$isCompiled`

```php
protected bool $isCompiled = true;
```

Declared default: `true`.

Source annotation: `bool if false, then the template is not compiled (but executed on memory).`.

### `$isRunFast`

```php
protected bool $isRunFast = false;
```

Declared default: `false`.

Source annotation: `bool`.

### `$rawTags`

```php
protected array $rawTags = ['{!!', '!!}'];
```

Declared default: `['{!!', '!!}']`.

Source annotation: `array Array of opening and closing tags for raw echos.`.

### `$contentTags`

```php
protected array $contentTags = ['{{', '}}', '%%'];
```

Declared default: `['{{', '}}', '%%']`.

Source annotation: `array Array of opening and closing tags for regular echos.`.

### `$commentMode`

```php
protected int $commentMode = 0;
```

Declared default: `0`.

Used by `setCommentMode()`, `compileComments()`. These operations describe how the state is initialized, read, or changed.

### `$escapedTags`

```php
protected array $escapedTags = ['{{{', '}}}'];
```

Declared default: `['{{{', '}}}']`.

Source annotation: `array Array of opening and closing tags for escaped echos.`.

### `$echoFormat`

```php
protected string $echoFormat = '\htmlentities(%s??\'\', ENT_QUOTES, \'UTF-8\', false)';
```

Declared default: `'\htmlentities(%s??\'\', ENT_QUOTES, \'UTF-8\', false)'`.

Source annotation: `string The "regular" / legacy echo string format.`.

### `$echoFormatOld`

```php
protected string $echoFormatOld = 'static::e(%s)';
```

Declared default: `'static::e(%s)'`.

Source annotation: `string`.

### `$footer`

```php
protected array $footer = [];
```

Declared default: `[]`.

Source annotation: `array Lines that will be added at the footer of the template`.

### `$verbatimPlaceholder`

```php
protected string $verbatimPlaceholder = '$__verbatim__$';
```

Declared default: `'$__verbatim__$'`.

Source annotation: `string Placeholder to temporary mark the position of verbatim blocks.`.

### `$verbatimBlocks`

```php
protected array $verbatimBlocks = [];
```

Declared default: `[]`.

Source annotation: `array Array to temporary store the verbatim blocks found in the template.`.

### `$forelseCounter`

```php
protected int $forelseCounter = 0;
```

Declared default: `0`.

Source annotation: `int Counter to keep track of nested forelse statements.`.

### `$componentStack`

```php
protected array $componentStack = [];
```

Declared default: `[]`.

Source annotation: `array The components being rendered.`.

### `$componentData`

```php
protected array $componentData = [];
```

Declared default: `[]`.

Source annotation: `array The original data passed to the component.`.

### `$slots`

```php
protected array $slots = [];
```

Declared default: `[]`.

Source annotation: `array The slot contents for the component.`.

### `$slotStack`

```php
protected array $slotStack = [];
```

Declared default: `[]`.

Source annotation: `array The names of the slots being rendered.`.

### `$PARENTKEY`

```php
protected string $PARENTKEY = '@parentXYZABC';
```

Declared default: `'@parentXYZABC'`.

Source annotation: `string tag unique`.

### `$mode`

```php
protected int $mode;
```

Indicates the compile mode.
if the constant BLADEONE_MODE is defined, then it is used instead of this field.

### `$switchCount`

```php
protected int $switchCount = 0;
```

Declared default: `0`.

Source annotation: `int Indicates the number of open switches`.

### `$firstCaseInSwitch`

```php
protected bool $firstCaseInSwitch = true;
```

Declared default: `true`.

Source annotation: `bool Indicates if the switch is recently open`.

### `$packageName`

```php
protected string $packageName = "";
```

Declared default: `""`.

Used by `setPackageName()`, `compileData()`, `resourceUrl()`. These operations describe how the state is initialized, read, or changed.

## Methods

Signatures are copied from PHP declarations, including visibility, parameter types/defaults, and return types. Prose describes local behavior; expandable implementation blocks preserve exact conditions. Some older PHPDoc describes historical behavior—use the shown implementation and feature guide when they differ.

### `__construct()`

Initializes the instance and its dependencies. Constructor-promoted parameters also initialize the properties documented above.

```php
public function __construct($templatePath = null, $compiledPath = null, $mode = 0, $commentMode = 0)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$templatePath = null` | If null then it uses (caller_folder)/views |
| `$compiledPath = null` | If null then it uses (caller_folder)/compiles |
| `$mode = 0` | =[BladeOne::MODE_AUTO,BladeOne::MODE_DEBUG,BladeOne::MODE_FAST,BladeOne::MODE_SLOW][$i]<br> |
| `$commentMode = 0` | =[0,1,2][$i] <br> |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($templatePath === null) {
            $templatePath = \getcwd() . '/views';
        }
        if ($compiledPath === null) {
            $compiledPath = \getcwd() . '/compiles';
        }
        $this->templatePath = (is_array($templatePath)) ? $templatePath : [$templatePath];
        $this->compiledPath = $compiledPath;
        $this->setMode($mode);
        $this->setCommentMode($commentMode);
        self::$instance = $this;
        $this->authCallBack = function(
            $action = null,
            /** @noinspection PhpUnusedParameterInspection */
            $subject = null
        ) {
            return \in_array($action, $this->currentPermission, true);
        };
        $this->authAnyCallBack = function($array = []) {
            foreach ($array as $permission) {
                if (\in_array($permission, $this->currentPermission ?? [], true)) {
                    return true;
                }
            }
            return false;
        };
        $this->errorCallBack = static function(
            /** @noinspection PhpUnusedParameterInspection */
            $key = null
        ) {
            return false;
        };
        // If the "traits" has "Constructors", then we call them.
        // Requisites.
        // 1- the method must be public or protected
        // 2- it must don't have arguments
        // 3- It must have the name of the trait. i.e. trait=MyTrait, method=MyTrait()
        $traits = get_declared_traits();
        $currentTraits = (array)class_uses($this);
        foreach ($traits as $trait) {
            $r = explode('\\', $trait);
            $name = end($r);
            if (!in_array($trait, $currentTraits, true)) {
                continue;
            }
            if (is_callable([$this, $name]) && method_exists($this, $name)) {
                $this->{$name}();
            }
        }
```

</details>

### `getInstance()`

It gets an instance of Bladeone or will create a new one. This function is useful if you want a singleton<br> **Example** ``` $blade=BladeOne::getInstance(); $blade=BladeOne::getInstance("templatepath","compilepath",BladeOne::MODE_AUTO,0); ```

```php
public static function getInstance($templatePath = null, $compiledPath = null, $mode = 0, $commentMode = 0): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$templatePath = null` | If null then it uses (caller_folder)/views |
| `$compiledPath = null` | If null then it uses (caller_folder)/compiles |
| `$mode = 0` | =[BladeOne::MODE_AUTO,BladeOne::MODE_DEBUG,BladeOne::MODE_FAST,BladeOne::MODE_SLOW][$i]<br> |
| `$commentMode = 0` | =[0,1,2][$i] <br> |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (self::$instance === null) {
            new self($templatePath, $compiledPath, $mode, $commentMode);
        }
        return self::$instance;
```

</details>

### `addControlStackChild()`

It adds a control to the stack<br> **Example:**<br> ``` $this->addControlStackChild('alert',['message'=>'hello']); ``` Updates `$this->controlStack[]`, `$this->controlStackParent`.

```php
public function addControlStackChild(string $name, array $args): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | the nametag of the stack |
| `array $args` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->controlStack[] = ['name' => $name, 'args' => $args, 'parent' => $this->controlStackParent];
        $this->controlStackParent = array_key_last($this->controlStack);
```

</details>

### `addControlStackSibling()`

Runs the addControlStackSibling operation. Updates `$this->controlStack[]`.

```php
public function addControlStackSibling(string $name, array $args): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $name` | See signature for accepted type and optional default. |
| `array $args` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$grandparent = $this->controlStack[$this->controlStackParent]['parent'];
        $this->controlStack[] = ['name' => $name, 'args' => $args, 'parent' => $grandparent];
```

</details>

### `closeControlStack()`

It returns the lastest control from the stack and removes it. Updates `$this->controlStackParent`.

```php
public function closeControlStack()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->controlStackParent = $this->controlStack[$this->controlStackParent]['parent'];
        return array_pop($this->controlStack);
```

</details>

### `closeControlStackParent()`

It removes the last parent and returns the new parent (the previous grandparent)<br> Usually this method and closeControlStack must return the same if every child was closed correctly. Updates `$this->controlStackParent`.

```php
public function closeControlStackParent()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$grandparent = $this->controlStack[$this->controlStackParent]['parent'];
        unset($this->controlStack[$this->controlStackParent]);
        $this->controlStackParent = $grandparent;
        return $this->controlStack[$this->controlStackParent];
```

</details>

### `lastControlStack()`

Returns `@end($this->controlStack)`.

```php
public function lastControlStack(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return @end($this->controlStack);
```

</details>

### `parentControlStack()`

Returns `$this->controlStack[$this->controlStackParent]`.

```php
public function parentControlStack(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->controlStack[$this->controlStackParent];
```

</details>

### `clearControlStack()`

It clears the whole control stack Updates `$this->controlStack`.

```php
public function clearControlStack(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->controlStack = [['name' => '', 'args' => [], 'parent' => 0]];
```

</details>

### `addMethod()`

It adds a new method<br> **Example:**<br> ``` $this->addMethod('compile','alert',static function(?string $expression=null) { return }); $this->addMethod('runtime','alert',function(?array $arguments=null) { return }); ``` Updates `$this->methods[$fullName]`. Returns this instance for chaining on the successful path.

```php
public function addMethod(string $type, string $name, callable $callable): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $type` | =['compile','runtime'][$i] if you want to add a compile method or a runtime method |
| `string $name` | the name of the method. Commonly it is in lowercase. |
| `callable $callable` | the callable method |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$fullName = $type . ucfirst($name);
        $this->methods[$fullName] = $callable;
        return $this;
```

</details>

### `clearMethods()`

It clears all the methods defined. Updates `$this->methods`. Returns this instance for chaining on the successful path.

```php
public function clearMethods(): self
```

Return contract: `self`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->methods = [];
        return $this;
```

</details>

### `showError()`

Show an error in the web.

```php
public function showError($id, $text, $critic = false, $alwaysThrow = false): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$id` | Title of the error |
| `$text` | Message of the error |
| `$critic = false` | if true then the compilation is ended, otherwise it continues |
| `$alwaysThrow = false` | if true then it always throws a runtime exception. |

Return contract: `string`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

Direct effects visible in this implementation: output, process termination.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
\ob_get_clean();
        if ($this->throwOnError || $alwaysThrow || $critic === true) {
            throw new \RuntimeException("BladeOne Error [$id] $text");
        }
        $msg = "<div style='background-color: red; color: black; padding: 3px; border: solid 1px black;'>";
        $msg .= "BladeOne Error [$id]:<br>";
        $msg .= "<span style='color:white'>$text</span><br></div>\n";
        echo $msg;
        if ($critic) {
            die(1);
        }
        return $msg;
```

</details>

### `e()`

Escape HTML entities in a string.

```php
public static function e($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// Prevent "Deprecated: htmlentities(): Passing null to parameter #1 ($string) of type string is deprecated" message
        if (\is_null($value)) {
            return '';
        }
        if (\is_array($value) || \is_object($value)) {
            return \htmlentities(\print_r($value, true), ENT_QUOTES, 'UTF-8', false);
        }
        if (\is_numeric($value)) {
            $value = (string)$value;
        }
        return \htmlentities($value, ENT_QUOTES, 'UTF-8', false);
```

</details>

### `convertArgCallBack()`

Returns `$k . "='$v' "`.

```php
protected static function convertArgCallBack($k, $v): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$k` | See signature for accepted type and optional default. |
| `$v` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $k . "='$v' ";
```

</details>

### `format()`

Runs the format operation.

```php
public function format($variable, $format = null): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$variable` | * @param string|null     $format |
| `$format = null` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($variable instanceof \DateTime) {
            $format = $format ?? 'Y/m/d';
            return $variable->format($format);
        }
        $format = $format ?? '%s';
        return sprintf($format, $variable);
```

</details>

### `wrapPHP()`

It converts a text into a php code with echo<br> **Example:**<br> ``` $this->wrapPHP('$hello'); // "< ?php echo $this->e($hello); ? >" $this->wrapPHP('$hello',''); // < ?php echo $this->e($hello); ? > $this->wrapPHP('$hello','',false); // < ?php echo $hello; ? > $this->wrapPHP('"hello"'); // "< ?php echo $this->e("hello"); ? >" $this->wrapPHP('hello()'); // "< ?php echo $this->e(hello()); ? >" ``` Uses `isQuoted()`, `e()`.

```php
public function wrapPHP($input, $quote = '"', $parse = true): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$input` | The input value |
| `$quote = '"'` | The quote used (to quote the result) |
| `$parse = true` | If the result will be parsed or not. If false then it's returned without $this->e |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($input === null) {
            return 'null';
        }
        if (strpos($input, '(') !== false && !$this->isQuoted($input)) {
            if ($parse) {
                return $quote . $this->phpTagEcho . '$this->e(' . $input . ');?>' . $quote;
            }
            return $quote . $this->phpTagEcho . $input . ';?>' . $quote;
        }
        if (strpos($input, '$') === false) {
            if ($parse) {
                return self::enq($input);
            }
            return $input;
        }
        if ($parse) {
            return $quote . $this->phpTagEcho . '$this->e(' . $input . ');?>' . $quote;
        }
        return $quote . $this->phpTagEcho . $input . ';?>' . $quote;
```

</details>

### `isQuoted()`

Returns true if the text is surrounded by quotes (double or single quote)

```php
public function isQuoted($text): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$text` | * @return bool |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$text || strlen($text) < 2) {
            return false;
        }
        if ($text[0] === '"' && substr($text, -1) === '"') {
            return true;
        }
        return ($text[0] === "'" && substr($text, -1) === "'");
```

</details>

### `enq()`

Escape HTML entities in a string.

```php
public static function enq($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (\is_array($value) || \is_object($value)) {
            return \htmlentities(\print_r($value, true), ENT_NOQUOTES, 'UTF-8', false);
        }
        return \htmlentities($value ?? '', ENT_NOQUOTES, 'UTF-8', false);
```

</details>

### `addInclude()`

Runs the addInclude operation. Uses `directive()`, `stripParentheses()`, `runChild()`.

```php
public function addInclude($view, $alias = null): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$view` | example "folder.template" |
| `$alias = null` | example "mynewop". If null then it uses the name of the template. |

Return contract: `void`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!isset($alias)) {
            $alias = \explode('.', $view);
            $alias = \end($alias);
        }
        $this->directive($alias, function($expression) use ($view) {
            $expression = $this->stripParentheses($expression) ?: '[]';
            return "$this->phpTag echo \$this->runChild('$view', $expression); ?>";
        });
```

</details>

### `directive()`

Register a handler for custom directives. Updates `$this->customDirectives[$name]`, `$this->customDirectivesRT[$name]`.

```php
public function directive($name, callable $handler): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$name` | * @param callable $handler |
| `callable $handler` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->customDirectives[$name] = $handler;
        $this->customDirectivesRT[$name] = false;
```

</details>

### `stripParentheses()`

Strip the parentheses from the given expression.

```php
public function stripParentheses($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (\is_null($expression)) {
            return '';
        }
        if (static::startsWith($expression, '(')) {
            $expression = \substr($expression, 1, -1);
        }
        return $expression;
```

</details>

### `startsWith()`

Determine if a given string starts with a given substring.

```php
public static function startsWith($haystack, $needles): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$haystack` | * @param string|array $needles |
| `$needles` | * @return bool |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ((array)$needles as $needle) {
            if ($needle != '') {
                if (\function_exists('mb_strpos')) {
                    if ($haystack !== null && \mb_strpos($haystack, $needle) === 0) {
                        return true;
                    }
                } elseif ($haystack !== null && \strpos($haystack, $needle) === 0) {
                    return true;
                }
            }
        }
        return false;
```

</details>

### `setIsCompiled()`

If false then the file is not compiled, and it is executed directly from the memory.<br> By default the value is true<br> It also sets the mode to MODE_SLOW Updates `$this->isCompiled`. Uses `setMode()`. Returns this instance for chaining on the successful path.

```php
public function setIsCompiled($bool = false): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$bool = false` | * @return BladeOne |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->isCompiled = $bool;
        if (!$bool) {
            $this->setMode(self::MODE_SLOW);
        }
        return $this;
```

</details>

### `setPackageName()`

Runs the setPackageName operation. Updates `$this->packageName`. Returns this instance for chaining on the successful path.

```php
public function setPackageName(string $packageName): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $packageName` | See signature for accepted type and optional default. |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->packageName = $packageName;
        return $this;
```

</details>

### `setPath()`

It sets the template and compile path (without trailing slash). <p>Example:setPath("somefolder","otherfolder"); Updates `$this->templatePath`, `$this->compiledPath`.

```php
public function setPath($templatePath, $compiledPath): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$templatePath` | If null then it uses the current path /views folder |
| `$compiledPath` | If null then it uses the current path /views folder |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($templatePath === null) {
            $templatePath = \getcwd() . '/views';
        }
        if ($compiledPath === null) {
            $compiledPath = \getcwd() . '/compiles';
        }
        $this->templatePath = (is_array($templatePath)) ? $templatePath : [$templatePath];
        $this->compiledPath = $compiledPath;
```

</details>

### `getAliasClasses()`

Returns `$this->aliasClasses`.

```php
public function getAliasClasses(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->aliasClasses;
```

</details>

### `setAliasClasses()`

Runs the setAliasClasses operation. Updates `$this->aliasClasses`.

```php
public function setAliasClasses($aliasClasses): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$aliasClasses` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->aliasClasses = $aliasClasses;
```

</details>

### `addAliasClasses()`

Runs the addAliasClasses operation. Updates `$this->aliasClasses[$aliasName]`.

```php
public function addAliasClasses($aliasName, $classWithNS): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$aliasName` | * @param string $classWithNS |
| `$classWithNS` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->aliasClasses[$aliasName] = $classWithNS;
```

</details>

### `setAuth()`

Authentication. Sets with a user,role and permission Updates `$this->currentUser`, `$this->currentRole`, `$this->currentPermission`.

```php
public function setAuth($user = '', $role = null, $permission = []): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$user = ''` | * @param null   $role |
| `$role = null` | * @param array  $permission |
| `$permission = []` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->currentUser = $user;
        $this->currentRole = $role;
        $this->currentPermission = $permission;
```

</details>

### `runString()`

run the blade engine. It returns the result of the code. Uses `compileString()`, `showError()`, `postRun()`.

```php
public function runString($string, $data = []): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$string` | HTML to parse |
| `$data = []` | It is an associative array with the datas to display. |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$php = $this->compileString($string);
        $obLevel = \ob_get_level();
        \ob_start();
        \extract($data, EXTR_SKIP);
        $previousError = \error_get_last();
        try {
            @eval('?' . '>' . $php);
        } catch (Exception $e) {
            while (\ob_get_level() > $obLevel) {
                \ob_end_clean();
            }
            throw $e;
        } catch (\Throwable $e) { // PHP >= 7
            while (\ob_get_level() > $obLevel) {
                \ob_end_clean();
            }
            $this->showError('runString', $e->getMessage() . ' ' . $e->getCode(), true);
            return '';
        }
        $lastError = \error_get_last(); // PHP 5.6
        if ($previousError != $lastError && $lastError['type'] == E_PARSE) {
            while (\ob_get_level() > $obLevel) {
                \ob_end_clean();
            }
            $this->showError('runString', $lastError['message'] . ' ' . $lastError['type'], true);
            return '';
        }
        return $this->postRun(\ob_get_clean());
```

</details>

### `compileString()`

Compile the given Blade template contents. Updates `$this->footer`. Uses `storeVerbatimBlocks()`, `parseToken()`, `restoreVerbatimBlocks()`.

```php
public function compileString($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$result = '';
        if (\strpos($value, '@verbatim') !== false) {
            $value = $this->storeVerbatimBlocks($value);
        }
        $this->footer = [];
        // Here we will loop through all the tokens returned by the Zend lexer and
        // parse each one into the corresponding valid PHP. We will then have this
        // template as the correctly rendered PHP that can be rendered natively.
        foreach (\token_get_all($value) as $token) {
            $result .= \is_array($token) ? $this->parseToken($token) : $token;
        }
        if (!empty($this->verbatimBlocks)) {
            $result = $this->restoreVerbatimBlocks($result);
        }
        // If there are any footer lines that need to get added to a template we will
        // add them here at the end of the template. This gets used mainly for the
        // template inheritance via the extends keyword that should be appended.
        if (\count($this->footer) > 0) {
            $result = \ltrim($result, PHP_EOL)
                . PHP_EOL . \implode(PHP_EOL, \array_reverse($this->footer));
        }
        return $result;
```

</details>

### `storeVerbatimBlocks()`

Store the verbatim blocks and replace them with a temporary placeholder. Updates `$this->verbatimBlocks[]`.

```php
protected function storeVerbatimBlocks($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return \preg_replace_callback('/(?<!@)@verbatim(.*?)@endverbatim/s', function($matches) {
            $this->verbatimBlocks[] = $matches[1];
            return $this->verbatimPlaceholder;
        }, $value);
```

</details>

### `parseToken()`

Parse the tokens from the template.

```php
protected function parseToken($token): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$token` | Declared parameter. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
[$id, $content] = $token;
        if ($id == T_INLINE_HTML) {
            foreach ($this->compilers as $type) {
                $content = $this->{"compile$type"}($content);
            }
        }
        return $content;
```

</details>

### `restoreVerbatimBlocks()`

Replace the raw placeholders with the original code stored in the raw blocks. Updates `$this->verbatimBlocks`.

```php
protected function restoreVerbatimBlocks($result): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$result` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$result = \preg_replace_callback('/' . \preg_quote($this->verbatimPlaceholder) . '/', function() {
            return \array_shift($this->verbatimBlocks);
        }, $result);
        $this->verbatimBlocks = [];
        return $result;
```

</details>

### `relative()`

Returns `$this->assetDict[$relativeWeb] ?? ($this->relativePath . $relativeWeb)`.

```php
public function relative($relativeWeb): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$relativeWeb` | . Example img/images.jpg |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->assetDict[$relativeWeb] ?? ($this->relativePath . $relativeWeb);
```

</details>

### `addAssetDict()`

It adds an alias to the link of the resources.<br> addAssetDict('name','url/res.jpg')<br> addAssetDict(['name'=>'url/res.jpg','name2'=>'url/res2.jpg']); Updates `$this->assetDict`, `$this->assetDict[$name]`.

```php
public function addAssetDict($name, $url = ''): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$name` | example 'css/style.css', you could also add an array |
| `$url = ''` | example https://www.web.com/style.css' |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (\is_array($name)) {
            $this->assetDict = \array_merge($this->assetDict, $name);
        } else {
            $this->assetDict[$name] = $url;
        }
```

</details>

### `compilePush()`

Compile the push statements into valid PHP.

```php
public function compilePush($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "\$this->startPush$expression; ?>";
```

</details>

### `compilePushOnce()`

Compile the push statements into valid PHP.

```php
public function compilePushOnce($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$key = '$__pushonce__' . \trim(\substr($expression, 2, -2));
        return $this->phpTag . "if(!isset($key)): $key=1;  \$this->startPush$expression; ?>";
```

</details>

### `compilePrepend()`

Compile the push statements into valid PHP.

```php
public function compilePrepend($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "\$this->startPush$expression; ?>";
```

</details>

### `startPush()`

Start injecting content into a push section. Updates `$this->pushStack[]`. Uses `extendPush()`.

```php
public function startPush($section, $content = ''): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$section` | * @param string $content |
| `$content = ''` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($content === '') {
            if (\ob_start()) {
                $this->pushStack[] = $section;
            }
        } else {
            $this->extendPush($section, $content);
        }
```

</details>

### `extendPush()`

Append content to a given push section. Updates `$this->pushes[$section]`, `$this->pushes[$section][$this->renderCount]`, `$this->pushes[$section][$this->renderCount]`.

```php
protected function extendPush($section, $content): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$section` | * @param string $content |
| `$content` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!isset($this->pushes[$section])) {
            $this->pushes[$section] = []; // start an empty section
        }
        if (!isset($this->pushes[$section][$this->renderCount])) {
            $this->pushes[$section][$this->renderCount] = $content;
        } else {
            $this->pushes[$section][$this->renderCount] .= $content;
        }
```

</details>

### `startPrepend()`

Start injecting content into a push section. Uses `extendPush()`.

```php
public function startPrepend($section, $content = ''): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$section` | * @param string $content |
| `$content = ''` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($content === '') {
            if (\ob_start()) {
                \array_unshift($this->pushStack[], $section);
            }
        } else {
            $this->extendPush($section, $content);
        }
```

</details>

### `stopPush()`

Stop injecting content into a push section. Uses `showError()`, `extendPush()`.

```php
public function stopPush(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (empty($this->pushStack)) {
            $this->showError('stopPush', 'Cannot end a section without first starting one', true);
        }
        $last = \array_pop($this->pushStack);
        $this->extendPush($last, \ob_get_clean());
        return $last;
```

</details>

### `stopPrepend()`

Stop injecting content into a push section. Uses `showError()`, `extendStartPush()`.

```php
public function stopPrepend(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (empty($this->pushStack)) {
            $this->showError('stopPrepend', 'Cannot end a section without first starting one', true);
        }
        $last = \array_shift($this->pushStack);
        $this->extendStartPush($last, \ob_get_clean());
        return $last;
```

</details>

### `extendStartPush()`

Append content to a given push section. Updates `$this->pushes[$section]`, `$this->pushes[$section][$this->renderCount]`, `$this->pushes[$section][$this->renderCount]`.

```php
protected function extendStartPush($section, $content): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$section` | * @param string $content |
| `$content` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!isset($this->pushes[$section])) {
            $this->pushes[$section] = []; // start an empty section
        }
        if (!isset($this->pushes[$section][$this->renderCount])) {
            $this->pushes[$section][$this->renderCount] = $content;
        } else {
            $this->pushes[$section][$this->renderCount] = $content . $this->pushes[$section][$this->renderCount];
        }
```

</details>

### `yieldPushContent()`

Get the string contents of a push section.

```php
public function yieldPushContent($section, $default = ''): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$section` | the name of the section |
| `$default = ''` | the default name of the section is not found. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($section === null || $section === '') {
            return $default;
        }
        if ($section[-1] === '*') {
            $keys = array_keys($this->pushes);
            $findme = rtrim($section, '*');
            $result = "";
            foreach ($keys as $key) {
                if (strpos($key, $findme) === 0) {
                    $result .= \implode(\array_reverse($this->pushes[$key]));
                }
            }
            return $result;
        }
        if (!isset($this->pushes[$section])) {
            return $default;
        }
        return \implode(\array_reverse($this->pushes[$section]));
```

</details>

### `splitForeach()`

Get the string contents of a push section.

```php
public function splitForeach($each = 1, $splitText = ',', $splitEnd = ''): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$each = 1` | if "int", then it split the foreach every $each numbers.<br> |
| `$splitText = ','` | * @param string     $splitEnd |
| `$splitEnd = ''` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$loopStack = static::last($this->loopsStack); // array(7) { ["index"]=> int(0) ["remaining"]=> int(6) ["count"]=> int(5) ["first"]=> bool(true) ["last"]=> bool(false) ["depth"]=> int(1) ["parent"]=> NULL }
        if (($loopStack['index']) == $loopStack['count'] - 1) {
            return $splitEnd;
        }
        $eachN = 0;
        if (is_numeric($each)) {
            $eachN = $each;
        } elseif (strlen($each) > 1) {
            if ($each[0] === 'c') {
                $eachN = round($loopStack['count'] / substr($each, 1));
            }
        } else {
            $eachN = PHP_INT_MAX;
        }
        if (($loopStack['index'] + 1) % $eachN === 0) {
            return $splitText;
        }
        return '';
```

</details>

### `last()`

Return the last element in an array passing a given truth test.

```php
public static function last($array, ?callable $callback = null, $default = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$array` | * @param callable|null $callback |
| `?callable $callback = null` | * @param mixed         $default |
| `$default = null` | * @return mixed |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (\is_null($callback)) {
            return empty($array) ? static::value($default) : \end($array);
        }
        return static::first(\array_reverse($array), $callback, $default);
```

</details>

### `value()`

Returns `$value instanceof Closure ? $value() : $value`.

```php
public static function value($value)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return mixed |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $value instanceof Closure ? $value() : $value;
```

</details>

### `first()`

Return the first element in an array passing a given truth test.

```php
public static function first($array, ?callable $callback = null, $default = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$array` | * @param callable|null $callback |
| `?callable $callback = null` | * @param mixed         $default |
| `$default = null` | * @return mixed |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (\is_null($callback)) {
            return empty($array) ? static::value($default) : \reset($array);
        }
        foreach ($array as $key => $value) {
            if ($callback($key, $value)) {
                return $value;
            }
        }
        return static::value($default);
```

</details>

### `__call()`

Runs the __call operation. Uses `registerIfStatement()`, `showError()`.

```php
public function __call($name, $args)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$name` | * @param        $args [] |
| `$args` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

Source PHPDoc declares: `BadMethodCallException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($name === 'if') {
            return $this->registerIfStatement($args[0] ?? null, $args[1] ?? null);
        }
        $this->showError('call', "function $name is not defined<br>", true, true);
        return '';
```

</details>

### `registerIfStatement()`

Register an "if" statement directive. Updates `$this->conditions[$name]`. Uses `directive()`, `stripParentheses()`, `check()`.

```php
public function registerIfStatement($name, callable $callback): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$name` | * @param callable $callback |
| `callable $callback` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->conditions[$name] = $callback;
        $this->directive($name, function($expression) use ($name) {
            $tmp = $this->stripParentheses($expression);
            return $expression !== ''
                ? $this->phpTag . " if (\$this->check('$name', $tmp)): ?>"
                : $this->phpTag . " if (\$this->check('$name')): ?>";
        });
        $this->directive('else' . $name, function($expression) use ($name) {
            $tmp = $this->stripParentheses($expression);
            return $expression !== ''
                ? $this->phpTag . " elseif (\$this->check('$name', $tmp)): ?>"
                : $this->phpTag . " elseif (\$this->check('$name')): ?>";
        });
        $this->directive('end' . $name, function() {
            return $this->phpTag . ' endif; ?>';
        });
        return '';
```

</details>

### `check()`

Returns `\call_user_func($this->conditions[$name], ...$parameters)`.

```php
public function check($name, ...$parameters): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$name` | * @param array  $parameters |
| `...$parameters` | * @return bool |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return \call_user_func($this->conditions[$name], ...$parameters);
```

</details>

### `includeWhen()`

Runs the includeWhen operation. Uses `runChild()`.

```php
public function includeWhen($bool = false, $view = '', $value = []): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$bool = false` | * @param string $view  name of the view |
| `$view = ''` | name of the view |
| `$value = []` | arrays of values |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($bool) {
            return $this->runChild($view, $value);
        }
        return '';
```

</details>

### `runChild()`

Macro of function run. Runchild backups the operations, so it is ideal to run as a child process without intervining with other processes. Updates `$this->variables`, `$this->controlStack`, `$this->sectionStack`, `$this->loopsStack`. Uses `showError()`, `runInternal()`.

```php
public function runChild($view, $variables = []): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$view` | See signature for accepted type and optional default. |
| `$variables = []` | * @return string |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (\is_array($variables)) {
            if ($this->includeScope) {
                $backup = $this->variables;
            } else {
                $backup = null;
            }
            $newVariables = \array_merge($this->variables, $variables);
            $backupControlStack = $this->controlStack;
            $backupSectionStack = $this->sectionStack;
            $backupLookStack = $this->loopsStack;
        } else {
            $this->showError('run/include', "RunChild: Include/run variables should be defined as array ['idx'=>'value']", true);
            return '';
        }
        $r = $this->runInternal($view, $newVariables, false, $this->isRunFast);
        if ($backup !== null) {
            $this->variables = $backup;
        }
        $this->controlStack = $backupControlStack;
        $this->sectionStack = $backupSectionStack;
        $this->loopsStack = $backupLookStack;
        return $r;
```

</details>

### `runInternal()`

run the blade engine. It returns the result of the code. Updates `$this->currentView`, `$this->variables`, `$this->variablesGlobal`, `$this->variables`, `$this->fileName`, `$this->fileName`, `$this->isRunFast`. Uses `evalComposer()`, `compile()`, `postRun()`, `evaluateText()`, `evaluatePath()`, `getCompiledFile()`.

```php
protected function runInternal(string $view, $variables = [], $forced = false, $runFast = false): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $view` | * @param array  $variables |
| `$variables = []` | * @param bool   $forced  if true then it recompiles no matter if the compiled file exists or not. |
| `$forced = false` | if true then it recompiles no matter if the compiled file exists or not. |
| `$runFast = false` | if true then the code is not compiled neither checked, and it runs directly the compiled |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->currentView = $view;
        if (@\count($this->composerStack)) {
            $this->evalComposer($view);
        }
        if (@\count($this->variablesGlobal) > 0) {
            $this->variables = \array_merge($variables, $this->variablesGlobal);
            //$this->variablesGlobal = []; // used so we delete it.
        } else {
            $this->variables = $variables;
        }
        if (!$runFast) {
            // a) if the "compile" is forced then we compile the original file, then save the file.
            // b) if the "compile" is not forced then we read the datetime of both file, and we compared.
            // c) in both cases, if the compiled doesn't exist then we compile.
            if ($view) {
                $this->fileName = $view;
            }
            $result = $this->compile($view, $forced);
            if (!$this->isCompiled) {
                return $this->postRun($this->evaluateText($result, $this->variables));
            }
        } elseif ($view) {
            $this->fileName = $view;
        }
        $this->isRunFast = $runFast;
        return $this->postRun($this->evaluatePath($this->getCompiledFile(), $this->variables));
```

</details>

### `evalComposer()`

Runs the evalComposer operation. Updates `$this->mode`. Uses `wildCardComparison()`, `methodExistsStatic()`, `showError()`.

```php
protected function evalComposer($view): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$view` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($this->composerStack as $viewKey => $fn) {
            if ($this->wildCardComparison($view, $viewKey)) {
                if (is_callable($fn)) {
                    $fn($this);
                } elseif ($this->methodExistsStatic($fn, 'composer')) {
                    // if the method exists statically then $fn is the class and 'composer' is the name of the method
                    $fn::composer($this);
                } elseif (is_object($fn) || class_exists($fn)) {
                    // if $fn is an object, or it is a class and the class exists.
                    $instance = (is_object($fn)) ? $fn : new $fn();
                    if (method_exists($instance, 'composer')) {
                        // and the method exists inside the instance.
                        $instance->composer($this);
                    } else {
                        if ($this->mode === self::MODE_DEBUG) {
                            $this->showError('evalComposer', "BladeOne: composer() added an incorrect method [$fn]", true, true);
                            return;
                        }
                        $this->showError('evalComposer', 'BladeOne: composer() added an incorrect method', true, true);
                        return;
                    }
                } else {
                    $this->showError('evalComposer', 'BladeOne: composer() added an incorrect method', true, true);
                }
            }
        }
```

</details>

### `wildCardComparison()`

It compares with wildcards (*) and returns true if both strings are equals<br> The wildcards only works at the beginning and/or at the end of the string.<br> **Example:**<br>

```php
Text::wildCardComparison('abcdef','abc*'); // true Text::wildCardComparison('abcdef','*def'); // true Text::wildCardComparison('abcdef','*abc*'); // true Text::wildCardComparison('abcdef','*cde*'); // true Text::wildCardComparison('abcdef','*cde'); // false
 ```

```php
protected function wildCardComparison($text, $textWithWildcard): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$text` | * @param string|null $textWithWildcard |
| `$textWithWildcard` | Declared parameter. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (($textWithWildcard === null || $textWithWildcard === '')
            || strpos($textWithWildcard, '*') === false
        ) {
            // if the text with wildcard is null or empty, or it contains two ** or it contains no * then..
            return $text == $textWithWildcard;
        }
        if ($textWithWildcard === '*' || $textWithWildcard === '**') {
            return true;
        }
        $c0 = $textWithWildcard[0];
        $c1 = substr($textWithWildcard, -1);
        $textWithWildcardClean = str_replace('*', '', $textWithWildcard);
        $p0 = strpos($text, $textWithWildcardClean);
        if ($p0 === false) {
            // no matches.
            return false;
        }
        if ($c0 === '*' && $c1 === '*') {
            // $textWithWildcard='*asasasas*'
            return true;
        }
        if ($c1 === '*') {
            // $textWithWildcard='asasasas*'
            return $p0 === 0;
        }
        // $textWithWildcard='*asasasas'
        $len = strlen($textWithWildcardClean);
        return (substr($text, -$len) === $textWithWildcardClean);
```

</details>

### `methodExistsStatic()`

Runs the methodExistsStatic operation.

```php
protected function methodExistsStatic($class, $method): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$class` | See signature for accepted type and optional default. |
| `$method` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
try {
            return (new \ReflectionMethod($class, $method))->isStatic();
        } catch (\ReflectionException $e) {
            return false;
        }
```

</details>

### `compile()`

Compile the view at the given path. Uses `getCompiledFile()`, `getTemplateFile()`, `compileString()`, `getFile()`, `compileCallBacks()`, `isExpired()`, `showError()`.

```php
public function compile($templateName = null, $forced = false)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$templateName = null` | The name of the template. Example folder.template |
| `$forced = false` | If the compilation will be forced (always compile) or not. |

Return contract: no explicit PHP return type.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$compiled = $this->getCompiledFile($templateName);
        $template = $this->getTemplateFile($templateName);
        if (!$this->isCompiled) {
            $contents = $this->compileString($this->getFile($template));
            $this->compileCallBacks($contents, $templateName);
            return $contents;
        }
        if ($forced || $this->isExpired($templateName)) {
            // compile the original file
            $contents = $this->compileString($this->getFile($template));
            $this->compileCallBacks($contents, $templateName);
            if ($this->optimize) {
                // removes space and tabs and replaces by a single space
                $contents = \preg_replace('/^ {2,}/m', ' ', $contents);
                $contents = \preg_replace('/^\t{2,}/m', ' ', $contents);
            }
            $ok = @\file_put_contents($compiled, $contents);
            if ($ok === false) {
                $this->showError(
                    'Compiling',
                    "Unable to save the file [$compiled]. Check the compile folder is defined and has the right permission"
                );
                return false;
            }
        }
        return true;
```

</details>

### `getCompiledFile()`

Get the full path of the compiled file. Updates `$this->mode`. Uses `getTemplateFile()`.

```php
public function getCompiledFile($templateName = ''): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$templateName = ''` | * @return string |

Return contract: `string`.

Direct exception construction: `\RuntimeException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$templateName = (empty($templateName)) ? $this->fileName : $templateName;
        $fullPath = $this->getTemplateFile($templateName);
        if ($fullPath == '') {
            throw new \RuntimeException('Template not found: ' . ($this->mode == self::MODE_DEBUG ? $this->templatePath[0] . '/' . $templateName : $templateName));
        }
        $style = $this->compileTypeFileName;
        if ($style === 'auto') {
            $style = 'sha1';
        }
        $hash = $style === 'md5' ? \md5($fullPath) : \sha1($fullPath);
        return $this->compiledPath . '/' . basename($templateName) . '_' . $hash . $this->compileExtension;
```

</details>

### `getMode()`

Get the mode of the engine.See BladeOne::MODE_* constants Updates `$this->mode`.

```php
public function getMode(): int
```

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (\defined('BLADEONE_MODE')) {
            $this->mode = BLADEONE_MODE;
        }
        return $this->mode;
```

</details>

### `setMode()`

Set the compile mode<br> Updates `$this->mode`.

```php
public function setMode($mode): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$mode` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->mode = $mode;
```

</details>

### `setCommentMode()`

It sets the comment mode<br> Updates `$this->commentMode`.

```php
public function setCommentMode(int $commentMode): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `int $commentMode` | =[0,1,2][$i] <br> |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->commentMode = $commentMode;
```

</details>

### `getTemplateFile()`

Get the full path of the template file. <p>Example: getTemplateFile('.abc.def')</p> Uses `locateTemplate()`.

```php
public function getTemplateFile($templateName = ''): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$templateName = ''` | template name. If not template is set then it uses the base template. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$templateName = (empty($templateName)) ? $this->fileName : $templateName;
        if (\strpos($templateName, '/') !== false) {
            return $this->locateTemplate($templateName); // it's a literal
        }
        $arr = \explode('.', $templateName);
        $c = \count($arr);
        if ($c == 1) {
            // it's in the root of the template folder.
            return $this->locateTemplate($templateName . $this->fileExtension);
        }
        $file = $arr[$c - 1];
        \array_splice($arr, $c - 1, $c - 1); // delete the last element
        $path = \implode('/', $arr);

        return $this->locateTemplate(PACKAGES . $path . '/' . $file . $this->fileExtension);
```

</details>

### `locateTemplate()`

Find template file with the given name in all template paths in the order the paths were written Updates `$this->notFoundPath`, `$this->notFoundPath`.

```php
protected function locateTemplate($name): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$name` | Filename of the template (without path) |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if(is_file($name)) {
            return $name;
        }
        $this->notFoundPath = '';
        foreach ($this->templatePath as $dir) {
            $path = $dir . DIRECTORY_SEPARATOR . $name;
            if (\is_file($path)) {
                return $path;
            }
            $this->notFoundPath .= $path . ",";
        }

        var_dump($this->templatePath);
        return '';
```

</details>

### `getFile()`

Get the contents of a file. Uses `showError()`.

```php
public function getFile($fullFileName): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$fullFileName` | It gets the content of a filename or returns ''. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (\is_file($fullFileName)) {
            return \file_get_contents($fullFileName);
        }
        $this->showError('getFile', "File does not exist at paths (separated by comma) [$this->notFoundPath] or permission denied");
        return '';
```

</details>

### `compileCallBacks()`

Runs the compileCallBacks operation.

```php
protected function compileCallBacks(&$contents, $templateName): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `&$contents` | See signature for accepted type and optional default. |
| `$templateName` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!empty($this->compileCallbacks)) {
            foreach ($this->compileCallbacks as $callback) {
                if (is_callable($callback)) {
                    $callback($contents, $templateName);
                }
            }
        }
```

</details>

### `isExpired()`

Determine if the view has expired. Updates `$this->mode`. Uses `getCompiledFile()`, `getTemplateFile()`, `showError()`.

```php
public function isExpired($fileName): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$fileName` | * @return bool |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$compiled = $this->getCompiledFile($fileName);
        $template = $this->getTemplateFile($fileName);
        if (!\is_file($template)) {
            if ($this->mode == self::MODE_DEBUG) {
                $this->showError('Read file', 'Template not found :' . $this->fileName . " on file: $template", true);
            } else {
                $this->showError('Read file', 'Template not found :' . $this->fileName . "in path", true);
            }
        }
        // If the compiled file doesn't exist we will indicate that the view is expired
        // so that it can be re-compiled. Else, we will verify the last modification
        // of the views or compiler is newer than the compiled views.
        if (!$this->compiledPath || !\is_file($compiled)) {
            return true;
        }
        return \filemtime($compiled) < max(\filemtime($template), \filemtime(__FILE__));
```

</details>

### `evaluateText()`

Evaluates a text (string) using the current variables Uses `handleViewException()`.

```php
protected function evaluateText($content, $variables): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$content` | * @param array  $variables |
| `$variables` | * @return string |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
\ob_start();
        \extract($variables);
        // We'll evaluate the contents of the view inside a try/catch block, so we can
        // flush out any stray output that might get out before an error occurs or
        // an exception is thrown. This prevents any partial views from leaking.
        try {
            eval(' ?>' . $content . $this->phpTag);
        } catch (\Throwable $e) {
            $this->handleViewException($e);
        }
        return \ltrim(\ob_get_clean());
```

</details>

### `handleViewException()`

Handle a view exception.

```php
protected function handleViewException($e): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$e` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
\ob_get_clean();
        throw $e;
```

</details>

### `evaluatePath()`

Evaluates a compiled file using the current variables Uses `handleViewException()`.

```php
protected function evaluatePath($compiledFile, $variables): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$compiledFile` | full path of the compile file. |
| `$variables` | * @return string |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
\ob_start();
        // note, the variables are extracted locally inside this method,
        // they are not global variables :-3
        \extract($variables);
        // We'll evaluate the contents of the view inside a try/catch block, so we can
        // flush out any stray output that might get out before an error occurs or
        // an exception is thrown. This prevents any partial views from leaking.
        try {
            include $compiledFile;
        } catch (\Throwable $e) {
            $this->handleViewException($e);
        }
        return \ltrim(\ob_get_clean());
```

</details>

### `includeFirst()`

Runs the includeFirst operation. Uses `templateExist()`, `runChild()`.

```php
public function includeFirst($views = [], $value = []): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$views = []` | array of views |
| `$value = []` | * @return string |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($views as $view) {
            if ($this->templateExist($view)) {
                return $this->runChild($view, $value);
            }
        }
        return '';
```

</details>

### `templateExist()`

Returns true if the template exists. Otherwise, it returns false Uses `getTemplateFile()`.

```php
protected function templateExist($templateName): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$templateName` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$file = $this->getTemplateFile($templateName);
        return \is_file($file);
```

</details>

### `convertArg()`

Convert an array such as ["class1"=>"myclass","style="mystyle"] to class1='myclass' style='mystyle' string

```php
public function convertArg($array): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$array` | array to convert |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!\is_array($array)) {
            return $array;  // nothing to convert.
        }
        return \implode(' ', \array_map('BladeOne::convertArgCallBack', \array_keys($array), $array));
```

</details>

### `getCsrfToken()`

Returns the current token. if there is not a token then it generates a new one. It could require an open session. Updates `$this->csrf_token`. Uses `regenerateToken()`, `ipClient()`.

```php
public function getCsrfToken($fullToken = false, $tokenId = '_token'): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$fullToken = false` | It returns a token with the current ip. |
| `$tokenId = '_token'` | [optional] Name of the token. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->csrf_token == '') {
            $this->regenerateToken($tokenId);
        }
        if ($fullToken) {
            return $this->csrf_token . '|' . $this->ipClient();
        }
        return $this->csrf_token;
```

</details>

### `regenerateToken()`

Regenerates the csrf token and stores in the session. It requires an open session. Updates `$this->csrf_token`, `$this->csrf_token`. Uses `ipClient()`.

```php
public function regenerateToken($tokenId = '_token'): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$tokenId = '_token'` | [optional] Name of the token. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
try {
            $this->csrf_token = \bin2hex(\random_bytes(10));
        } catch (\Throwable $e) {
            $this->csrf_token = '123456789012345678901234567890'; // unable to generates a random token.
        }
        @$_SESSION[$tokenId] = $this->csrf_token . '|' . $this->ipClient();
```

</details>

### `ipClient()`

Runs the ipClient operation.

```php
public function ipClient()
```

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (
            isset($_SERVER['HTTP_X_FORWARDED_FOR'])
            && \preg_match('/^(d{1,3}).(d{1,3}).(d{1,3}).(d{1,3})$/', $_SERVER['HTTP_X_FORWARDED_FOR'])
        ) {
            return $_SERVER['HTTP_X_FORWARDED_FOR'];
        }
        return $_SERVER['REMOTE_ADDR'] ?? '';
```

</details>

### `csrfIsValid()`

Validates if the csrf token is valid or not.<br> It requires an open session. Updates `$this->csrf_token`, `$this->csrf_token`. Uses `ipClient()`, `regenerateToken()`.

```php
public function csrfIsValid($alwaysRegenerate = false, $tokenId = '_token'): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$alwaysRegenerate = false` | [optional] Default is false.<br> |
| `$tokenId = '_token'` | [optional] Name of the token. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (@$_SERVER['REQUEST_METHOD'] === 'POST' && $alwaysRegenerate === false) {
            $this->csrf_token = $_POST[$tokenId] ?? null; // ping pong the token.
            return $this->csrf_token . '|' . $this->ipClient() === ($_SESSION[$tokenId] ?? null);
        }
        if ($this->csrf_token == '' || $alwaysRegenerate) {
            // if not token then we generate a new one
            $this->regenerateToken($tokenId);
        }
        return true;
```

</details>

### `yieldSection()`

Stop injecting content into a section and return its contents. Uses `stopSection()`.

```php
public function yieldSection(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$sc = $this->stopSection();
        return $this->sections[$sc] ?? null;
```

</details>

### `stopSection()`

Stop injecting content into a section. Updates `$this->sections[$last]`. Uses `showError()`, `extendSection()`.

```php
public function stopSection($overwrite = false): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$overwrite = false` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (empty($this->sectionStack)) {
            $this->showError('stopSection', 'Cannot end a section without first starting one.', true, true);
        }
        $last = \array_pop($this->sectionStack);
        if ($overwrite) {
            $this->sections[$last] = \ob_get_clean();
        } else {
            $this->extendSection($last, \ob_get_clean());
        }
        return $last;
```

</details>

### `extendSection()`

Append content to a given section. Updates `$this->sections[$section]`.

```php
protected function extendSection($section, $content): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$section` | * @param string $content |
| `$content` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (isset($this->sections[$section])) {
            $content = \str_replace($this->PARENTKEY, $content, $this->sections[$section]);
        }
        $this->sections[$section] = $content;
```

</details>

### `dump()`

Runs the dump operation.

```php
public function dump($object, bool $jsconsole = false): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$object` | * @param bool  $jsconsole |
| `bool $jsconsole = false` | * @return void |

Return contract: `void`.

Source PHPDoc declares: `\JsonException`. Refer to the implementation below for the actual branches.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$jsconsole) {
            echo '<pre>';
            \var_dump($object);
            echo '</pre>';
        } else {
            /** @noinspection BadExpressionStatementJS */
            /** @noinspection JSVoidFunctionReturnValueUsed */
            echo '<script>console.log(' . \json_encode($object, JSON_THROW_ON_ERROR) . ')</script>';
        }
```

</details>

### `startSection()`

Start injecting content into a section. Updates `$this->sectionStack[]`. Uses `extendSection()`.

```php
public function startSection($section, $content = ''): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$section` | * @param string $content |
| `$content = ''` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($content === '') {
            \ob_start() && $this->sectionStack[] = $section;
        } else {
            $this->extendSection($section, $content);
        }
```

</details>

### `appendSection()`

Stop injecting content into a section and append it. Updates `$this->sections[$last]`, `$this->sections[$last]`. Uses `showError()`.

```php
public function appendSection(): string
```

Return contract: `string`.

Source PHPDoc declares: `InvalidArgumentException`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (empty($this->sectionStack)) {
            $this->showError('appendSection', 'Cannot end a section without first starting one.', true, true);
        }
        $last = \array_pop($this->sectionStack);
        if (isset($this->sections[$last])) {
            $this->sections[$last] .= \ob_get_clean();
        } else {
            $this->sections[$last] = \ob_get_clean();
        }
        return $last;
```

</details>

### `with()`

Returns `$this->share($varname, $value)`.

```php
public function with($varname, $value = null): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$varname` | It is the name of the variable or, it is an associative array |
| `$value = null` | * @return $this |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->share($varname, $value);
```

</details>

### `share()`

Adds a global variable. If **$varname** is an array then it merges all the values. **Example:** ``` $this->share('variable',10.5); $this->share('variable2','hello'); // or we could add the two variables as: $this->share(['variable'=>10.5,'variable2'=>'hello']); ``` Updates `$this->variablesGlobal`, `$this->variablesGlobal[$varname]`. Returns this instance for chaining on the successful path.

```php
public function share($varname, $value = null): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$varname` | It is the name of the variable, or it is an associative array |
| `$value = null` | * @return $this |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (is_array($varname)) {
            $this->variablesGlobal = \array_merge($this->variablesGlobal, $varname);
        } else {
            $this->variablesGlobal[$varname] = $value;
        }
        return $this;
```

</details>

### `yieldContent()`

Get the string contents of a section.

```php
public function yieldContent($section, $default = ''): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$section` | * @param string $default |
| `$default = ''` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (isset($this->sections[$section])) {
            return \str_replace($this->PARENTKEY, $default, $this->sections[$section]);
        }
        return $default;
```

</details>

### `extend()`

Register a custom Blade compiler. Updates `$this->extensions[]`.

```php
public function extend(callable $compiler): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $compiler` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->extensions[] = $compiler;
```

</details>

### `directiveRT()`

Register a handler for custom directives for run at runtime Updates `$this->customDirectives[$name]`, `$this->customDirectivesRT[$name]`.

```php
public function directiveRT($name, callable $handler): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$name` | * @param callable $handler |
| `callable $handler` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->customDirectives[$name] = $handler;
        $this->customDirectivesRT[$name] = true;
```

</details>

### `setEscapedContentTags()`

Sets the escaped content tags used for the compiler. Uses `setContentTags()`.

```php
public function setEscapedContentTags($openTag, $closeTag): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$openTag` | * @param string $closeTag |
| `$closeTag` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->setContentTags($openTag, $closeTag, true);
```

</details>

### `getContentTags()`

Returns `$this->getTags()`.

```php
public function getContentTags(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->getTags();
```

</details>

### `setContentTags()`

Sets the content tags used for the compiler.

```php
public function setContentTags($openTag, $closeTag, $escaped = false): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$openTag` | * @param string $closeTag |
| `$closeTag` | * @param bool   $escaped |
| `$escaped = false` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$property = ($escaped === true) ? 'escapedTags' : 'contentTags';
        $this->{$property} = [\preg_quote($openTag), \preg_quote($closeTag)];
```

</details>

### `getTags()`

Gets the tags used for the compiler.

```php
protected function getTags($escaped = false): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$escaped = false` | * @return array |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$tags = $escaped ? $this->escapedTags : $this->contentTags;
        return \array_map('stripcslashes', $tags);
```

</details>

### `getEscapedContentTags()`

Returns `$this->getTags(true)`.

```php
public function getEscapedContentTags(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->getTags(true);
```

</details>

### `setInjectResolver()`

Sets the function used for resolving classes with inject. Updates `$this->injectResolver`.

```php
public function setInjectResolver(callable $function): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $function` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->injectResolver = $function;
```

</details>

### `getFileExtension()`

Returns `$this->fileExtension`.

```php
public function getFileExtension(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->fileExtension;
```

</details>

### `setFileExtension()`

Set the file extension for the template files. It must include the leading dot e.g. ".blade.php" Updates `$this->fileExtension`.

```php
public function setFileExtension($fileExtension): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$fileExtension` | Example: .prefix.ext |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->fileExtension = $fileExtension;
```

</details>

### `getCompiledExtension()`

Returns `$this->compileExtension`.

```php
public function getCompiledExtension(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->compileExtension;
```

</details>

### `setCompiledExtension()`

Set the file extension for the compiled files. Including the leading dot for the extension is required, e.g. ".bladec" Updates `$this->compileExtension`.

```php
public function setCompiledExtension($fileExtension): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$fileExtension` | See signature for accepted type and optional default. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->compileExtension = $fileExtension;
```

</details>

### `getCompileTypeFileName()`

Returns `$this->compileTypeFileName`.

```php
public function getCompileTypeFileName(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->compileTypeFileName;
```

</details>

### `setCompileTypeFileName()`

It determines how the compiled filename will be called.<br> * **auto** (default mode) the mode is "sha1"<br> * **sha1** the filename is converted into a sha1 hash (it's the slow method, but it is safest)<br> * **md5** the filename is converted into a md5 hash (it's faster than sha1, and it uses less space)<br> Updates `$this->compileTypeFileName`. Returns this instance for chaining on the successful path.

```php
public function setCompileTypeFileName(string $compileTypeFileName): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $compileTypeFileName` | =['auto','sha1','md5'][$i] |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->compileTypeFileName = $compileTypeFileName;
        return $this;
```

</details>

### `addLoop()`

Add new loop to the stack. Updates `$this->loopsStack[]`.

```php
public function addLoop($data): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$data` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$length = \is_countable($data) || $data instanceof Countable ? \count($data) : null;
        $parent = static::last($this->loopsStack);
        $this->loopsStack[] = [
            'index' => -1,
            'iteration' => 0,
            'remaining' => isset($length) ? $length + 1 : null,
            'count' => $length,
            'first' => true,
            'even' => true,
            'odd' => false,
            'last' => isset($length) ? $length == 1 : null,
            'depth' => \count($this->loopsStack) + 1,
            'parent' => $parent ? (object)$parent : null,
        ];
```

</details>

### `incrementLoopIndices()`

Increment the top loop's indices.

```php
public function incrementLoopIndices(): object
```

Return contract: `object`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$c = \count($this->loopsStack) - 1;
        $loop = &$this->loopsStack[$c];
        $loop['index']++;
        $loop['iteration']++;
        $loop['first'] = $loop['index'] == 0;
        $loop['even'] = $loop['index'] % 2 == 0;
        $loop['odd'] = !$loop['even'];
        if (isset($loop['count'])) {
            $loop['remaining']--;
            $loop['last'] = $loop['index'] == $loop['count'] - 1;
        }
        return (object)$loop;
```

</details>

### `popLoop()`

Pop a loop from the top of the loop stack.

```php
public function popLoop(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
\array_pop($this->loopsStack);
```

</details>

### `getFirstLoop()`

Returns `($last = static::last($this->loopsStack)) ? (object)$last : null`.

```php
public function getFirstLoop(): ?object
```

Return contract: `?object`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ($last = static::last($this->loopsStack)) ? (object)$last : null;
```

</details>

### `renderEach()`

Get the rendered contents of a partial from a loop. Uses `runChild()`, `run()`.

```php
public function renderEach($view, $data, $iterator, $empty = 'raw|'): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$view` | * @param array  $data |
| `$data` | * @param string $iterator |
| `$iterator` | * @param string $empty |
| `$empty = 'raw&#124;'` | * @return string |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$result = '';
        if (\count($data) > 0) {
            // If is actually data in the array, we will loop through the data and append
            // an instance of the partial view to the final result HTML passing in the
            // iterated value of this data array, allowing the views to access them.
            foreach ($data as $key => $value) {
                $data = ['key' => $key, $iterator => $value];
                $result .= $this->runChild($view, $data);
            }
        } elseif (static::startsWith($empty, 'raw|')) {
            $result = \substr($empty, 4);
        } else {
            $result = $this->run($empty);
        }
        return $result;
```

</details>

### `run()`

Run the blade engine. It returns the result of the code. Updates `$this->viewStack`, `$this->sections`. Uses `getMode()`, `showError()`, `runInternal()`.

```php
public function run($view = null, $variables = []): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$view = null` | The name of the cache. Ex: "folder.folder.view" ("/folder/folder/view.blade") |
| `$variables = []` | An associative arrays with the values to display. |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$mode = $this->getMode();
        if ($view === null) {
            $view = $this->viewStack;
        }
        $this->viewStack = null;
        if ($view === null) {
            $this->showError('run', 'BladeOne: view not set', true);
            return '';
        }
        $forced = ($mode & 1) !== 0; // mode=1 forced:it recompiles no matter if the compiled file exists or not.
        $runFast = ($mode & 2) !== 0; // mode=2 runfast: the code is not compiled neither checked, and it runs directly the compiled
        $this->sections = [];
        if ($mode == 3) {
            $this->showError('run', "we can't force and run fast at the same time", true);
        }
        return $this->runInternal($view, $variables, $forced, $runFast);
```

</details>

### `postRun()`

It executes a post run execution. It is used to display the stacks.

```php
protected function postRun(?string $string)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $string` | See signature for accepted type and optional default. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$string) {
            return $string;
        }
        if (strpos($string, $this->escapeStack0) === false) {
            // nothing to post run
            return $string;
        }
        $me = $this;
        // we returned the escape character.
        return preg_replace_callback('/' . $this->escapeStack0 . '\s?([A-Za-z0-9_:() ,*.@$]+)\s?' . $this->escapeStack1 . '/u',
            static function($matches) use ($me) {
                $l0 = strlen($me->escapeStack0);
                $l1 = strlen($me->escapeStack1);
                $item = trim(is_array($matches) ? substr($matches[0], $l0, -$l1) : substr($matches, $l0, -$l1));
                $items = explode(',', $item);
                return $me->yieldPushContent($items[0], $items[1] ?? null);
                //return is_array($r) ? $flagtxt . json_encode($r) : $flagtxt . $r;
            }, $string);
```

</details>

### `setView()`

It sets the current view<br> This value is cleared when it is used (method run).<br> **Example:**<br> ``` $this->setView('folder.view')->share(['var1'=>20])->run(); // or $this->run('folder.view',['var1'=>20]); ``` Updates `$this->viewStack`. Returns this instance for chaining on the successful path.

```php
public function setView($view): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$view` | * @return BladeOne |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->viewStack = $view;
        return $this;
```

</details>

### `composer()`

It injects a function, an instance, or a method class when a view is called.<br> It could be stacked.   If it sets null then it clears all definitions. **Example:**<br> ``` $this->composer('folder.view',function($bladeOne) { $bladeOne->share('newvalue','hi there'); }); $this->composer('folder.view','namespace1\namespace2\SomeClass'); // SomeClass must exist, and it must have the // method 'composer' $this->composer('folder.*',$instance); // $instance must have the method called 'composer' $this->composer(); // clear all composer. ``` Updates `$this->composerStack`, `$this->composerStack[$v]`, `$this->composerStack[$view]`. Returns this instance for chaining on the successful path.

```php
public function composer($view = null, $functionOrClass = null): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$view = null` | It could contain wildcards (*). Example: |
| `$functionOrClass = null` | * @return BladeOne |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($view === null && $functionOrClass === null) {
            $this->composerStack = [];
            return $this;
        }
        if (is_array($view)) {
            foreach ($view as $v) {
                $this->composerStack[$v] = $functionOrClass;
            }
        } else {
            $this->composerStack[$view] = $functionOrClass;
        }
        return $this;
```

</details>

### `startComponent()`

Start a component rendering process. Updates `$this->componentStack[]`, `$this->componentData[$this->currentComponent()]`, `$this->slots[$this->currentComponent()]`. Uses `currentComponent()`.

```php
public function startComponent($name, array $data = []): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$name` | * @param array  $data |
| `array $data = []` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (\ob_start()) {
            $this->componentStack[] = $name;
            $this->componentData[$this->currentComponent()] = $data;
            $this->slots[$this->currentComponent()] = [];
        }
```

</details>

### `currentComponent()`

Returns `\count($this->componentStack) - 1`.

```php
protected function currentComponent(): int
```

Return contract: `int`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return \count($this->componentStack) - 1;
```

</details>

### `renderComponent()`

Render the current component. Uses `runChild()`, `componentData()`.

```php
public function renderComponent(): string
```

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
//echo "<hr>render<br>";
        $name = \array_pop($this->componentStack);
        //return $this->runChild($name, $this->componentData());
        $cd = $this->componentData();
        $clean = array_keys($cd);
        $r = $this->runChild($name, $cd);
        // we clean variables defined inside the component (so they are garbaged when the component is used)
        foreach ($clean as $key) {
            unset($this->variables[$key]);
        }
        return $r;
```

</details>

### `componentData()`

Get the data for the given component.

```php
protected function componentData(): array
```

Return contract: `array`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$cs = count($this->componentStack);
        //echo "<hr>";
        //echo "<br>data:<br>";
        //var_dump($this->componentData);
        //echo "<br>datac:<br>";
        //var_dump(count($this->componentStack));
        return array_merge(
            $this->componentData[$cs],
            ['slot' => trim(ob_get_clean())],
            $this->slots[$cs]
        );
```

</details>

### `slot()`

Start the slot rendering process. Updates `$this->slots[$this->currentComponent()][$name]`, `$this->slots[$this->currentComponent()][$name]`, `$this->slotStack[$this->currentComponent()][]`. Uses `currentComponent()`.

```php
public function slot($name, $content = null): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$name` | * @param string|null $content |
| `$content = null` | * @return void |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (\count(\func_get_args()) === 2) {
            $this->slots[$this->currentComponent()][$name] = $content;
        } elseif (\ob_start()) {
            $this->slots[$this->currentComponent()][$name] = '';
            $this->slotStack[$this->currentComponent()][] = $name;
        }
```

</details>

### `endSlot()`

Save the slot content for rendering. Updates `$this->slots[$this->currentComponent()][$currentSlot]`. Uses `currentComponent()`.

```php
public function endSlot(): void
```

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
static::last($this->componentStack);
        $currentSlot = \array_pop(
            $this->slotStack[$this->currentComponent()]
        );
        $this->slots[$this->currentComponent()][$currentSlot] = \trim(\ob_get_clean());
```

</details>

### `getPhpTag()`

Returns `$this->phpTag`.

```php
public function getPhpTag(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag;
```

</details>

### `setPhpTag()`

Runs the setPhpTag operation. Updates `$this->phpTag`.

```php
public function setPhpTag($phpTag): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$phpTag` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->phpTag = $phpTag;
```

</details>

### `getCurrentUser()`

Returns `$this->currentUser`.

```php
public function getCurrentUser(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->currentUser;
```

</details>

### `setCurrentUser()`

Runs the setCurrentUser operation. Updates `$this->currentUser`.

```php
public function setCurrentUser($currentUser): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$currentUser` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->currentUser = $currentUser;
```

</details>

### `getCurrentRole()`

Returns `$this->currentRole`.

```php
public function getCurrentRole(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->currentRole;
```

</details>

### `setCurrentRole()`

Runs the setCurrentRole operation. Updates `$this->currentRole`.

```php
public function setCurrentRole($currentRole): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$currentRole` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->currentRole = $currentRole;
```

</details>

### `getCurrentPermission()`

Returns `$this->currentPermission`.

```php
public function getCurrentPermission(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->currentPermission;
```

</details>

### `setCurrentPermission()`

Runs the setCurrentPermission operation. Updates `$this->currentPermission`.

```php
public function setCurrentPermission($currentPermission): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$currentPermission` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->currentPermission = $currentPermission;
```

</details>

### `getBaseUrl()`

Returns `$this->baseUrl`.

```php
public function getBaseUrl(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->baseUrl;
```

</details>

### `setBaseUrl()`

It sets the base url and, it also calculates the relative path.<br> The base url defines the "root" of the project, not always the level of the domain, but it could be any folder.<br> This value is used to calculate the relativity of the resources, but it is also used to set the domain.<br> **Note:** The trailing slash is removed automatically if it's present.<br> **Note:** We should not use arguments or name of the script.<br> **Examples:**<br> ``` $this->setBaseUrl('http://domain.dom/myblog'); $this->setBaseUrl('http://domain.dom/corporate/erp'); $this->setBaseUrl('http://domain.dom/blog.php?args=20'); // avoid this one. $this->setBaseUrl('http://another.dom'); ``` Updates `$this->baseUrl`, `$this->baseDomain`, `$this->relativePath`, `$this->relativePath`, `$this->relativePath`. Uses `getCurrentUrlCalculated()`. Returns this instance for chaining on the successful path.

```php
public function setBaseUrl($baseUrl): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$baseUrl` | Example http://www.web.com/folder  https://www.web.com/folder/anotherfolder |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->baseUrl = \rtrim($baseUrl, '/'); // base with the url trimmed
        $this->baseDomain = @parse_url($this->baseUrl)['host'];
        $currentUrl = $this->getCurrentUrlCalculated();
        if ($currentUrl === '') {
            $this->relativePath = '';
            return $this;
        }
        if (\strpos($currentUrl, $this->baseUrl) === 0) {
            $part = \str_replace($this->baseUrl, '', $currentUrl);
            $numf = \substr_count($part, '/') - 1;
            $numf = ($numf > 10) ? 10 : $numf; // avoid overflow
            $this->relativePath = ($numf < 0) ? '' : \str_repeat('../', $numf);
        } else {
            $this->relativePath = '';
        }
        return $this;
```

</details>

### `getCurrentUrlCalculated()`

It gets the full current url calculated with the information sends by the user.<br> **Note:** If we set baseurl, then it always uses the baseurl as domain (it's safe).<br> **Note:** This information could be forged/faked by the end-user.<br> **Note:** It returns empty '' if it is called in a command line interface / non-web.<br> **Note:** It doesn't return the user and password.<br>

```php
public function getCurrentUrlCalculated($noArgs = false): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$noArgs = false` | if true then it excludes the arguments. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!isset($_SERVER['HTTP_HOST'], $_SERVER['REQUEST_URI'])) {
            return '';
        }
        $host = $this->baseDomain ?? $_SERVER['HTTP_HOST']; // <-- it could be forged!
        $link = (isset($_SERVER['HTTPS']) && $_SERVER['HTTPS'] === 'on' ? 'https' : 'http');
        $port = $_SERVER['SERVER_PORT'];
        $port2 = (($link === 'http' && $port === '80') || ($link === 'https' && $port === '443')) ? '' : ':' . $port;
        $link .= "://$host$port2$_SERVER[REQUEST_URI]";
        if ($noArgs) {
            $link = @explode('?', $link)[0];
        }
        return $link;
```

</details>

### `getRelativePath()`

Returns `$this->relativePath`.

```php
public function getRelativePath(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->relativePath;
```

</details>

### `getCanonicalUrl()`

Returns `$this->canonicalUrl ?? $this->getCurrentUrl()`.

```php
public function getCanonicalUrl(): ?string
```

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->canonicalUrl ?? $this->getCurrentUrl();
```

</details>

### `setCanonicalUrl()`

It sets the full canonical url.<br> **Example:** https://www.mysite.com/aaa/bb/php.php?aa=bb Updates `$this->canonicalUrl`. Returns this instance for chaining on the successful path.

```php
public function setCanonicalUrl($canonUrl = null): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$canonUrl = null` | * @return BladeOne |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->canonicalUrl = $canonUrl;
        return $this;
```

</details>

### `getCurrentUrl()`

It gets the full current url<br> **Example:** https://www.mysite.com/aaa/bb/php.php?aa=bb <ul> <li>It returns the $this->currentUrl if not null</li> <li>Otherwise, the url is calculated with the information sends by the user</li> </ul> Uses `getCurrentUrlCalculated()`.

```php
public function getCurrentUrl($noArgs = false): ?string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$noArgs = false` | if true then it ignores the arguments. |

Return contract: `?string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$link = $this->currentUrl ?? $this->getCurrentUrlCalculated();
        if ($noArgs) {
            $link = @explode('?', $link)[0];
        }
        return $link;
```

</details>

### `setCurrentUrl()`

It sets the full current url.<br> **Example:** https://www.mysite.com/aaa/bb/php.php?aa=bb **Note:** If the current url is not set, then the system could calculate the current url. Updates `$this->currentUrl`. Returns this instance for chaining on the successful path.

```php
public function setCurrentUrl($currentUrl = null): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$currentUrl = null` | * @return BladeOne |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->currentUrl = $currentUrl;
        return $this;
```

</details>

### `setOptimize()`

If true then it optimizes the result (it removes tab and extra spaces). Updates `$this->optimize`. Returns this instance for chaining on the successful path.

```php
public function setOptimize($bool = false): BladeOne
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$bool = false` | * @return BladeOne |

Return contract: `BladeOne`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->optimize = $bool;
        return $this;
```

</details>

### `setCanFunction()`

It sets the callback function for authentication. It is used by @can and @cannot Updates `$this->authCallBack`.

```php
public function setCanFunction(callable $fn): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $fn` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->authCallBack = $fn;
```

</details>

### `setAnyFunction()`

It sets the callback function for authentication. It is used by @canany Updates `$this->authAnyCallBack`.

```php
public function setAnyFunction(callable $fn): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $fn` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->authAnyCallBack = $fn;
```

</details>

### `setErrorFunction()`

It sets the callback function for errors. It is used by @error Updates `$this->errorCallBack`.

```php
public function setErrorFunction(callable $fn): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `callable $fn` | Declared parameter. |

Return contract: `void`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->errorCallBack = $fn;
```

</details>

### `getLoopStack()`

Returns `$this->loopsStack`.

```php
public function getLoopStack(): array
```

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->loopsStack;
```

</details>

### `addInsideQuote()`

It adds a string inside a quoted string<br> **example:**<br> ``` $this->addInsideQuote("'hello'"," world"); // 'hello world' $this->addInsideQuote("hello"," world"); // hello world ``` Uses `isQuoted()`.

```php
public function addInsideQuote($quoted, $newFragment): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$quoted` | See signature for accepted type and optional default. |
| `$newFragment` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->isQuoted($quoted)) {
            return substr($quoted, 0, -1) . $newFragment . substr($quoted, -1);
        }
        return $quoted . $newFragment;
```

</details>

### `isVariablePHP()`

Return true if the string is a php variable (it starts with $)

```php
public function isVariablePHP($text): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$text` | * @return bool |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$text || strlen($text) < 2) {
            return false;
        }
        return $text[0] === '$';
```

</details>

### `_ef()`

It's the same as "@_e", however it parses the text (using sprintf). If the operation fails then, it returns the original expression without translation. Uses `_e()`.

```php
public function _ef($phrase): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$phrase` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$argv = \func_get_args();
        $r = $this->_e($phrase);
        $argv[0] = $r; // replace the first argument with the translation.
        $result = @sprintf(...$argv);
        return !$result ? $r : $result;
```

</details>

### `_e()`

Tries to translate the word if it's in the array defined by BladeOneLang::$dictionary If the operation fails then, it returns the original expression without translation. Uses `missingTranslation()`.

```php
public function _e($phrase): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$phrase` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ((!\array_key_exists($phrase, static::$dictionary))) {
            $this->missingTranslation($phrase);
            return $phrase;
        }
        return static::$dictionary[$phrase];
```

</details>

### `missingTranslation()`

Log a missing translation into the file $this->missingLog.<br> If the file is not defined, then it doesn't write the log.

```php
protected function missingTranslation($txt): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$txt` | Message to write on. |

Return contract: `void`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$this->missingLog) {
            return; // if there is not a file assigned then it skips saving.
        }
        $fz = @\filesize($this->missingLog);
        if (\is_object($txt) || \is_array($txt)) {
            $txt = \print_r($txt, true);
        }
        // Rewrite file if more than 100000 bytes
        $mode = ($fz > 100000) ? 'w' : 'a';
        $fp = \fopen($this->missingLog, $mode);
        \fwrite($fp, $txt . "\n");
        \fclose($fp);
```

</details>

### `_n()`

if num is more than one then it returns the phrase in plural, otherwise the phrase in singular. Note: the translation should be as follows: $msg['Person']='Person' $msg=['Person']['p']='People' Uses `missingTranslation()`, `_e()`.

```php
public function _n($phrase, $phrases, $num = 0): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$phrase` | * @param string $phrases |
| `$phrases` | * @param int    $num |
| `$num = 0` | Declared parameter. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ((!\array_key_exists($phrase, static::$dictionary))) {
            $this->missingTranslation($phrase);
            return ($num <= 1) ? $phrase : $phrases;
        }
        return ($num <= 1) ? $this->_e($phrase) : $this->_e($phrases);
```

</details>

### `compileCanonical()`

Runs the compileCanonical operation. Uses `getCanonicalUrl()`.

```php
public function compileCanonical($expression = null): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression = null` | See signature for accepted type and optional default. |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return '<link rel="canonical" href="' . $this->phpTag
            . ' echo $this->getCanonicalUrl();?>" />';
```

</details>

### `compileBase()`

Runs the compileBase operation. Uses `getBaseUrl()`.

```php
public function compileBase($expression = null): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression = null` | See signature for accepted type and optional default. |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return '<base rel="canonical" href="' . $this->phpTag
            . ' echo $this->getBaseUrl() ;?>" />';
```

</details>

### `compileUse()`

Runs the compileUse operation. Uses `stripParentheses()`.

```php
protected function compileUse($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'use ' . $this->stripParentheses($expression) . '; ?>';
```

</details>

### `compileSwitch()`

Runs the compileSwitch operation. Updates `$this->firstCaseInSwitch`.

```php
protected function compileSwitch($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$this->switchCount++;
        $this->firstCaseInSwitch = true;
        return $this->phpTag . "switch $expression {";
```

</details>

### `compileDump()`

Runs the compileDump operation.

```php
protected function compileDump($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . "\$this->dump$expression;?>";
```

</details>

### `compileRelative()`

Runs the compileRelative operation.

```php
protected function compileRelative($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . "\$this->relative$expression;?>";
```

</details>

### `compileMethod()`

Runs the compileMethod operation. Uses `stripParentheses()`.

```php
protected function compileMethod($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$v = $this->stripParentheses($expression);
        return "<input type='hidden' name='_method' value='{$this->phpTag}echo $v; " . "?>'/>";
```

</details>

### `compilecsrf()`

Runs the compilecsrf operation.

```php
protected function compilecsrf($expression = null): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression = null` | See signature for accepted type and optional default. |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = $expression ?? "'_token'";
        return "<input type='hidden' name='$this->phpTag echo $expression; ?>' value='{$this->phpTag}echo \$this->csrf_token; " . "?>'/>";
```

</details>

### `compileDd()`

Runs the compileDd operation.

```php
protected function compileDd($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . "'<pre>'; var_dump$expression; echo '</pre>';?>";
```

</details>

### `compileCase()`

Execute the case tag. Updates `$this->firstCaseInSwitch`.

```php
protected function compileCase($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->firstCaseInSwitch) {
            $this->firstCaseInSwitch = false;
            return 'case ' . $expression . ': ?>';
        }
        return $this->phpTag . "case $expression: ?>";
```

</details>

### `compileWhile()`

Returns `$this->phpTag . "while$expression: ?>"`.

```php
protected function compileWhile($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "while$expression: ?>";
```

</details>

### `compileDefault()`

default tag used for switch/case Uses `showError()`.

```php
protected function compileDefault(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($this->firstCaseInSwitch) {
            return $this->showError('@default', '@switch without any @case', true);
        }
        return $this->phpTag . 'default: ?>';
```

</details>

### `compileEndSwitch()`

Runs the compileEndSwitch operation. Uses `showError()`.

```php
protected function compileEndSwitch(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
--$this->switchCount;
        if ($this->switchCount < 0) {
            return $this->showError('@endswitch', 'Missing @switch', true);
        }
        return $this->phpTag . '} // end switch ?>';
```

</details>

### `compileInject()`

Compile while statements into valid PHP. Uses `stripParentheses()`, `stripQuotes()`, `injectClass()`.

```php
protected function compileInject($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$ex = $this->stripParentheses($expression);
        $p0 = \strpos($ex, ',');
        if (!$p0) {
            $var = $this->stripQuotes($ex);
            $namespace = '';
        } else {
            $var = $this->stripQuotes(\substr($ex, 0, $p0));
            $namespace = $this->stripQuotes(\substr($ex, $p0 + 1));
        }
        return $this->phpTag . "\$$var = \$this->injectClass('$namespace', '$var'); ?>";
```

</details>

### `stripQuotes()`

Remove first and end quote from a quoted string of text

```php
public function stripQuotes($text)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$text` | * @return null|string|string[] |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$text || strlen($text) < 2) {
            return $text;
        }
        $text = trim($text);
        $p0 = $text[0];
        $p1 = \substr($text, -1);
        if ($p0 === $p1 && ($p0 === '"' || $p0 === "'")) {
            return \substr($text, 1, -1);
        }
        return $text;
```

</details>

### `compileExtensions()`

Execute the user defined extensions.

```php
protected function compileExtensions($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($this->extensions as $compiler) {
            $value = $compiler($value, $this);
        }
        return $value;
```

</details>

### `compileComments()`

Compile Blade comments into valid PHP.

```php
protected function compileComments($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$pattern = "/" . $this->contentTags[0] . "--(.*?)--" . $this->contentTags[1] . "/s";
        switch ($this->commentMode) {
            case 0:
                return \preg_replace($pattern, $this->phpTag . '/*$1*/ ?>', $value);
            case 1:
                return \preg_replace($pattern, '<!-- $1 -->', $value);
            default:
                return \preg_replace($pattern, '', $value);
        }
```

</details>

### `compileEchos()`

Compile Blade echos into valid PHP. Uses `getEchoMethods()`.

```php
protected function compileEchos($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ($this->getEchoMethods() as $method => $length) {
            $value = $this->$method($value);
        }
        return $value;
```

</details>

### `getEchoMethods()`

Get the echo methods in the proper order for compilation.

```php
protected function getEchoMethods(): array
```

Return contract: `array`.

Direct exception construction: `BadMethodCallException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$methods = [
            'compileRawEchos' => \strlen(\stripcslashes($this->rawTags[0])),
            'compileEscapedEchos' => \strlen(\stripcslashes($this->escapedTags[0])),
            'compileRegularEchos' => \strlen(\stripcslashes($this->contentTags[0])),
        ];
        \uksort($methods, static function($method1, $method2) use ($methods) {
            // Ensure the longest tags are processed first
            if ($methods[$method1] > $methods[$method2]) {
                return -1;
            }
            if ($methods[$method1] < $methods[$method2]) {
                return 1;
            }
            // Otherwise, give preference to raw tags (assuming they've overridden)
            if ($method1 === 'compileRawEchos') {
                return -1;
            }
            if ($method2 === 'compileRawEchos') {
                return 1;
            }
            if ($method1 === 'compileEscapedEchos') {
                return -1;
            }
            if ($method2 === 'compileEscapedEchos') {
                return 1;
            }
            throw new BadMethodCallException("Method [$method1] not defined");
        });
        return $methods;
```

</details>

### `compileComponents()`

Compile Blade components that start with "x-". Uses `compileComponents()`, `parseParams()`.

```php
protected function compileComponents($value)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | Declared parameter. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
/**
         * @param array $match
         *                    [0]=full expression with @ and parenthesis
         *                    [1]=Component name
         *                    [2]=parameters
         *                    [3]=...
         *                    [4]=content
         *
         * @return string
         */
        $callback = function($match) {
            if (static::contains($match[0], 'x-')) {
                $match[4] = $this->compileComponents($match[4]);
            }
            $paramsCompiled = $this->parseParams($match[2]);
            $str = "('components." . $match[1] . "'," . $paramsCompiled . ")";
            return self::compileComponent($str) . $match[4] . self::compileEndComponent();
        };
        return preg_replace_callback('/<x-([a-z0-9.-]+)(\s[^>]*)?(>((?:(?!<\/x-\1>).)*)<\/x-\1>|\/>)/ms', $callback, $value);
```

</details>

### `parseParams()`

Runs the parseParams operation.

```php
protected function parseParams($params): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$params` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
preg_match_all('/([a-z-0-9:]*?)\s*?=\s*?(.+?)(\s|$)/ms', $params, $matches);
        $paramsCompiled = [];
        foreach ($matches[1] as $i => $key) {
            $value = str_replace('"', '', $matches[2][$i]);
            //its php code
            if (self::startsWith($key, ':')) {
                $key = substr($key, 1);
                $paramsCompiled[] = '"' . $key . '"' . '=>' . $value;
                continue;
            }
            $paramsCompiled[] = '"' . $key . '"' . '=>' . '"' . $value . '"';
        }
        return '[' . implode(',', $paramsCompiled) . ']';
```

</details>

### `compileStatements()`

Compile Blade statements that start with "@". Uses `compileStatementClass()`, `compileStatementCustom()`, `stripParentheses()`, `autoruntime()`.

```php
protected function compileStatements($value)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | Declared parameter. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
/**
         * @param array $match
         *                    [0]=full expression with @ and parenthesis
         *                    [1]=expression without @ and argument
         *                    [2]=????
         *                    [3]=argument with parenthesis and without the first @
         *                    [4]=argument without parenthesis.
         *
         * @return mixed|string
         */
        $callback = function($match) {
            if (static::contains($match[1], '@')) {
                // @@escaped tag
                $match[0] = isset($match[3]) ? $match[1] . $match[3] : $match[1];
            } else {
                if (strpos($match[1], '::') !== false) {
                    // Someclass::method
                    return $this->compileStatementClass($match);
                }
                if (isset($this->customDirectivesRT[$match[1]])) {
                    if ($this->customDirectivesRT[$match[1]]) {
                        $match[0] = $this->compileStatementCustom($match);
                    } else {
                        $match[0] = \call_user_func(
                            $this->customDirectives[$match[1]],
                            $this->stripParentheses(static::get($match, 3))
                        );
                    }
                } else {
                    $nameMethod = 'compile' . \ucfirst($match[1]);
                    if (isset($this->methods[$nameMethod])) {
                        return $this->methods[$nameMethod](static::get($match, 3));
                    }
                    if (\method_exists($this, $nameMethod)) {
                        // it calls the function compile<name of the tag>
                        return $this->$nameMethod(static::get($match, 3));
                    }
                    $nameMethod = 'runtime' . \ucfirst($match[1]);
                    $m4 = $match[4] ?? '';
                    if (isset($this->methods[$nameMethod])) {
                        return $this->autoruntime($m4, $nameMethod);
                    }
                    if (\method_exists($this, $nameMethod)) {
                        return $this->autoruntime($m4, $nameMethod, true);
                    }
                    return $match[0];
                }
            }
            return isset($match[3]) ? $match[0] : $match[0] . $match[2];
        };
        /* return \preg_replace_callback('/\B@(@?\w+)([ \t]*)(\( ( (?>[^()]+) | (?3) )* \))?/x', $callback, $value); */
        return preg_replace_callback('/\B@(@?\w+(?:::\w+)?)([ \t]*)(\( ( (?>[^()]+) | (?3) )* \))?/x', $callback, $value);
```

</details>

### `autoruntime()`

This function generates a php code to run a runtime method. Uses `parseArgs()`, `wrapPHP()`.

```php
protected function autoruntime(?string $expression, string $nameFunction, $compileMethod = false): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `?string $expression` | the expression to add in the code.<br> |
| `string $nameFunction` | The name of the function. |
| `$compileMethod = false` | If the method is a compiled method, or it is a runtime method. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$args = $this->parseArgs($expression, ' ', '=', false);
        $argsV = '[';
        foreach ($args as $k => $v) {
            $argsV .= "'$k'=>$v,";
        }
        $argsV .= ']';
        if ($compileMethod) {
            return $this->wrapPHP("\$this->$nameFunction($argsV)", '', false);
        }
        return $this->wrapPHP("\$this->methods['$nameFunction']($argsV)", '', false);
```

</details>

### `contains()`

Determine if a given string contains a given substring.

```php
public static function contains($haystack, $needles): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$haystack` | * @param string|array $needles |
| `$needles` | * @return bool |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
foreach ((array)$needles as $needle) {
            if ($needle != '') {
                if (\function_exists('mb_strpos')) {
                    if (\mb_strpos($haystack, $needle) !== false) {
                        return true;
                    }
                } elseif (\strpos($haystack, $needle) !== false) {
                    return true;
                }
            }
        }
        return false;
```

</details>

### `compileStatementClass()`

Runs the compileStatementClass operation. Uses `fixNamespaceClass()`.

```php
protected function compileStatementClass($match): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$match` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (isset($match[3])) {
            return $this->phpTagEcho . $this->fixNamespaceClass($match[1]) . $match[3] . '; ?>';
        }
        return $this->phpTagEcho . $this->fixNamespaceClass($match[1]) . '(); ?>';
```

</details>

### `fixNamespaceClass()`

Util method to fix namespace of a class<br> Example: "SomeClass::method()" -> "\namespace\SomeClass::method()"<br>

```php
protected function fixNamespaceClass($text): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$text` | Declared parameter. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (strpos($text, '::') === false) {
            return $text;
        }
        $classPart = explode('::', $text, 2);
        if (isset($this->aliasClasses[$classPart[0]])) {
            $classPart[0] = $this->aliasClasses[$classPart[0]];
        }
        return $classPart[0] . '::' . $classPart[1];
```

</details>

### `compileStatementCustom()`

For compile custom directive at runtime. Uses `stripParentheses()`.

```php
protected function compileStatementCustom($match): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$match` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$v = $this->stripParentheses(static::get($match, 3));
        $v = ($v == '') ? '' : ',' . $v;
        return $this->phpTag . 'call_user_func($this->customDirectives[\'' . $match[1] . '\']' . $v . '); ?>';
```

</details>

### `get()`

Get an item from an array using "dot" notation.

```php
public static function get($array, $key, $default = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$array` | * @param string            $key |
| `$key` | * @param mixed             $default |
| `$default = null` | * @return mixed |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$accesible = \is_array($array) || $array instanceof ArrayAccess;
        if (!$accesible) {
            return static::value($default);
        }
        if (\is_null($key)) {
            return $array;
        }
        if (static::exists($array, $key)) {
            return $array[$key];
        }
        foreach (\explode('.', $key) as $segment) {
            if (static::exists($array, $segment)) {
                $array = $array[$segment];
            } else {
                return static::value($default);
            }
        }
        return $array;
```

</details>

### `exists()`

Determine if the given key exists in the provided array.

```php
public static function exists($array, $key): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$array` | * @param string|int        $key |
| `$key` | * @return bool |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($array instanceof ArrayAccess) {
            return $array->offsetExists($key);
        }
        return \array_key_exists($key, $array);
```

</details>

### `getArgs()`

Returns `$this->parseArgs($this->stripParentheses($expression), ' ')`.

```php
protected function getArgs($expression): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return array |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->parseArgs($this->stripParentheses($expression), ' ');
```

</details>

### `parseArgs()`

It separates a string using a separator and an identifier<br> It excludes quotes,double quotes and the "¬" symbol.<br> **Example**<br> ``` $this->parseArgs('a=2,b='a,b,c',d'); // ['a'=>'2','b'=>'a,b,c','d'=>null] $this->parseArgs('a=2,b=c,d'); // ['a'=>'2','b'=>'c','d'=>null] $this->parseArgs('a=2 b=c',' '); // ['a'=>'2','b'=>'c'] $this->parseArgs('a:2 b:c',' ',':'); // ['a'=>'2','b'=>'c'] ``` Note: parseArgs('a = 2 b = c',' '); with return 4 values instead of 2.

```php
public function parseArgs($text, $separator = ',', $assigment = '=', $emptyKey = true): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$text` | the text to separate |
| `$separator = ','` | the separator of arguments |
| `$assigment = '='` | the character used to assign a new value |
| `$emptyKey = true` | if the argument is without value, we return it as key (true) or value (false) ? |

Return contract: `array`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($text === null || $text === '') {
            return []; //nothing to convert.
        }
        $chars = $text; // str_split($text);
        $parts = [];
        $nextpart = '';
        $strL = strlen($chars);
        $stringArr = '"\'¬';
        $parenthesis = '([{';
        $parenthesisClose = ')]}';
        $insidePar = false;
        for ($i = 0; $i < $strL; $i++) {
            $char = $chars[$i];
            // we check if the character is a parenthesis.
            $pp = strpos($parenthesis, $char);
            if ($pp !== false) {
                // is a parenthesis, so we mark as inside a parenthesis.
                $insidePar = $parenthesisClose[$pp];
            }
            if ($char === $insidePar) {
                // we close the parenthesis.
                $insidePar = false;
            }
            if (strpos($stringArr, $char) !== false) { // if ($char === '"' || $char === "'" || $char === "¬") {
                // we found a string initializer
                $inext = strpos($text, $char, $i + 1);
                $inext = $inext === false ? $strL : $inext;
                $nextpart .= substr($text, $i, $inext - $i + 1);
                $i = $inext;
            } else {
                $nextpart .= $char;
            }
            if ($char === $separator && !$insidePar) {
                $parts[] = substr($nextpart, 0, -1);
                $nextpart = '';
            }
        }
        if ($nextpart !== '') {
            $parts[] = $nextpart;
        }
        $result = [];
        // duct taping for key= argument (it has a space). however, it doesn't work with key =argument
        /*
        foreach ($parts as $k=>$part) {
            if(substr($part,-1)===$assigment && isset($parts[$k+1])) {
                var_dump('ok');
                $parts[$k].=$parts[$k+1];
                unset($parts[$k+1]);
            }
        }
        */
        foreach ($parts as $part) {
            $part = trim($part);
            if ($part) {
                $char = $part[0];
                if (strpos($stringArr, $char) !== false) { // if ($char === '"' || $char === "'" || $char === "¬") {
                    if ($emptyKey) {
                        $result[$part] = null;
                    } else {
                        $result[] = $part;
                    }
                } else {
                    $r = explode($assigment, $part, 2);
                    if (count($r) === 2) {
                        // key=value.
                        $result[trim($r[0])] = trim($r[1]);
                    } elseif ($emptyKey) {
                        $result[trim($r[0])] = null;
                    } else {
                        $result[] = trim($r[0]);
                    }
                }
            }
        }
        return $result;
```

</details>

### `parseArgsOld()`

Runs the parseArgsOld operation.

```php
public function parseArgsOld($text, $separator = ','): array
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$text` | See signature for accepted type and optional default. |
| `$separator = ','` | See signature for accepted type and optional default. |

Return contract: `array`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($text === null || $text === '') {
            return []; //nothing to convert.
        }
        $chars = str_split($text);
        $parts = [];
        $nextpart = '';
        $strL = count($chars);
        /** @noinspection ForeachInvariantsInspection */
        for ($i = 0; $i < $strL; $i++) {
            $char = $chars[$i];
            if ($char === '"' || $char === "'") {
                $inext = strpos($text, $char, $i + 1);
                $inext = $inext === false ? $strL : $inext;
                $nextpart .= substr($text, $i, $inext - $i + 1);
                $i = $inext;
            } else {
                $nextpart .= $char;
            }
            if ($char === $separator) {
                $parts[] = substr($nextpart, 0, -1);
                $nextpart = '';
            }
        }
        if ($nextpart !== '') {
            $parts[] = $nextpart;
        }
        $result = [];
        foreach ($parts as $part) {
            $r = explode('=', $part, 2);
            $result[trim($r[0])] = count($r) === 2 ? trim($r[1]) : null;
        }
        return $result;
```

</details>

### `compileRawEchos()`

Compile the "raw" echo statements. Uses `compileEchoDefaults()`.

```php
protected function compileRawEchos($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$pattern = \sprintf('/(@)?%s\s*(.+?)\s*%s(\r?\n)?/s', $this->rawTags[0], $this->rawTags[1]);
        $callback = function($matches) {
            $whitespace = empty($matches[3]) ? '' : $matches[3] . $matches[3];
            return $matches[1] ? \substr(
                $matches[0],
                1
            ) : $this->phpTagEcho . $this->compileEchoDefaults($matches[2]) . '; ?>' . $whitespace;
        };
        return \preg_replace_callback($pattern, $callback, $value);
```

</details>

### `compileEchoDefaults()`

Compile the default values for the echo statement. Example: {{ $test or 'test2' }} compiles to {{ isset($test) ? $test : 'test2' }} Uses `fixNamespaceClass()`, `pipeDream()`.

```php
protected function compileEchoDefaults($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
// Source: https://www.php.net/manual/en/language.variables.basics.php
        $patternPHPVariableName = '\$[a-zA-Z_\x80-\xff][a-zA-Z0-9_\x80-\xff]*';
        $result = \preg_replace('/^(' . $patternPHPVariableName . ')\s+or\s+(.+?)$/s', 'isset($1) ? $1 : $2', $value);
        if (!$this->pipeEnable) {
            return $this->fixNamespaceClass($result);
        }
        return $this->pipeDream($this->fixNamespaceClass($result));
```

</details>

### `pipeDream()`

It converts a string separated by pipes | into a filtered expression.<br> If the method exists (as directive), then it is used<br> If the method exists (in this class) then it is used<br> Otherwise, it uses a global function.<br> If you want to escape the "|", then you could use "/|"<br> **Note:** It only works if $this->pipeEnable=true and by default it is false<br> **Example:**<br> ``` $this->pipeDream('$name | strtolower | substr:0,4'); // strtolower(substr($name ,0,4) $this->pipeDream('$name| getMode') // $this->getMode($name) ```

```php
protected function pipeDream($result): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$result` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$array = preg_split('~\\\\.(*SKIP)(*FAIL)|\|~s', $result);
        $c = count($array) - 1; // base zero.
        if ($c === 0) {
            return $result;
        }
        $prev = '';
        for ($i = 1; $i <= $c; $i++) {
            $r = @explode(':', $array[$i], 2);
            $fnName = trim($r[0]);
            $fnNameF = $fnName[0]; // first character
            if ($fnNameF === '"' || $fnNameF === '\'' || $fnNameF === '$' || is_numeric($fnNameF)) {
                $fnName = '!isset(' . $array[0] . ') ? ' . $fnName . ' : ';
            } elseif (isset($this->customDirectives[$fnName])) {
                $fnName = '$this->customDirectives[\'' . $fnName . '\']';
            } elseif (method_exists($this, $fnName)) {
                $fnName = '$this->' . $fnName;
            }
            $hasArgument = count($r) === 2;
            if ($i === 1) {
                $prev = $fnName . '(' . $array[0];
                if ($hasArgument) {
                    $prev .= ',' . $r[1];
                }
                $prev .= ')';
            } else {
                $prev = $fnName . '(' . $prev;
                if ($hasArgument) {
                    $prev .= ',' . $r[1] . ')';
                } else {
                    $prev .= ')';
                }
            }
        }
        return $prev;
```

</details>

### `compileRegularEchos()`

Compile the "regular" echo statements. {{ }} Uses `compileEchoDefaults()`.

```php
protected function compileRegularEchos($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$pattern = \sprintf('/(@)?%s\s*(.+?)\s*%s(\r?\n)?/s', $this->contentTags[0], $this->contentTags[1]);
        $callback = function($matches) {
            $whitespace = empty($matches[3]) ? '' : $matches[3] . $matches[3];
            $wrapped = \sprintf($this->echoFormat, $this->compileEchoDefaults($matches[2]));
            return $matches[1] ? \substr($matches[0], 1) : $this->phpTagEcho . $wrapped . '; ?>' . $whitespace;
        };
        return \preg_replace_callback($pattern, $callback, $value);
```

</details>

### `compileEscapedEchos()`

Compile the escaped echo statements. {!! !!} Uses `compileEchoDefaults()`.

```php
protected function compileEscapedEchos($value): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$value` | * @return string |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$pattern = \sprintf('/(@)?%s\s*(.+?)\s*%s(\r?\n)?/s', $this->escapedTags[0], $this->escapedTags[1]);
        $callback = function($matches) {
            $whitespace = empty($matches[3]) ? '' : $matches[3] . $matches[3];
            return $matches[1] ? $matches[0] : $this->phpTag
                . \sprintf($this->echoFormat, $this->compileEchoDefaults($matches[2])) . '; ?>'
                . $whitespace;
            //return $matches[1] ? $matches[0] : $this->phpTag
            // . 'echo static::e(' . $this->compileEchoDefaults($matches[2]) . '); ? >' . $whitespace;
        };
        return \preg_replace_callback($pattern, $callback, $value);
```

</details>

### `compileEach()`

Compile the "@each" tag into valid PHP.

```php
protected function compileEach($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . "\$this->renderEach$expression; ?>";
```

</details>

### `compileSet()`

Runs the compileSet operation. Uses `stripParentheses()`.

```php
protected function compileSet($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
//$segments = \explode('=', \preg_replace("/[()\\\']/", '', $expression));
        $segments = \explode('=', $this->stripParentheses($expression));
        $value = (\count($segments) >= 2) ? '=@' . implode('=', array_slice($segments, 1)) : '++';
        return $this->phpTag . \trim($segments[0]) . $value . ';?>';
```

</details>

### `compileYield()`

Compile the yield statements into valid PHP.

```php
protected function compileYield($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . "\$this->yieldContent$expression; ?>";
```

</details>

### `compileShow()`

Compile the show statements into valid PHP. Uses `yieldSection()`.

```php
protected function compileShow(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . '$this->yieldSection(); ?>';
```

</details>

### `compileSection()`

Compile the section statements into valid PHP.

```php
protected function compileSection($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "\$this->startSection$expression; ?>";
```

</details>

### `compileAppend()`

Compile the append statements into valid PHP. Uses `appendSection()`.

```php
protected function compileAppend(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . '$this->appendSection(); ?>';
```

</details>

### `compileAuth()`

Compile the auth statements into valid PHP. Updates `$this->currentRole`. Uses `stripParentheses()`.

```php
protected function compileAuth($expression = ''): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression = ''` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$role = $this->stripParentheses($expression);
        if ($role == '') {
            return $this->phpTag . 'if(isset($this->currentUser)): ?>';
        }
        return $this->phpTag . "if(isset(\$this->currentUser) && \$this->currentRole==$role): ?>";
```

</details>

### `compileElseAuth()`

Compile the elseauth statements into valid PHP. Updates `$this->currentRole`. Uses `stripParentheses()`.

```php
protected function compileElseAuth($expression = ''): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression = ''` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$role = $this->stripParentheses($expression);
        if ($role == '') {
            return $this->phpTag . 'else: ?>';
        }
        return $this->phpTag . "elseif(isset(\$this->currentUser) && \$this->currentRole==$role): ?>";
```

</details>

### `compileEndAuth()`

Compile the end-auth statements into valid PHP.

```php
protected function compileEndAuth(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `compileCan()`

Runs the compileCan operation. Uses `stripParentheses()`.

```php
protected function compileCan($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$v = $this->stripParentheses($expression);
        return $this->phpTag . 'if (call_user_func($this->authCallBack,' . $v . ')): ?>';
```

</details>

### `compileElseCan()`

Compile the else statements into valid PHP. Uses `stripParentheses()`.

```php
protected function compileElseCan($expression = ''): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression = ''` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$v = $this->stripParentheses($expression);
        if ($v) {
            return $this->phpTag . 'elseif (call_user_func($this->authCallBack,' . $v . ')): ?>';
        }
        return $this->phpTag . 'else: ?>';
```

</details>

### `compileCannot()`

Runs the compileCannot operation. Uses `stripParentheses()`.

```php
protected function compileCannot($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$v = $this->stripParentheses($expression);
        return $this->phpTag . 'if (!call_user_func($this->authCallBack,' . $v . ')): ?>';
```

</details>

### `compileElseCannot()`

Compile the elsecannot statements into valid PHP. Uses `stripParentheses()`.

```php
protected function compileElseCannot($expression = ''): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression = ''` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$v = $this->stripParentheses($expression);
        if ($v) {
            return $this->phpTag . 'elseif (!call_user_func($this->authCallBack,' . $v . ')): ?>';
        }
        return $this->phpTag . 'else: ?>';
```

</details>

### `compileCanAny()`

Compile the canany statements into valid PHP. canany(['edit','write']) Uses `stripParentheses()`.

```php
protected function compileCanAny($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$role = $this->stripParentheses($expression);
        return $this->phpTag . 'if (call_user_func($this->authAnyCallBack,' . $role . ')): ?>';
```

</details>

### `compileElseCanAny()`

Compile the else statements into valid PHP. Uses `stripParentheses()`.

```php
protected function compileElseCanAny($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$role = $this->stripParentheses($expression);
        if ($role == '') {
            return $this->phpTag . 'else: ?>';
        }
        return $this->phpTag . 'elseif (call_user_func($this->authAnyCallBack,' . $role . ')): ?>';
```

</details>

### `compileGuest()`

Compile the guest statements into valid PHP. Uses `stripParentheses()`.

```php
protected function compileGuest($expression = null): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression = null` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($expression === null) {
            return $this->phpTag . 'if(!isset($this->currentUser)): ?>';
        }
        $role = $this->stripParentheses($expression);
        if ($role == '') {
            return $this->phpTag . 'if(!isset($this->currentUser)): ?>';
        }
        return $this->phpTag . "if(!isset(\$this->currentUser) || \$this->currentRole!=$role): ?>";
```

</details>

### `compileElseGuest()`

Compile the else statements into valid PHP. Uses `stripParentheses()`.

```php
protected function compileElseGuest($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$role = $this->stripParentheses($expression);
        if ($role == '') {
            return $this->phpTag . 'else: ?>';
        }
        return $this->phpTag . "elseif(!isset(\$this->currentUser) || \$this->currentRole!=$role): ?>";
```

</details>

### `compileEndGuest()`

Compile the end-auth statements into valid PHP.

```php
protected function compileEndGuest(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `compileEndsection()`

Compile the end-section statements into valid PHP. Uses `stopSection()`.

```php
protected function compileEndsection(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . '$this->stopSection(); ?>';
```

</details>

### `compileStop()`

Compile the stop statements into valid PHP. Uses `stopSection()`.

```php
protected function compileStop(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . '$this->stopSection(); ?>';
```

</details>

### `compileOverwrite()`

Compile the overwrite statements into valid PHP. Uses `stopSection()`.

```php
protected function compileOverwrite(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . '$this->stopSection(true); ?>';
```

</details>

### `compileUnless()`

Returns `$this->phpTag . "if ( ! $expression): ?>"`.

```php
protected function compileUnless($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "if ( ! $expression): ?>";
```

</details>

### `compileUser()`

Compile the User statements into valid PHP.

```php
protected function compileUser(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . "'" . $this->currentUser . "'; ?>";
```

</details>

### `compileEndunless()`

Compile the endunless statements into valid PHP.

```php
protected function compileEndunless(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `compileError()`

Runs the compileError operation. Uses `stripParentheses()`.

```php
protected function compileError($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$key = $this->stripParentheses($expression);
        return $this->phpTag . '$message = call_user_func($this->errorCallBack,' . $key . '); if ($message): ?>';
```

</details>

### `compileEndError()`

Compile the end-error statements into valid PHP.

```php
protected function compileEndError(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `compileElse()`

Returns `$this->phpTag . 'else: ?>'`.

```php
protected function compileElse(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'else: ?>';
```

</details>

### `compileFor()`

Returns `$this->phpTag . "for$expression: ?>"`.

```php
protected function compileFor($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "for$expression: ?>";
```

</details>

### `compileForeach()`

Compile the foreach statements into valid PHP. Uses `addLoop()`, `getFirstLoop()`, `incrementLoopIndices()`.

```php
protected function compileForeach($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
//\preg_match('/\( *(.*) * as *([^\)]*)/', $expression, $matches);
        if ($expression === null) {
            return '@foreach';
        }
        \preg_match('/\( *(.*) * as *([^)]*)/', $expression, $matches);
        $iteratee = \trim($matches[1]);
        $iteration = \trim($matches[2]);
        $initLoop = "\$__currentLoopData = $iteratee; \$this->addLoop(\$__currentLoopData);\$this->getFirstLoop();\n";
        $iterateLoop = '$loop = $this->incrementLoopIndices(); ';
        return $this->phpTag . "$initLoop foreach(\$__currentLoopData as $iteration): $iterateLoop ?>";
```

</details>

### `compileSplitForeach()`

Compile a split of a foreach cycle. Used for example when we want to separate limites each "n" elements.

```php
protected function compileSplitForeach($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . '$this::splitForeach' . $expression . '; ?>';
```

</details>

### `compileBreak()`

Compile the break statements into valid PHP.

```php
protected function compileBreak($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $expression ? $this->phpTag . "if$expression break; ?>" : $this->phpTag . 'break; ?>';
```

</details>

### `compileContinue()`

Compile the continue statements into valid PHP.

```php
protected function compileContinue($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $expression ? $this->phpTag . "if$expression continue; ?>" : $this->phpTag . 'continue; ?>';
```

</details>

### `compileForelse()`

Compile the forelse statements into valid PHP.

```php
protected function compileForelse($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$empty = '$__empty_' . ++$this->forelseCounter;
        return $this->phpTag . "$empty = true; foreach$expression: $empty = false; ?>";
```

</details>

### `compileIf()`

Returns `$this->phpTag . "if$expression: ?>"`.

```php
protected function compileIf($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "if$expression: ?>";
```

</details>

### `compileElseif()`

Returns `$this->phpTag . "elseif$expression: ?>"`.

```php
protected function compileElseif($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "elseif$expression: ?>";
```

</details>

### `compileEmpty()`

Compile the forelse statements into valid PHP.

```php
protected function compileEmpty($expression = ''): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression = ''` | empty if it's inside a for loop. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($expression == '') {
            $empty = '$__empty_' . $this->forelseCounter--;
            return $this->phpTag . "endforeach; if ($empty): ?>";
        }
        return $this->phpTag . "if (empty$expression): ?>";
```

</details>

### `compileHasSection()`

Returns `$this->phpTag . "if (! empty(trim(\$this->yieldContent$expression))): ?>"`.

```php
protected function compileHasSection($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "if (! empty(trim(\$this->yieldContent$expression))): ?>";
```

</details>

### `compileEndwhile()`

Compile the end-while statements into valid PHP.

```php
protected function compileEndwhile(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endwhile; ?>';
```

</details>

### `compileEndfor()`

Compile the end-for statements into valid PHP.

```php
protected function compileEndfor(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endfor; ?>';
```

</details>

### `compileEndforeach()`

Compile the end-for-each statements into valid PHP. Uses `popLoop()`, `getFirstLoop()`.

```php
protected function compileEndforeach(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endforeach; $this->popLoop(); $loop = $this->getFirstLoop(); ?>';
```

</details>

### `compileEndcan()`

Compile the end-can statements into valid PHP.

```php
protected function compileEndcan(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `compileEndcanany()`

Compile the end-can statements into valid PHP.

```php
protected function compileEndcanany(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `compileEndcannot()`

Compile the end-cannot statements into valid PHP.

```php
protected function compileEndcannot(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `compileEndif()`

Compile the end-if statements into valid PHP.

```php
protected function compileEndif(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `compileEndforelse()`

Compile the end-for-else statements into valid PHP.

```php
protected function compileEndforelse(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `compilePhp()`

Compile the raw PHP statements into valid PHP.

```php
protected function compilePhp($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $expression ? $this->phpTag . "$expression; ?>" : $this->phpTag;
```

</details>

### `compileEndphp()`

Returns `' ?>'`.

```php
protected function compileEndphp(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return ' ?>';
```

</details>

### `compileUnset()`

Compile the unset statements into valid PHP.

```php
protected function compileUnset($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "unset$expression; ?>";
```

</details>

### `compileExtends()`

Compile the extends statements into valid PHP. Updates `$this->footer[]`. Uses `stripParentheses()`, `runChild()`.

```php
protected function compileExtends($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = $this->stripParentheses($expression);
        // $_shouldextend avoids to runchild if it's not evaluated.
        // For example @if(something) @extends('aaa.bb') @endif()
        // If something is false then it's not rendered at the end (footer) of the script.
        $this->uidCounter++;
        $data = $this->phpTag . 'if (isset($_shouldextend[' . $this->uidCounter . '])) { echo $this->runChild(' . $expression . '); } ?>';
        $this->footer[] = $data;
        return $this->phpTag . '$_shouldextend[' . $this->uidCounter . ']=1; ?>';
```

</details>

### `compileParent()`

Returns `$this->PARENTKEY`.

```php
protected function compileParent(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->PARENTKEY;
```

</details>

### `compileInclude()`

Compile the include statements into valid PHP. Uses `stripParentheses()`, `runChild()`.

```php
protected function compileInclude($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = $this->stripParentheses($expression);
        return $this->phpTagEcho . '$this->runChild(' . $expression . '); ?>';
```

</details>

### `compileIncludeFast()`

It loads a compiled template and paste inside the code.<br> It uses more disk space, but it decreases the number of includes<br> Uses `stripParentheses()`, `stripQuotes()`, `getCompiledFile()`, `compile()`, `getFile()`.

```php
protected function compileIncludeFast($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

Source PHPDoc declares: `Exception`. Refer to the implementation below for the actual branches.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = $this->stripParentheses($expression);
        $ex = $this->stripParentheses($expression);
        $exp = \explode(',', $ex);
        $file = $this->stripQuotes($exp[0] ?? null);
        $fileC = $this->getCompiledFile($file);
        if (!@\is_file($fileC)) {
            // if the file doesn't exist then it's created
            $this->compile($file, true);
        }
        return $this->getFile($fileC);
```

</details>

### `compileIncludeIf()`

Compile the include statements into valid PHP.

```php
protected function compileIncludeIf($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'if ($this->templateExist' . $expression . ') echo $this->runChild' . $expression . '; ?>';
```

</details>

### `compileIncludeWhen()`

Compile the include statements into valid PHP. Uses `stripParentheses()`, `includeWhen()`.

```php
protected function compileIncludeWhen($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = $this->stripParentheses($expression);
        return $this->phpTagEcho . '$this->includeWhen(' . $expression . '); ?>';
```

</details>

### `compileIncludeFirst()`

Compile the includefirst statement Uses `stripParentheses()`, `includeFirst()`.

```php
protected function compileIncludeFirst($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = $this->stripParentheses($expression);
        return $this->phpTagEcho . '$this->includeFirst(' . $expression . '); ?>';
```

</details>

### `compileCompileStamp()`

Compile the {@}compilestamp statement. Uses `stripQuotes()`, `stripParentheses()`.

```php
protected function compileCompileStamp($expression)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | Declared parameter. |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = $this->stripQuotes($this->stripParentheses($expression));
        $expression = ($expression === '') ? 'Y-m-d H:i:s' : $expression;
        return date($expression);
```

</details>

### `compileViewName()`

compile the {@}viewname statement<br> {@}viewname('compiled') returns the full compiled path {@}viewname('template') returns the full template path {@}viewname('') returns the view name. Uses `stripQuotes()`, `stripParentheses()`, `getCompiledFile()`, `getTemplateFile()`.

```php
protected function compileViewName($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | Declared parameter. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = $this->stripQuotes($this->stripParentheses($expression));
        switch ($expression) {
            case 'compiled':
                return $this->getCompiledFile($this->fileName);
            case 'template':
                return $this->getTemplateFile($this->fileName);
            default:
                return $this->fileName;
        }
```

</details>

### `compileStack()`

Compile the stack statements into the content.

```php
protected function compileStack($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . " \$this->CompileStackFinal$expression; ?>";
```

</details>

### `CompileStackFinal()`

Returns `$this->escapeStack0 . $a . ',' . $b . $this->escapeStack1`.

```php
public function CompileStackFinal($a = null, $b = null): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$a = null` | See signature for accepted type and optional default. |
| `$b = null` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->escapeStack0 . $a . ',' . $b . $this->escapeStack1;
```

</details>

### `compileEndpush()`

Compile the endpush statements into valid PHP. Uses `stopPush()`.

```php
protected function compileEndpush(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . '$this->stopPush(); ?>';
```

</details>

### `compileEndpushOnce()`

Compile the endpushonce statements into valid PHP. Uses `stopPush()`.

```php
protected function compileEndpushOnce(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . '$this->stopPush(); endif; ?>';
```

</details>

### `compileEndPrepend()`

Compile the endpush statements into valid PHP. Uses `stopPrepend()`.

```php
protected function compileEndPrepend(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . '$this->stopPrepend(); ?>';
```

</details>

### `compileComponent()`

Compile the component statements into valid PHP.

```php
protected function compileComponent($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . " \$this->startComponent$expression; ?>";
```

</details>

### `compileEndComponent()`

Compile the end-component statements into valid PHP. Uses `renderComponent()`.

```php
protected function compileEndComponent(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . '$this->renderComponent(); ?>';
```

</details>

### `compileSlot()`

Compile the slot statements into valid PHP.

```php
protected function compileSlot($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . " \$this->slot$expression; ?>";
```

</details>

### `compileEndSlot()`

Compile the end-slot statements into valid PHP. Uses `endSlot()`.

```php
protected function compileEndSlot(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . ' $this->endSlot(); ?>';
```

</details>

### `compileAsset()`

Runs the compileAsset operation.

```php
protected function compileAsset($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = str_replace("('", "", $expression);
        $expression = str_replace("')", "", $expression);

        $url = HOSTNAME . $this->assetDict[0] . "/". $expression;
        return $this->phpTagEcho . "'$url'; ?>";
```

</details>

### `compileData()`

Runs the compileData operation.

```php
protected function compileData($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = str_replace("('", "", $expression);
        $expression = str_replace("')", "", $expression);
        $expression = str_replace("'", "", $expression);

        $args = explode(',', $expression);

        $file = $args[0];
        $type = $args[1];

        $path = HOSTNAME . "/awt_data/media/packages/$type/" . $this->packageName . "/$file";

        return $this->phpTagEcho . "'$path'; ?>";
```

</details>

### `compileResource()`

Runs the compileResource operation.

```php
protected function compileResource($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . '$this->resourceUrl' . $expression . '; ?>';
```

</details>

### `resourceUrl()`

Resolve a Resource alias at render time using this template's package context.

```php
public function resourceUrl(string $alias, bool $must = false): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `string $alias` | See signature for accepted type and optional default. |
| `bool $must = false` | See signature for accepted type and optional default. |

Return contract: `string`.

Direct exception construction: `\vfs\resource\exceptions\ResourceException`. Calls to collaborators can also propagate exceptions.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$context = $this->packageName;
        if (str_contains($alias, ':')) $context = explode(':', $alias, 2)[0];
        $resource = new \vfs\resource\Resource($context);
        $path = $resource->get($alias, $must);
        if ($path === null) return '';

        $root = rtrim(PACKAGES, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR;
        if (!str_starts_with($path, $root)) {
            throw new \vfs\resource\exceptions\ResourceException('Resource is outside the package root.');
        }
        $relative = substr($path, strlen($root));
        $segments = explode(DIRECTORY_SEPARATOR, $relative);
        $url = rtrim(HOSTNAME, '/') . '/awt_packages/' . implode('/', array_map('rawurlencode', $segments));
        return self::e($url);
```

</details>

### `compileUrl()`

Runs the compileUrl operation.

```php
protected function compileUrl($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$expression = str_replace("('", "", $expression);
        $expression = str_replace("')", "", $expression);

        $path = HOSTNAME . "/$expression";
        return $this->phpTagEcho . "'$path'; ?>";
```

</details>

### `compileJSon()`

Runs the compileJSon operation. Uses `stripParentheses()`.

```php
protected function compileJSon($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$parts = \explode(',', $this->stripParentheses($expression));
        $options = isset($parts[1]) ? \trim($parts[1]) : JSON_HEX_TAG | JSON_HEX_APOS | JSON_HEX_AMP | JSON_HEX_QUOT;
        $depth = isset($parts[2]) ? \trim($parts[2]) : 512;
        return $this->phpTagEcho . "json_encode($parts[0], $options, $depth); ?>";
```

</details>

### `compileChecked()`

Compile the checked statements into valid PHP.

```php
protected function compileChecked($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "if$expression echo 'checked'; ?>";
```

</details>

### `compileStyle()`

Returns `$this->phpTag . "echo 'class=\"'.\$this->runtimeStyle($expression).'\"' ?>"`.

```php
protected function compileStyle($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "echo 'class=\"'.\$this->runtimeStyle($expression).'\"' ?>";
```

</details>

### `compileClass()`

Runs the compileClass operation. Uses `runtimeStyle()`.

```php
protected function compileClass($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "echo 'class=\"'.\$this->runtimeStyle($expression).'\"'; ?>";
```

</details>

### `runtimeStyle()`

Runs the runtimeStyle operation.

```php
protected function runtimeStyle($expression = null, $separator = ' '): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression = null` | See signature for accepted type and optional default. |
| `$separator = ' '` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if ($expression === null) {
            return '';
        }
        if (!is_array($expression)) {
            $expression = [$expression];
        }
        $result = '';
        foreach ($expression as $k => $v) {
            if (is_numeric($k)) {
                $result .= $v . $separator;
            } elseif ($v) {
                $result .= $k . $separator;
            }
        }
        return trim($result);
```

</details>

### `compileSelected()`

Compile the selected statements into valid PHP.

```php
protected function compileSelected($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "if$expression echo 'selected'; ?>";
```

</details>

### `compileDisabled()`

Compile the disabled statements into valid PHP.

```php
protected function compileDisabled($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "if$expression echo 'disabled'; ?>";
```

</details>

### `compileReadonly()`

Compile the readonly statements into valid PHP.

```php
protected function compileReadonly($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "if$expression echo 'readonly'; ?>";
```

</details>

### `compileRequired()`

Compile the required statements into valid PHP.

```php
protected function compileRequired($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | * @return string |

Return contract: `string`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "if$expression echo 'required'; ?>";
```

</details>

### `compileIsset()`

Returns `$this->phpTag . "if(isset$expression): ?>"`.

```php
protected function compileIsset($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . "if(isset$expression): ?>";
```

</details>

### `compileEndIsset()`

Runs the compileEndIsset operation.

```php
protected function compileEndIsset(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `compileEndEmpty()`

Runs the compileEndEmpty operation.

```php
protected function compileEndEmpty(): string
```

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTag . 'endif; ?>';
```

</details>

### `injectClass()`

Resolve a given class using the injectResolver callable.

```php
protected function injectClass($className, $variableName = null)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$className` | * @param string|null $variableName |
| `$variableName = null` | * @return mixed |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (isset($this->injectResolver)) {
            return call_user_func($this->injectResolver, $className, $variableName);
        }
        $fullClassName = $className . "\\" . $variableName;
        return new $fullClassName();
```

</details>

### `compile_e()`

Used for @_e directive.

```php
protected function compile_e($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . "\$this->_e$expression; ?>";
```

</details>

### `compile_ef()`

Used for @_ef directive.

```php
protected function compile_ef($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . "\$this->_ef$expression; ?>";
```

</details>

### `compile_n()`

Used for @_n directive.

```php
protected function compile_n($expression): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$expression` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return $this->phpTagEcho . "\$this->_n$expression; ?>";
```

</details>

### `isCli()`

Returns `!http_response_code()`.

```php
public static function isCli(): bool
```

Return contract: `bool`.

Direct effects visible in this implementation: HTTP headers/status.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return !http_response_code();
```

</details>

### `getParameterCli()`

Runs the getParameterCli operation.

```php
public static function getParameterCli($key, $default = '', $set = true)
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$key` | See signature for accepted type and optional default. |
| `$default = ''` | is the defalut value is the parameter is set |
| `$set = true` | it is the value returned when the argument is set but there is no value assigned |

Return contract: no explicit PHP return type.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
global $argv;
        $p = array_search('-' . $key, $argv, true);
        if ($p === false) {
            return $default;
        }
        if (isset($argv[$p + 1])) {
            return self::removeTrailSlash($argv[$p + 1]);
        }
        return $set;
```

</details>

### `removeTrailSlash()`

Returns `rtrim($txt, '/\\')`.

```php
protected static function removeTrailSlash($txt): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$txt` | See signature for accepted type and optional default. |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
return rtrim($txt, '/\\');
```

</details>

### `colorLog()`

Runs the colorLog operation.

```php
public static function colorLog($str, $type = 'i'): string
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$str` | * @param string $type =['i','e','s','w'][$i] |
| `$type = 'i'` | =['i','e','s','w'][$i] |

Return contract: `string`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
switch ($type) {
            case 'e': //error
                return "\033[31m$str\033[0m";
            case 's': //success
                return "\033[32m$str\033[0m";
            case 'w': //warning
                return "\033[33m$str\033[0m";
            case 'i': //info
                return "\033[36m$str\033[0m";
            case 'b':
                return "\e[01m$str\e[22m";
            default:
                return $str;
        }
```

</details>

### `checkHealthPath()`

Runs the checkHealthPath operation.

```php
public function checkHealthPath(): bool
```

Return contract: `bool`.

Direct effects visible in this implementation: filesystem writes/moves/deletes, output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
echo self::colorLog("Checking Health\n");
        $status = true;
        if (is_dir($this->compiledPath)) {
            echo "Compile-path [$this->compiledPath] is a folder " . self::colorLog("OK") . "\n";
        } else {
            $status = false;
            echo "Compile-path [$this->compiledPath] is not a folder " . self::colorLog("ERROR", 'e') . "\n";
        }
        foreach ($this->templatePath as $t) {
            if (is_dir($t)) {
                echo "Template-path (view) [$t] is a folder " . self::colorLog("OK") . "\n";
            } else {
                $status = false;
                echo "Template-path (view) [$t] is not a folder " . self::colorLog("ERROR", 'e') . "\n";
            }
        }
        $error = self::colorLog('OK');
        try {
            /** @noinspection RandomApiMigrationInspection */
            $rnd = $this->compiledPath . '/dummy' . rand(10000, 900009);
            $f = @file_put_contents($rnd, 'dummy');
            if ($f === false) {
                $status = false;
                $error = self::colorLog("Unable to create file [" . $this->compiledPath . '/dummy]', 'e');
            }
            @unlink($rnd);
        } catch (\Throwable $ex) {
            $status = false;
            $error = self::colorLog($ex->getMessage(), 'e');
        }
        echo "Testing write in the compile folder [$rnd] $error\n";
        $files = @glob($this->templatePath[0] . '/*');
        echo "Testing reading in the view folder [" . $this->templatePath[0] . "].\n";
        echo "View(s) found :" . count($files) . "\n";
        return $status;
```

</details>

### `createFolders()`

Runs the createFolders operation.

```php
public function createFolders(): void
```

Return contract: `void`.

Direct effects visible in this implementation: filesystem writes/moves/deletes, output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
echo self::colorLog("Creating Folder\n");
        echo "Creating compile folder[" . self::colorLog($this->compiledPath, 'b') . "] ";
        if (!\is_dir($this->compiledPath)) {
            $ok = @\mkdir($this->compiledPath, 0770, true);
            if ($ok === false) {
                echo self::colorLog("Error: Unable to create folder, check the permissions\n", 'e');
            } else {
                echo self::colorLog("OK\n");
            }
        } else {
            echo self::colorLog("Note: folder already exist.\n", 'w');
        }
        foreach ($this->templatePath as $t) {
            echo "Creating template folder [" . self::colorLog($t, 'b') . "] ";
            if (!\is_dir($t)) {
                $ok = @\mkdir($t, 0770, true);
                if ($ok === false) {
                    echo self::colorLog("Error: Unable to create folder, check the permissions\n", 'e');
                } else {
                    echo self::colorLog("OK\n");
                }
            } else {
                echo self::colorLog("Note: folder already exist.\n", 'w');
            }
        }
```

</details>

### `clearcompile()`

Runs the clearcompile operation.

```php
public function clearcompile(): int
```

Return contract: `int`.

Direct effects visible in this implementation: filesystem writes/moves/deletes, output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
echo self::colorLog("Clearing Compile Folder\n");
        $files = glob($this->compiledPath . '/*'); // get all file names
        $count = 0;
        foreach ($files as $file) { // iterate files
            if (is_file($file)) {
                $count++;
                echo "deleting [$file] ";
                $r = @unlink($file); // delete file
                if ($r) {
                    echo self::colorLog("OK\n");
                } else {
                    echo self::colorLog("ERROR\n", 'e');
                }
            }
        }
        echo "Files deleted $count\n";
        return $count;
```

</details>

### `cliEngine()`

Runs the cliEngine operation. Uses `checkHealthPath()`, `clearcompile()`, `createFolders()`.

```php
public function cliEngine(): void
```

Return contract: `void`.

Direct effects visible in this implementation: output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$clearcompile = self::getParameterCli('clearcompile');
        $createfolder = self::getParameterCli('createfolder');
        $check = self::getParameterCli('check');
        echo '  ____  _           _       ____             ' . "\n";
        echo ' |  _ \| |         | |     / __ \            ' . "\n";
        echo ' | |_) | | __ _  __| | ___| |  | |_ __   ___ ' . "\n";
        echo ' |  _ <| |/ _` |/ _` |/ _ \ |  | | \'_ \ / _ \\' . "\n";
        echo ' | |_) | | (_| | (_| |  __/ |__| | | | |  __/' . "\n";
        echo ' |____/|_|\__,_|\__,_|\___|\____/|_| |_|\___|' . " V." . self::VERSION . "\n\n";
        echo "\n";
        $done = false;
        if ($check) {
            $done = true;
            $this->checkHealthPath();
        }
        if ($clearcompile) {
            $done = true;
            $this->clearcompile();
        }
        if ($createfolder) {
            $done = true;
            $this->createFolders();
        }
        if (!$done) {
            echo " Syntax:\n";
            echo " " . self::colorLog("-templatepath", "b") . " <templatepath> (optional) the template-path (view path).\n";
            echo "    Default value: 'views'\n";
            echo "    Example: 'php /vendor/bin/bladeonecli /folder/views' (absolute)\n";
            echo "    Example: 'php /vendor/bin/bladeonecli folder/view1' (relative)\n";
            echo " " . self::colorLog("-compilepath", "b") . " <compilepath>  (optional) the compile-path.\n";
            echo "    Default value: 'compiles'\n";
            echo "    Example: 'php /vendor/bin/bladeonecli /folder/compiles' (absolute)\n";
            echo "    Example: 'php /vendor/bin/bladeonecli compiles' (relative)\n";
            echo " " . self::colorLog("-createfolder", "b") . " it creates the folders if they don't exist.\n";
            echo "    Example: php ./vendor/bin/bladeonecli -createfolder\n";
            echo " " . self::colorLog("-clearcompile", "b") . " It deletes the content of the compile path\n";
            echo " " . self::colorLog("-check", "b") . " It checks the folders and permissions\n";
        }
```

</details>

### `isAbsolutePath()`

Runs the isAbsolutePath operation.

```php
public static function isAbsolutePath($path): bool
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `$path` | See signature for accepted type and optional default. |

Return contract: `bool`.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
if (!$path) {
            return true;
        }
        if (DIRECTORY_SEPARATOR === '/') {
            // linux and macos
            return $path[0] === '/';
        }
        return $path[1] === ':';
```

</details>

## Example

The framework bootstrap supplies constants/autoloading. Variables such as $controller, $dispatcher, $db, and paths below represent dependencies already initialized by the caller.

```php
namespace render\TemplateEngine;

use ArrayAccess;
use BadMethodCallException;
use Closure;
use Countable;
use Exception;
use InvalidArgumentException;

$blade = new \render\TemplateEngine\BladeOne($viewsPath, COMPILED, \render\TemplateEngine\BladeOne::MODE_AUTO);
$blade->setFileExtension('.awt.php');
$blade->setPackageName('Hello');
$html = $blade->run('index', ['name' => 'Ada']);
```

For a complete feature workflow, see [Rendering guide](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Views-And-Responses).
