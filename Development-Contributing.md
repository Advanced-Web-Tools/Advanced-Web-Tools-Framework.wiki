# Contributing to the framework

A framework change should preserve existing package behavior where intended, make the affected responsibility clearer, and update its persistent reference and workflow guide.

## Find the execution path

Start with bootstrap/boot.php and its included composition files. For runtime changes follow repository → service → loader/creator → orchestrator → executor. For a controller result follow RouterManager → Router → action → bootstrap response handling. Historical installer duplicates are not the active implementation; change the canonical namespace path unless the compatibility artifact itself is the target.

Read both the native and legacy contract when changing package behavior. State whether compatibility is preserved or migration is needed. Keep configuration/credentials local; avoid exercising the real bootstrap solely to inspect metadata.

## Verify the affected behavior

The repository uses direct PHP regression scripts, not a required PHPUnit runner:

| Check | Coverage and assumptions |
| --- | --- |
| php tests/orm.php | Assignment, casts, queries, relationships, transactions; temporary SQLite/cache |
| php tests/vfs.php | File operations, persistence failure, authorization, resources, cache/transient storage; temporary SQLite/files |
| php tests/runtime_refactor.php | Legacy/mixed package execution, lifecycle, dependencies, installation, rendering; sample package required |
| php tests/runtime_refactor.php --native | Same workflow with native imports; sample package required |
| php tests/bootstrap_refactor.php < /dev/null | Actual bootstrap with temporary database and sample package |

The runtime/bootstrap checks select tests/fixtures/Branislav10 when available, otherwise awt_packages/Branislav10. They use temporary generated data, but require the sample source package. See [runtime migration notes](https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/blob/HEAD/docs/runtime-refactor.md) for the complete prerequisites.

Use targeted meaningful checks for a behavior change. Documentation-only changes require link, inventory, and example validation; they do not require connecting to the configured production database. The global exception handler prints CLI diagnostics and exits 1; web handling emits a 500 error template and exposes extra details when DEBUG is enabled.

## Example: review a runtime change

```sh
php tests/runtime_refactor.php
php tests/runtime_refactor.php --native
php tests/bootstrap_refactor.php < /dev/null
python3 wiki/tools/build-reference.py
python3 wiki/tools/check-docs.py
```

Then review the edited runtime pages and update modules.md if startup behavior or package APIs changed. Describe the concrete behavior change, compatibility impact, and verification in the PR.
