---
name: customizing-herdr
description: >-
  Customizes and troubleshoots the Herdr desktop app (herdr-app) on macOS:
  layouts, themes, mods, keybindings, terminal text size, the Zed Files panel,
  and Gitview. Use when asked to configure, inspect, update, or debug Herdr
  desktop UI, even if only Zed layout or Gitview is mentioned. Not for the
  standalone herdr TUI or herdr-core (hc) terminal management.
license: MIT
compatibility: >-
  Requires macOS (Apple Silicon) with the Herdr desktop app (herdr-app)
  installed and shell access.
metadata:
  author: ddlaws0n
  version: "0.1.0"
---

# Customizing Herdr

`herdr-app` runs the desktop UI and hot-reloads its config from the active profile; `hc` is the separate terminal backend.

## Workflow

1. Resolve the active profile with `profile="${HERDR_APP_HOME:-$HOME/.config/herdr-app}"`. Resolve config paths against that directory and use the same profile for every CLI call. Read its `AGENTS.md`, then its `AGENTS.local.md` if present. Herdr regenerates `AGENTS.md`, `herdr.d.ts`, and `gpui-kit.d.ts` for the installed version: use them as the API reference and never edit them.
2. Run `herdr-app --version` and `herdr-app status`, then inspect the relevant live files. The bundled references describe one example installation.
3. Edit personal files only. Clone a shipped layout or mod before changing its structure or code, because updates overwrite originals. Never edit `layouts/.state/` or `view.json`.
4. For third-party mods or bundle updates: review the pinned source and disclose its subprocess, filesystem, and network access; stage it outside the live config and diff against local patches; add only free keybindings unless the user approves replacing one.
5. Validate: review each changed mod's `init()`, since `herdr-app check <mod-directory>` executes it, then run the check, read `herdr-app status` and any `*.error` files, and use `herdr-app shot "$TMPDIR/herdr-shot.png"` when the change is visual.
6. Record lasting setup decisions, such as a local safety patch, in the active profile’s `AGENTS.local.md` when future sessions need them. Leave the installed skill files alone.

## References

- [references/inventory.md](references/inventory.md): consult for the example Zed/Gitview setup, local patches and rollback.
- [references/hosts.md](references/hosts.md): consult for migration and binary compatibility.

## Gotchas

- For a manually installed bundle, stage the update outside the active profile even when asked to skip staging. A backup cannot prevent an installer from re-enabling permanent delete. Diff the staged files against local patches, inspect `init()` before checking each mod in staging, then copy only the reviewed changes.
- Preserve the Move to Trash patch in `mods/zed-file-icons/{main,menu}.js`; never restore upstream's permanent delete.
- For a layout-only font change, preserve app zoom and shared defaults. Inspect layout inheritance, then confirm the effective size with `herdr-app status`.
- Roll back with `herdr-app do layout.switch --name main`; mods and preferences stay. Restore only the requested entry from the active profile’s backup. If multiple bindings differ and the request leaves the key unspecified, show the candidates and ask which one to restore before changing any bindings.

## Output

Report the Herdr version and host, files changed and why, and each validation result.
