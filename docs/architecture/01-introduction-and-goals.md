# Introduction and goals

tauri-plugin-webview-guard refuses to boot a Tauri v2 app into a WebView engine
below its CSS floor. It tells the user, in a native dialog, how to fix it. The
reasons are on [why it exists](../guide/why.md).

## Quality goals

| Priority | Goal                                                                      | Where it is explained                                                |
| -------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| 1        | No page of the app paints or runs on an engine below the floor            | [The lifecycle](../lifecycle.md)                                     |
| 2        | The user learns how to fix it, even where the app's JavaScript cannot run | [Why it exists](../guide/why.md#why-the-dialog-is-native-never-html) |
| 3        | No silent verdicts: desktop refuses every call with a typed error         | [Desktop](../platforms/desktop.md)                                   |
| 4        | Every upstream behaviour it depends on is tracked and re-checkable        | [Upstream dependencies](../reference/upstream.md)                    |

## Stakeholders

| Who                          | What they need                                                        |
| ---------------------------- | --------------------------------------------------------------------- |
| Developers of a Tauri v2 app | One plugin registration; the guard needs no permission                |
| The person using the app     | A native dialog that names the fix: update the WebView, or update iOS |
