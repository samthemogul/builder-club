---
name: node-cli-conventions
description: Conventions for building Node.js command-line tools — folder layout, JSON-file storage, a help command, coloured output and node:test tests. Use when creating, extending or reviewing a Node.js CLI app (e.g. a campus events manager, snippet library, todo or grade tool).
argument-hint: "[app-name]"
allowed-tools: Read Write Edit Glob Grep Bash
---

# Node.js CLI conventions

Follow these rules whenever you build or change a Node.js CLI in this project.

## 1. Start from the scaffold

If the app doesn't exist yet, run `scripts/scaffold.sh` from this skill's own
folder (its base directory), passing the app name (use `$ARGUMENTS` if given,
otherwise ask):

```bash
bash <this-skill-folder>/scripts/scaffold.sh <app-name>
```

It creates this layout — keep to it:

```
<app-name>/
├── package.json        # "type": "module", "bin", "test": "node --test"
├── bin/cli.js          # argument parsing + command dispatch ONLY
├── src/commands.js     # one exported function per command, pure where possible
├── src/store.js        # all JSON file reads/writes live here
└── test/commands.test.js
```

## 2. Rules

- **No dependencies** unless the user asks. Use `node:fs`, `node:path`, `node:util`
  (`parseArgs`, `styleText` for colour) and `node:test` + `node:assert`.
- **Separation:** `bin/cli.js` never touches the file system directly; commands take
  data in and return data out; `store.js` owns persistence.
- **Storage:** one JSON file (default `data.json` next to the app, overridable with
  the `DATA_FILE` env var so tests can use a temp file). Create it if missing.
  Write atomically: write to `data.json.tmp`, then rename.
- **Help:** `help`, `--help`, `-h` and running with no command all print usage listing
  every command with a one-line example. Unknown commands print an error plus usage
  and exit with code 1.
- **Output:** green for success, red for errors (to stderr), dim for secondary info.
  Dates shown as `YYYY-MM-DD`.
- **Validation:** check required fields and date formats in the command function,
  throw `Error` with a human message; `cli.js` catches and prints it in red.
- **Tests:** at least one test per command function, plus one failure case.
  Tests must not touch the real `data.json`.

## 3. Check the docs, don't guess

Before using any `node:util`, `node:fs` or `node:test` API, look up its current
signature with the context7 MCP tools (bundled with this plugin). If context7
isn't available, say so and continue.

## 4. Before you finish

Read `checklist.md` in this skill's folder and confirm every item. Run `npm test`
and show the output. Then show 3 example commands the user can try.
