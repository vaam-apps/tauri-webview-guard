# Context and scope

The plugin runs inside one Tauri v2 app, during plugin setup. It reads the
engine version from the platform and, below the floor, sends the user to the
store listing of the WebView provider.

```mermaid
flowchart LR
  user["Person using the app<br/>[Person]<br/>Opens the app"]
  app["Tauri v2 app<br/>[Software system]<br/>With the guard registered first"]
  os["Android or iOS<br/>[External system]<br/>Reports the WebView provider's version, or the OS version"]
  store["Play Store<br/>[External system]<br/>Lists the WebView provider"]
  user -->|Launches| app
  app -->|Reads the engine version| os
  app -->|Open Play Store, Android only| store
```

## What crosses each boundary

| Boundary                            | What crosses it                                                                      | Source                             |
| ----------------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------- |
| App to Android                      | `WebViewCompat.getCurrentWebViewPackage`: the provider package and its `versionName` | [Android](../platforms/android.md) |
| App to iOS                          | `ProcessInfo.operatingSystemVersion`: WKWebView is the OS's                          | [iOS](../platforms/ios.md)         |
| App to the Play Store               | `market://details?id=<provider>`, then the `https://play.google.com/` listing        | [Android](../platforms/android.md) |
| WebView to Rust, over the Tauri IPC | Two optional commands, `status` and `open_update`                                    | [API](../guide/api.md)             |

## Out of scope

Desktop engines are not probed, and a browser build has no native layer: it can
inline the ES5 [floor probe](../guide/floor-probe.md) instead.
