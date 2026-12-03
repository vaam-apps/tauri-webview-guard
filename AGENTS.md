# AGENTS.md

tauri-plugin-webview-guard: refuses to boot a Tauri v2 app into a WebView engine
below its CSS floor. One tag ships the Rust crate (`src/`), Kotlin (`android/`),
Swift (`ios/`) and the TypeScript package (`guest-js/`, `probe/`). `CLAUDE.md`
is a link to this file.

## Commands

[Running the tests](docs/development.md) has the Rust, TypeScript and Kotlin
commands. Also:

```bash
node ci/docs-check.mjs                       # page length and this file's budget
cd docs && pnpm install && pnpm build        # the docs site; a dead link fails it
```

## Rules

- No Markdown page over 2,400 words. The README keeps install, use and links,
  500 words at most.
- The architecture is the arc42 in `docs/architecture/`; its index names the
  site pages that hold sections 4, 6, 10 and 11. Update the section a change
  alters in the same pull request.
- A new pin, workaround or upstream behaviour goes in `upstream.json` and on
  `docs/reference/upstream.md`.
- Conventional Commits; CI checks the pull request title.
