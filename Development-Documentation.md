# Maintaining the documentation

The wiki is committed Markdown. Core reference pages are rebuilt from static PHP source; architecture, philosophy, and development guides are reviewed prose. This keeps complete declarations available without relying on live application startup.

## Reference generation

`wiki/tools/extract.php` uses token_get_all to inventory declarations without including framework files. `build-reference.py` emits pages keyed by source path, so historical files with duplicate class names do not overwrite canonical references. Methods include exact signatures and expandable bodies; properties include their declarations, constructor promotion, annotations, and local usage.

The builder also maintains class purpose text and selected examples. Its automated method descriptions are a local implementation aid, not a substitute for reviewing behavior across collaborators. Older source PHPDoc can be inaccurate; feature guides and implementation blocks identify those discrepancies. Inherited members stay on their parent pages rather than being copied into every descendant.

Scope includes awt_src/classes, named functions under awt_src/functions, and the bootstrap storage controller. Bootstrap scripts/callbacks and configuration are described in core/bootstrap.md. Vendor libraries, generated storage, tests, and application packages are excluded. The integrated BladeOne implementation is included because AWT customizes it.

## Update procedure

Regenerate after class/member changes. Update purpose/example text in the builder rather than editing generated pages alone. Update handwritten guides for cross-component changes. Run check-docs.py to validate local Markdown targets, member coverage, and PHP example syntax. Run check-examples.py for the complete Hello lifecycle/route, event, custom sender, SQLite model, resource/cache/transient, and HTML/Blade examples in temporary storage. It needs DOM and PDO SQLite and never reads the configured database credentials. Review examples against the actual signatures and required initialization.

This GitHub Wiki edition uses unique, flat page filenames and full GitHub Wiki URLs for internal links. Source links point to the main repository’s default branch through `blob/HEAD`. When source lines move, declaration line hints are refreshed by generation; pages remain keyed by source paths in the original documentation. After regenerating the original documentation, repeat the wiki conversion before publishing. The generation and example-check tools are not included in this documentation archive.

## Example: refresh the reference

```sh
python3 wiki/tools/build-reference.py
python3 wiki/tools/check-docs.py
python3 wiki/tools/check-examples.py
```

Review the diff before committing. No framework bootstrap, database query, package install, or migration runs during these documentation commands.

## Publish wiki pages

See [Publishing the wiki](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/Publishing-the-Wiki) for local Git instructions. Preserve unique filenames when adding pages and update the relevant Core section index and `_Sidebar.md` when navigation changes.
