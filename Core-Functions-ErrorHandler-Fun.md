# ErrorHandler.fun.php

[Core index](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Reference)

## Purpose and loading

Standalone framework functions from [awt_src/functions/ErrorHandler.fun.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/functions/ErrorHandler.fun.php). Loading ErrorHandler.fun.php also registers an exception handler and a fatal-error shutdown callback. getDomainName() requires initialized settings and HTTP_HOST; its result includes the configured hostname path.

## Functions

### `render_cli_exception()`

Runs the render_cli_exception operation.

```php
function render_cli_exception(\Throwable $e, array $trace): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `\Throwable $e` | See signature for accepted type and optional default. |
| `array $trace` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$root = $e;
    while ($root->getPrevious()) {
        $root = $root->getPrevious();
    }

    $red    = "\e[1;31m";
    $yellow = "\e[1;33m";
    $cyan   = "\e[1;36m";
    $gray   = "\e[0;90m";
    $bold   = "\e[1m";
    $reset  = "\e[0m";

    $isDebug = defined('DEBUG') && DEBUG;

    fwrite(STDERR, "\n{$red}┌─ AWT Exception ────────────────────────────────────────────┐{$reset}\n");

    $class = get_class($e);
    fwrite(STDERR, "{$red}│{$reset} {$bold}{$class}{$reset}\n");
    fwrite(STDERR, "{$red}│{$reset} {$yellow}" . wordwrap($e->getMessage(), 62, "\n│   ", true) . "{$reset}\n");

    if ($isDebug) {
        fwrite(STDERR, "{$red}│{$reset}\n");
        fwrite(STDERR, "{$red}│{$reset} {$gray}File:{$reset}  {$root->getFile()}:{$root->getLine()}\n");

        if ($e instanceof ExceptionBase && isset($e->context)) {
            fwrite(STDERR, "{$red}│{$reset} {$gray}Ctx:{$reset}   {$e->context->contextName} ({$e->context->contextId})\n");
            fwrite(STDERR, "{$red}│{$reset} {$gray}Path:{$reset}  {$e->context->contextPath}\n");
        }

        fwrite(STDERR, "{$red}│{$reset}\n");
        fwrite(STDERR, "{$red}│{$reset} {$cyan}Stack trace:{$reset}\n");

        $limit = min(count($trace), 10);
        for ($i = 0; $i < $limit; $i++) {
            $f    = $trace[$i];
            $loc  = $f['file'] ? basename($f['file']) . ':' . $f['line'] : '[internal]';
            $call = ($f['class'] ? $f['class'] . $f['type'] : '') . $f['function'] . '()';
            fwrite(STDERR, "{$red}│{$reset}  {$gray}#{$i}{$reset} {$bold}{$call}{$reset}\n");
            fwrite(STDERR, "{$red}│{$reset}     {$gray}{$loc}{$reset}\n");
        }

        if (count($trace) > $limit) {
            fwrite(STDERR, "{$red}│{$reset}  {$gray}… " . (count($trace) - $limit) . " more frames{$reset}\n");
        }

        // Previous exception chain
        $prev = $e->getPrevious();
        if ($prev) {
            fwrite(STDERR, "{$red}│{$reset}\n");
            fwrite(STDERR, "{$red}│{$reset} {$gray}Caused by:{$reset} " . get_class($prev) . ": " . $prev->getMessage() . "\n");
            fwrite(STDERR, "{$red}│{$reset}            {$gray}{$prev->getFile()}:{$prev->getLine()}{$reset}\n");
        }
    }

    fwrite(STDERR, "{$red}└────────────────────────────────────────────────────────────┘{$reset}\n\n");
```

</details>

### `render_cli_fatal()`

Runs the render_cli_fatal operation.

```php
function render_cli_fatal(array $last): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `array $last` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: filesystem writes/moves/deletes.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$red   = "\e[1;31m";
    $gray  = "\e[0;90m";
    $bold  = "\e[1m";
    $reset = "\e[0m";

    $typeMap = [E_PARSE => 'Parse Error', E_CORE_ERROR => 'Core Error', E_COMPILE_ERROR => 'Compile Error'];
    $label   = $typeMap[$last['type']] ?? 'Fatal Error';

    fwrite(STDERR, "\n{$red}┌─ AWT Fatal: {$label} ───────────────────────────────────────┐{$reset}\n");
    fwrite(STDERR, "{$red}│{$reset} {$bold}" . wordwrap($last['message'], 62, "\n│ ", true) . "{$reset}\n");

    if (defined('DEBUG') && DEBUG) {
        fwrite(STDERR, "{$red}│{$reset} {$gray}{$last['file']}:{$last['line']}{$reset}\n");
    }

    fwrite(STDERR, "{$red}└────────────────────────────────────────────────────────────┘{$reset}\n\n");
```

</details>

### `render_web_exception()`

Runs the render_web_exception operation.

```php
function render_web_exception(\Throwable $e, array $trace): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `\Throwable $e` | See signature for accepted type and optional default. |
| `array $trace` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: HTTP headers/status, output.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$root = $e;
    while ($root->getPrevious()) {
        $root = $root->getPrevious();
    }

    $isDebug = defined('DEBUG') && DEBUG;

    try {
        http_response_code(500);
        $view   = $isDebug ? "debug" : "error";
        $engine = new BladeOne(ERRORS_DIRECTORY, COMPILED, BladeOne::MODE_AUTO);
        $engine->setFileExtension(".awt.php");

        $data = ['WEB_NAME' => defined('WEB_NAME') ? WEB_NAME : 'App'];

        if ($isDebug) {
            $data['error']       = $e->getMessage();
            $data['file']        = $root->getFile();
            $data['line']        = $root->getLine();
            $data['context']     = $e->context->contextName ?? '';
            $data['contextPath'] = $e->context->contextPath ?? '';
            $data['contextId']   = $e->context->contextId   ?? '';
            $data['trace']       = $trace;
        }

        echo $engine->run($view, $data);
    } catch (\Throwable $inner) {
        echo "<h1>500</h1>";
        if ($isDebug) echo "<pre>" . htmlspecialchars($inner->getMessage()) . "</pre>";
    }
```

</details>

### `handle_exception()`

Runs the handle_exception operation.

```php
function handle_exception(\Throwable $e): void
```

Parameters preserve declaration order. Defaults shown here are used only when the caller omits that argument.

| Parameter declaration | Contract notes |
| --- | --- |
| `\Throwable $e` | See signature for accepted type and optional default. |

Return contract: `void`.

Direct effects visible in this implementation: process termination.

<details>
<summary>Implementation and branch behavior</summary>

The body below records the guards, delegation, mutation order, and return branches. Referenced classes retain their own error and side-effect contracts.

```php
$root = $e;
    while ($root->getPrevious()) {
        $root = $root->getPrevious();
    }

    $trace = array_map(fn($f) => [
        'file'     => $f['file']     ?? '',
        'line'     => $f['line']     ?? 0,
        'class'    => $f['class']    ?? '',
        'type'     => $f['type']     ?? '',
        'function' => $f['function'] ?? '{closure}',
    ], $e->getTrace());

    if (!$e instanceof ExceptionBase) {
        $e = new AWTException($e);
    }

    if (PHP_SAPI === 'cli') {
        render_cli_exception($e, $trace);
        exit(1);
    }

    render_web_exception($e, $trace);
```

</details>

## Example

```php
// The registered handler normally receives uncaught exceptions.
try {
    throw new \RuntimeException("Example failure");
} catch (\Throwable $error) {
    handle_exception($error); // CLI prints to STDERR and exits with status 1
}
```
