# Configuration and CLI

PHP configuration establishes runtime constants; database-backed settings establish SettingModel objects available through Config. CLI commands execute after the same package bootstrap used by web requests.

## Configuration layers

awt_dirMap.php defines paths relative to BASE_PATH/ROOT and creates runtime directories. awt_config.php defines framework/environment options and loads database configuration. awt_db.php supports DB_* environment overrides while retaining local fallbacks, including explicitly empty environment values.

Settings fetches awt_setting joined to package metadata, then initializes normalized SETT constants. Config::getConfig(package, setting) returns a SettingModel or null. Call getValue on a present model to obtain the stored value (getValue does not itself cast it). Missing settings do not automatically create records. Settings::createSetting requires an existing owner package ID.

getDomainName combines scheme, HTTP_HOST, and the AWT hostname path setting. CLI has no guaranteed HTTP_HOST; the bootstrap’s getDomainName call still reads it. Provide HTTP_HOST in a CLI wrapper when the environment does not populate it. Initialize settings before helpers that depend on them.

## CLI lifecycle

CLIHandler exists before package execution. RuntimeAPI::addCommand only registers on CLI and needs the injected handler. Built-in handlers add version, hello, clear, pm, and routes commands after package routes are collected. CLI command objects declare getCommand/getHelp/getArguments, perform execute, and return result text.

`php awt <command> ...` dispatches the initial command, then enters the prompt until EOF. Use `< /dev/null` for noninteractive invocations. Unknown commands print help. The CLI sets no independent package environment: enabled packages run during startup before the chosen command.

The active pm install branch uses a local archive through cli/commands/PackageManager/Install. A separate private legacy helper mentions remote URLs but is not that dispatch path; do not assume a URL works as the active installer’s filesystem path.

Core references: [Settings](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Setting-Settings), [Config](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Setting-Config), [CLIHandler](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-CLIHandler), [CLICommand](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Cli-Interfaces-CLICommand).

## Example: a package command

```php
final class GreetCommand implements \cli\interfaces\CLICommand
{
    private string $output = '';
    public function getCommand(): string { return 'greet'; }
    public function getHelp(): string { return 'Print a greeting.'; }
    public function getArguments(): array { return ['name' => 'Recipient name']; }
    public function execute(string $command, array $args = []): void
    {
        $this->output = 'Hello ' . ($args[0] ?? 'world');
    }
    public function result(): string { return $this->output; }
}
```

Inside a runtime API’s main(), call `$this->addCommand(new GreetCommand())`. After installing/enabling that package, `php awt greet Ada < /dev/null` prints `Hello Ada`.
