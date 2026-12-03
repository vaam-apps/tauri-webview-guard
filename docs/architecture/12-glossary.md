# Glossary

| Term        | Meaning                                                                                           |
| ----------- | ------------------------------------------------------------------------------------------------- |
| Floor       | The oldest engine the app's styles work on: by default Chromium 111 and iOS 16.4                  |
| Floor probe | `probe/floor-probe.js`: an ES5 script that tests the floor's features in a browser build          |
| Guard       | This plugin's check at setup, and its refusal of the first navigation                             |
| Provider    | The Android package that provides the WebView, read with `WebViewCompat.getCurrentWebViewPackage` |
| Verdict     | Whether the engine clears the floor, in `GuardStatus`                                             |
