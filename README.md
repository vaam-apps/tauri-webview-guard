# tauri-plugin-webview-guard

Refuses to boot a Tauri v2 app into a WebView engine below its CSS floor, and
tells the user — in a **native** dialog — how to fix it. It is for Tauri apps
whose styles need Chromium 111 or Safari 16.4, such as apps built with
Tailwind v4.

|                                                                                        |                                                                             |
| -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Android, Chromium 109                                                                  | Android, Chromium 113                                                       |
| ![The guard's dialog on Chromium 109](docs/verification/screenshots/cr109-default.png) | ![The app on Chromium 113](docs/verification/screenshots/cr113-default.png) |

Both screenshots are the same APK, two Chromium majors either side of the
floor.

## Install

Pin the tag. This plugin is consumed by git ref, not from crates.io or npm:
Rust, Kotlin, Swift and TypeScript ship from one tag.

```bash
cargo add tauri-plugin-webview-guard --git https://github.com/vaam-apps/tauri-webview-guard --tag vX.Y.Z
npm install github:vaam-apps/tauri-webview-guard#vX.Y.Z   # only for the typed bindings or the probe
```

## Use it

Register it in `src-tauri/src/lib.rs`, **first**, so its setup runs before any
plugin that might create a window:

```rust
tauri::Builder::default()
    .plugin(
        tauri_plugin_webview_guard::Builder::new()
            .min_chromium(111)
            .min_ios("16.4")
            .build(),
    )
    // ...
```

That is the whole integration. The guard acts on Android and iOS; on desktop it
compiles and guards nothing.

## How it works

- [Architecture](docs/architecture/README.md): the arc42 of the plugin.
- [Why it exists](docs/guide/why.md) and [the lifecycle](docs/lifecycle.md):
  why the check and the dialog are native, and when they run.
- [Getting started](docs/guide/getting-started.md),
  [configuration](docs/guide/configuration.md), [the API](docs/guide/api.md)
  and [the floor probe](docs/guide/floor-probe.md) for browser builds.
- [Platforms](docs/platforms/index.md), [device verification](docs/verification/README.md)
  and [upstream dependencies](docs/reference/upstream.md).

The same pages are published as a site at
[vaam-apps.github.io/tauri-webview-guard](https://vaam-apps.github.io/tauri-webview-guard/).

## Contributing · Security · License

[Running the tests](docs/development.md) ·
[Example app](examples/tauri-app/README.md) · [License](LICENSE) (MIT)
