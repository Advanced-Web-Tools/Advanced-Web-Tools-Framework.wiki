# CLI internals

[Framework Internals](Framework-Internals) · [Developer guide](Developer-Guide-Configuration-and-CLI)

CLIHandler stores commands keyed by getCommand(), replacing duplicate names. parseInput handles quoting/escapes and empty arguments without shell expansion; malformed quoting or incomplete escapes throws InvalidArgumentException. execute invokes the command and prints result() if nonempty. Help derives argument descriptions and the first help line; no command is a separate subprocess.

bootstrap/cli/handler.php creates a new handler, sets REQUEST_URI to /CLI/, registers install, then configured-state maintenance/package/routes commands. It optionally consumes argv for one initial command and enters readline indefinitely until EOF. help/clear are handled by the loop. The command result is text; there is no general exit-code or noninteractive mode policy.

InstallCommand requires seven arguments and catches InvalidArgumentException/RuntimeException. PackageManagerCommand accepts install/update/remove/enable/disable/list, builds a ZIP pipeline, uses curl only for URL sources, catches Throwable and cleans its temporary copied archive. RoutesCommand prints a table without constructing lazy controllers. ClearCommand clears screen rather than caches; VersionCommand reports the framework version.

Package APIs can call addCommand(), but installed bootstrap replaces the handler after their execution, losing those registrations. Manage and PackageList helper classes are currently empty shells; they have no additional functional API. Command arguments must be validated by each command; the CLIHandler itself only dispatches them.

## Component reference

- [Cli-CLIHandler](Internals-Cli-CLIHandler) — `awt_src/classes/cli/CLIHandler.php`
- [Cli-Commands-ClearCommand](Internals-Cli-Commands-ClearCommand) — `awt_src/classes/cli/commands/ClearCommand.php`
- [Cli-Commands-HelloCommand](Internals-Cli-Commands-HelloCommand) — `awt_src/classes/cli/commands/HelloCommand.php`
- [Cli-Commands-InstallCommand](Internals-Cli-Commands-InstallCommand) — `awt_src/classes/cli/commands/InstallCommand.php`
- [Cli-Commands-PackageManager-Install](Internals-Cli-Commands-PackageManager-Install) — `awt_src/classes/cli/commands/PackageManager/Install.php`
- [Cli-Commands-PackageManager-Manage](Internals-Cli-Commands-PackageManager-Manage) — `awt_src/classes/cli/commands/PackageManager/Manage.php`
- [Cli-Commands-PackageManager-PackageList](Internals-Cli-Commands-PackageManager-PackageList) — `awt_src/classes/cli/commands/PackageManager/PackageList.php`
- [Cli-Commands-PackageManagerCommand](Internals-Cli-Commands-PackageManagerCommand) — `awt_src/classes/cli/commands/PackageManagerCommand.php`
- [Cli-Commands-RoutesCommand](Internals-Cli-Commands-RoutesCommand) — `awt_src/classes/cli/commands/RoutesCommand.php`
- [Cli-Commands-VersionCommand](Internals-Cli-Commands-VersionCommand) — `awt_src/classes/cli/commands/VersionCommand.php`
- [Cli-Interfaces-CLICommand](Internals-Cli-Interfaces-CLICommand) — `awt_src/classes/cli/interfaces/CLICommand.php`
