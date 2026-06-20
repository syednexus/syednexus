# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **GitHub profile README** repo: it contains only `README.md` (rendered on the owner's GitHub profile page). There is no application code, package manifest, build system, test suite, or runnable service.

- There is nothing to install, build, lint, or test. The update script is intentionally a no-op.
- The "product" is the Markdown in `README.md`. To preview it the way GitHub renders it, convert it to HTML and open it in a browser (e.g. `pip install markdown`, render `README.md` to HTML, then `python3 -m http.server`). This is a local preview convenience only — it is not a project dependency, so do not add it to the update script.
- Changes here are normally just edits to `README.md`; verify them by previewing the rendered Markdown.
