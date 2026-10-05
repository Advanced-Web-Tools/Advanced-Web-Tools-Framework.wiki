# Publishing the wiki

This archive contains a flat GitHub Wiki layout. All 243 original documentation pages are retained, including historical duplicate declarations, with distinct names based on their original paths. Home, development guides, the complete Core reference, subsystem indexes, a sidebar, and a footer supply navigation.

## Publish locally

If the repository has no wiki yet, create its first page in GitHub’s Wiki tab before cloning. Use SSH authentication configured for your GitHub account:

```sh
git clone git@github.com:Advanced-Web-Tools/Advanced-Web-Tools-Framework.wiki.git
cd Advanced-Web-Tools-Framework.wiki
unzip -o /absolute/path/wiki.zip -d .
git status --short
git diff --stat
git add -A
git commit -m "Organize framework wiki and navigation"
git push
```

If you already cloned the wiki, run `git pull --ff-only` in that checkout before extracting. Review existing local changes first. Extract the archive contents directly into the wiki repository root. Keep its `.git` directory. If the checkout already contains the old nested documentation, review and remove the superseded tracked pages before committing; copying the new files does not remove old pages. Do not delete unrelated pages.

HTTPS is also supported:

```sh
git clone https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework.wiki.git
```

Authenticate with a GitHub personal access token or a configured credential manager when pushing over HTTPS. A GitHub account password does not authenticate Git operations. Do not put a token in a remote URL or commit it to a file.

## Navigation and page names

- `Home.md` supplies the landing page.
- `_Sidebar.md` supplies global navigation; `_Footer.md` supplies global footer links.
- `Development-*.md` contains the development guides.
- `Core-*.md` contains API pages, with directory segments included to avoid duplicate names.
- `Core-Index-*.md` provides subsystem indexes.
- `Core-Reference.md` retains the full declaration inventory.

Internal Markdown links use full wiki page URLs, without the `.md` extension. Source links use the main repository’s `blob/HEAD` path so they follow its default branch. Code blocks and API declarations are preserved from the supplied archive. Source files and reference-generation scripts are not included; source URLs have been converted from the supplied paths, but the current remote file inventory was not verified.

When publishing to a different repository, replace `https://github.com/Advanced-Web-Tools/Advanced-Web-Tools-Framework/wiki/` and the corresponding source repository URL throughout the Markdown files.
