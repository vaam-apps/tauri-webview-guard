# Building block view

One Rust crate decides; a Kotlin and a Swift plugin read the engine and show the
dialog. Each row's text is the file's own doc comment.

| Block                    | Path                                               | What it does                                                                                      |
| ------------------------ | -------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Entry point              | `src/lib.rs`                                       | The `Builder`, and the plugin's setup                                                             |
| Floor                    | `src/floor.rs`                                     | The floor, and the one comparison that decides whether an engine clears it; pure                  |
| Assessment               | `src/assess.rs`                                    | From "what the device reported" to "what the guard does about it"                                 |
| Dialog copy              | `src/copy.rs`                                      | What the native dialog says; configuration, not code                                              |
| Mobile path              | `src/mobile.rs`                                    | The native path: Kotlin on Android, Swift on iOS, inside plugin setup                             |
| Desktop                  | `src/desktop.rs`                                   | Compiled so the app runs in `tauri dev`, and refuses every call                                   |
| Commands, models, errors | `src/commands.rs`, `src/models.rs`, `src/error.rs` | The two commands, what the guard reports, and why a call failed, typed through tauri-specta       |
| Android plugin           | `android/`                                         | `WebviewGuardPlugin.kt`, `WebViewProvider.kt` (the package providing the WebView), `StoreLink.kt` |
| iOS plugin               | `ios/Sources/WebviewGuard/Plugin.swift`            | The rendered alert, exactly as Rust composed it                                                   |
| TypeScript package       | `guest-js/`                                        | The frontend surface: typed bindings and the probe's path                                         |
| Floor probe              | `probe/floor-probe.js`                             | The ES5 probe for builds with no native layer                                                     |

[The lifecycle](../lifecycle.md) shows how they run, with the Tauri and wry source
lines behind each step.
