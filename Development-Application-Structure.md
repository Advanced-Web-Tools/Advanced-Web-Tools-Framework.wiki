# Application structure

Organize code around packages and features. Folder names inside a package can be conventions chosen by the application; the framework connects files through explicit links, factories, namespaces, and view paths.

## Framework-owned locations

| Location | Purpose |
| --- | --- |
| awt_src/classes | Framework classes mapped from their namespaces |
| awt_src/functions | Global helpers and autoload/error callbacks |
| bootstrap | Web/CLI composition, default routes, settings, events |
| awt_data/config | PHP configuration, directory map, fresh SQL schema |
| awt_data/storage/framework | Cache, compiled templates, temporary files |
| awt_data/storage/public | Persistent public uploads/package data |
| awt_packages | Installed application/extension package roots |
| public | Web entry point and error templates |
| migrations | SQL changes for existing databases |
| tests | Independent and package integration checks |

See [bootstrap reference](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Core-Bootstrap) for the precise directory constants. Do not place application code into generated cache directories.

## Resolution rules

The registered autoloader replaces namespace separators with directory separators, then checks CLASSES before PACKAGES. A package class such as `Hello\greeting\GreetingController` can therefore live under `awt_packages/Hello/greeting/GreetingController.php`.

Explicit ObjectFactory paths and runtime links do not require that namespace convention. ObjectHandler discovers classes declared by the requested file; choose a file with an unambiguous constructible component. Linked runtime files must resolve inside the package root. A package’s main.php is fixed by the executor, and manifest.json is fixed by the installer/manifest reader.

`Controller::setViewPath()` concatenates the root and the supplied path. Include a leading separator on the relative view directory and a trailing separator before the view filename. View rendering appends viewName and `.awt.php`.

## Example: a feature folder

```text
awt_packages/Hello/
├── manifest.json
├── main.php
└── greeting/
    ├── http.php
    ├── GreetingController.php
    └── views/
        ├── hello.awt.php
        └── assets/
            └── hello.css
```

Connect `greeting/http.php` from main.php, point a factory at `greeting/GreetingController.php`, and call `setViewPath('/greeting/views/')` on the controller. HTTP publication of a custom asset folder is separate from internal view lookup: use one of the allowed public asset directories listed in [storage/resources](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Development-Storage-And-Resources), such as `views/assets`, when constructing public asset paths.
