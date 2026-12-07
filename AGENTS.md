# repo-merkezi — router for AI agents

This repository is a **catalog of tool repositories**. It holds no tools itself: every tool lives in its own repository, linked here as a git submodule under `repolar/`, or listed as a command-line tool in the catalog.

The owner (Kutay) writes in Turkish. Answer in Turkish unless asked otherwise.

## For every task

1. **Read `KATALOG.md` first.** Do not scan `repolar/` folder by folder: the catalog says what each repository does and when to use it.
2. **Pick the matching entry** (one or more). If nothing fits, say so and do the task without the hub. If two fit, name both and say which you chose and why.
3. **Fetch only what you picked.** A fresh clone of this hub has empty submodule folders. Download just the one you need:
   ```
   git submodule update --init --depth 1 repolar/<name>
   ```
   A themed repository sits one level deeper (`repolar/blender/<name>`): use the folder its card gives.
   If you can't run git (a chat with no shell), read the files on GitHub instead: the URL is in the catalog card. You can read the guides that way, but you can't run the tool.
4. **Follow that repository's own instructions.** Open its `AGENTS.md` (or `CLAUDE.md`, then `README.md`) and do what it says. Its rules win over this file for work inside it.
5. **Never write into `repolar/`.** Source repositories are read-only references. Put the user's work in a project folder **outside** this hub (or in the project repository the user names), never in a submodule and never committed to this hub.

## Adding a repository (when the owner asks)

1. `git submodule add --depth 1 <url> repolar/<short-name>` and `git config -f .gitmodules submodule.repolar/<short-name>.shallow true`. Repositories that belong to a theme with its own catalog section live in a theme folder, e.g. `repolar/blender/<short-name>`; use the same path in both commands and in the card.
2. Read its README / AGENTS.md and add a card to `KATALOG.md`, using the template at the end of that file. Keep cards short and factual: write only what the repository says about itself.
3. Commit `.gitmodules`, the submodule pointer and `KATALOG.md` together.

A tool that installs by itself (an npm or pip package, run with `npx` / `uvx`) gets a card in the **Araçlar** section instead, with no submodule.

## Updating

`git submodule update --remote --depth 1 repolar/<name>` moves one pointer to the source's latest commit. Commit the new pointer. Update only when the owner asks or a tool is broken: a pinned version is a working version.
