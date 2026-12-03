# Running the tests

```bash
cargo test                                   # floor, copy, assessment, errors, bindings drift, doctest
cargo clippy --all-targets -- -D warnings
cargo clippy --target aarch64-linux-android -- -D warnings
cargo clippy --target aarch64-apple-ios -- -D warnings   # macOS

npm install && npm run typecheck && npm test && npm run build   # probe + bindings

# Kotlin JVM tests: from the example's generated Android project — `android/`
# is a Gradle subproject with no wrapper of its own.
cd examples/tauri-app && npm install && npx tauri android init
npx tauri android build --debug --target aarch64 --apk
cd src-tauri/gen/android && ./gradlew :tauri-plugin-webview-guard:testDebugUnitTest
```

On a device, the example app is the test: see
[`examples/tauri-app/README.md`](https://github.com/vaam-apps/tauri-webview-guard/blob/main/examples/tauri-app/README.md) and
[`docs/verification/`](verification/README.md).
