# Bootstrap, callbacks, and configuration

Executable scripts connect the Core classes. They also establish constants, global services, error callbacks, and command/request flow. Unlike class references, this page is maintained as a workflow guide.

## Scripts

| Source | Behavior |
| --- | --- |
| [public/index.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/public/index.php) | Defines BASE_PATH, loads directory map, requires bootstrap |
| [awt](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt) | CLI entry with the same directory map/bootstrap |
| [bootstrap/boot.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/bootstrap/boot.php) | Loads config/helpers, settings, routes/events, package engine, and web/CLI dispatch |
| [bootstrap/settings/settings.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/bootstrap/settings/settings.php) | Loads settings, initializes constants, sets WEB_NAME |
| [bootstrap/event/dispatcher.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/bootstrap/event/dispatcher.php) | Registers route.dynamic.add with EDynamicRouteListener attached to RouterManager |
| [bootstrap/packages/loader.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/bootstrap/packages/loader.php) | Composes repository/service/loader/creator/executor/orchestrator and publishes registries |
| [bootstrap/routes/default.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/bootstrap/routes/default.php) | Creates storage and request-shaped public resource routes |
| [bootstrap/routes/manager.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/bootstrap/routes/manager.php) | Creates RouterManager |
| [bootstrap/routes/router.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/bootstrap/routes/router.php) | Collects routes, skips web dispatch on CLI, delivers controller result |
| [bootstrap/cli/handler.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/bootstrap/cli/handler.php) | Adds built-in commands, processes argv, continues prompt until EOF |
| [bootstrap/dev.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/bootstrap/dev.php) | When DEV is defined, supports a POST /dev/install upload only when DEBUG and REMOTE_INSTALL_FOR_DEVS are true and the submitted devSecret matches DEV_SECRET |

## Directory constants

[awt_dirMap.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_data/config/awt_dirMap.php) defines the paths below with directory separators. ROOT has no trailing separator; directory constants derived from it generally do.

| Constant | Meaning |
| --- | --- |
| BASE_PATH | Root established by entry point |
| ROOT | BASE_PATH without trailing separator, or directory-map fallback |
| SRC | awt_src/ |
| CLASSES | awt_src/classes/ |
| FUNCTIONS | awt_src/functions/ |
| JOBS | awt_src/jobs/ |
| DATA | awt_data/ |
| CONFIG | awt_data/config/ |
| STORAGE | awt_data/storage/ |
| FRAMEWORK_STORAGE | storage/framework/ |
| PUBLIC_STORAGE | storage/public/ |
| CACHE | framework/cache/ |
| COMPILED | cache/compiled/ |
| TEMP | framework/temp/ |
| UPLOADS | public/uploads/ |
| PACKAGES | awt_packages/ |
| PACKAGE_STORAGE | public/packages/ |
| PUBLIC_DIRECTORY | public/ |
| ERRORS_DIRECTORY | public/errors/ |

Directory-map loading creates CACHE, TEMP, UPLOADS, PACKAGE_STORAGE, and COMPILED when absent. [awt_config.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_data/config/awt_config.php) supplies AWT_VERSION, PACKAGE_MAX_LOAD_TRY (legacy option), DEBUG, SHOW_SQL_CONNECTIONS_CALLS, REMOTE_INSTALL_FOR_DEVS, and DEV_SECRET. It configures upload/time limits and error reporting. These option values stay in the source configuration. DatabaseProvider requires the database configuration when its class is loaded; [awt_db.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_data/config/awt_db.php) supplies local/environment database configuration. See configuration/CLI for settings lookup; no local credential values are copied here.

## Globals and derived configuration

Boot uses settings, eventDispatcher, defaultRouters, routerManager, shared, loader, and the optional cliHandler globals. loader is a RuntimeExecutor in the current bootstrap. shared['AWT']['Settings'] exposes Settings. HOSTNAME is derived from getDomainName, and WEB_NAME from the website-name setting or AWT fallback. These globals are request bootstrap state, not persistent application storage.

## Registered callbacks

[awt_autoLoader.fun.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/functions/awt_autoLoader.fun.php) registers an anonymous `(string-like $classname): void` callback. It converts namespace separators to filesystem separators, tries CLASSES/name.php, then PACKAGES/name.php, includes the matching file once, and throws Exception if neither file exists. Explicit runtime/controller file loading uses ObjectHandler rather than this convention.

[ErrorHandler.fun.php](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/awt_src/functions/ErrorHandler.fun.php) registers handle_exception and an anonymous shutdown callback. Shutdown reads error_get_last and handles E_PARSE/E_CORE_ERROR/E_COMPILE_ERROR only. CLI fatal handling writes diagnostics and exits 1; web handling sets 500 and renders the error template, falling back to a basic 500 heading if rendering fails. DEBUG adds diagnostics. Named rendering functions are in the [function reference](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Functions-ErrorHandler-Fun).

Error templates under public/errors are presentation files, not framework API declarations. Their variables are supplied by the error handler. The bootstrap controller reference records download/asset handler methods.

## Example: follow web versus CLI bootstrap

```text
Web: public/index.php → directory map → boot → package lifecycles
     → route collection → matched action → View/Redirect/Response delivery

CLI: awt → directory map → boot → CLIHandler creation → package lifecycles
     → route collection → command argv/prompt → EOF
```

To inspect declarations without either flow, run `php wiki/tools/extract.php`; it tokenizes source and does not create the application’s runtime directories or connect to its database.
