# Documentation verification

[Home](Home) · [Known discrepancies](Documentation-Discrepancies) · [Source inventory](Internals-Source-Inventory)

Documentation prepared on **2026-10-07** against the working tree based on framework commit `8411f4287706f7cb60b2642a6fe4a693522cf8f4`, reporting AWT 27.0.0. The local application package was inspected separately; it is ignored by this framework repository and is not assumed present after a fresh clone.

## Coverage and checks

| Check | Result |
| --- | --- |
| Framework-owned API inventory | 220 classes/interfaces/traits/enums, 1,116 declared methods, five named global functions and 324 member declaration statements. Promoted properties are documented through constructor signatures/parameter tables and property entries. |
| Ownership exclusions | Composer/vendor code, generated caches and application-specific package APIs excluded. Upstream BladeOne excluded from exhaustive ownership; AWT integration documented separately. |
| Inventory comparison | PHP Reflection independently confirmed all own methods, properties and constants; PHP-generated enum members and trait-composed copies are attributed to PHP/the declaring trait. Filesystem comparison found no missing PHP sources under classes/functions/bootstrap/public. |
| Source syntax | All 241 PHP files selected for inspection passed php -l on PHP 8.4.26, including the adapted template engine. The private deployment DB configuration was not reproduced or executed. |
| Developer examples | All 31 PHP code blocks passed syntax checks; complete files were linted directly, excerpts inside appropriate class/method context. API calls were compared with source signatures. |
| Isolated execution | 30 checks passed, covering inventory, installer argument/default validation, manifest/dependencies, linked runtime startup/passables, lazy controllers, view compilation/DOM rendering, events/shared references, queries/models/transactions, command implementation, transient JSON/cache, JSON response, route matching/method override, CSRF rejection/acceptance, 405 and HEAD fallback. |
| Markdown navigation | All 3,177 relative links and 1,116 explicit method anchors resolve across 278 pages; no split reference tables or unbalanced code fences. Every Developer Guide page links to implementation reference/architecture. |
| Credentials and source integrity | Tests used temporary files and an in-memory SQLite PDO injected into the provider registry. No live application DB connection, framework install/update/uninstall, config rewrite or source edit was performed. The pre-existing awt_db.php change was preserved. |

The database tests validate the documented query/model APIs on an isolated SQL fixture. They do **not** imply SQLite installation support. The tutorial runtime/controller/view files and model/event/command classes were extracted from the Markdown examples, so execution did not use an independently maintained alternative implementation.

## External instructions reviewed

Installation instructions link to their official sources: PHP Windows binaries/extensions/PDO/built-in server, Git for Windows, Microsoft winget and Compress-Archive, Ubuntu PHP/MySQL/Apache packaging, the Ubuntu zip manual, Composer and Apache mod_rewrite. Package identifiers/options were restricted to verified commands; no guessed PHP winget identifier is presented.

## What requires deployment testing

The following were reviewed against code/official instructions but were not executed here:

- A fresh full MySQL installation, all schema DDL, optional admin creation and filesystem configuration rewriting.
- MySQL package archive install/update/removal, package schema hooks and database/filesystem cleanup in a real deployment.
- Native Windows PHP/MySQL/winget/PowerShell setup, including readline availability and native-process empty-argument handling.
- Installing Linux prerequisites or Composer dependencies; no system package or network dependency installation was performed.
- Apache virtual-host/rewrite/permission deployment, HTTPS cookies, browser session persistence and real multipart uploads/download authorization.
- PostgreSQL, SQLite or MariaDB as complete installation targets; PostgreSQL/SQLite currently have documented provider/schema incompatibilities.
- Every optional template directive, relationship configuration, MIME sender or custom collaborator in a running full application. Their contracts/traces were inspected, but the isolated suite is representative rather than exhaustive behavioral testing.

The wiki records known defects rather than changing framework behavior. In particular, package CLI command integration, legacy hook references, settings naming, partial cleanup/rollback and admin password handling remain unresolved source issues. None is hidden behind a claimed successful deployment.
