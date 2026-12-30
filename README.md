# PEROW

`by roman a. s. arco`

[PEROW](https://perow.org) is a desktop browser for Linux, macOS and Windows. It uses WebKitGTK on Linux, WKWebView on macOS and WebView2 on Windows. The browser and its update launcher are written in C++20 with Objective-C++ for the macOS interface.

## Build and run on Linux

Install a C++20 compiler, Make, pkg-config, GTK 3, WebKitGTK 4.1, libsoup 3 and OpenSSL 3. On Ubuntu 24.04 the development packages are available with the following command.

```sh
sudo apt install build-essential pkg-config libgtk-3-dev libwebkit2gtk-4.1-dev libsoup-3.0-dev libssl-dev
```

From the repository root, build the browser and launcher, run the tests and open the browser.

```sh
make -j2
make test
./perow
```

## Package the Linux browser

The full Linux package includes the Go page runtime, the `goudp://` helper and the chat components used by the browser’s Driftline panel. Install Go 1.26.11 and download the dependencies once. The Makefile builds these components offline.

```sh
(cd goweb/runtime && go mod download)
(cd goweb/udpchat && go mod download)
make test-package
```

The archive is written to `dist/`. The package test checks that the launcher can apply it as an update.

## Other platforms

On macOS, install the Xcode command line tools and run `make` and `make test`. On Windows, use Visual Studio with CMake and set `WEBVIEW2_DIR` to the extracted WebView2 SDK. The [installer workflow](.github/workflows/release.yml) has the complete build and smoke-test commands for each platform.

## Source and license

This repository starts from the [PEROW 2.8.1 desktop source](https://github.com/botsConfig/horeyeus-base/commit/599f56620570143a31a119a8024c56d742f48596). Earlier application names remain in the code for compatibility with existing profiles and updates.

Copyright © 2026 Roman A. S. Arco (`by roman a. s. arco`). All rights reserved. See the [license](LICENSE) for terms of use.
