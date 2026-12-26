<p align="center">
  <img src="resources/icons/app.png" width="80" height="80" alt="Clash of Rust icon">
</p>
<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="resources/icons/wordmark-dark.svg">
    <img src="resources/icons/wordmark-light.svg" width="320" alt="Clash of Rust">
  </picture>
</h1>

<p align="center">
  <a href="README.md" lang="zh-CN">简体中文</a> · <a href="MINIMAL.md">Minimal Fork Notes (MINIMAL.md)</a>
</p>
<p align="center">Minimal Native Proxy Client · Windows &amp; macOS · Frees UI Memory on Close · CLI</p>
<p align="center">
  <a href="https://github.com/SinceJulyzzZ/Clash-of-Rust/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/SinceJulyzzZ/Clash-of-Rust/build.yml?branch=minimal&amp;label=Build" alt="Build status for minimal branch"></a>
</p>

This repository's default branch (`minimal`) is a stripped-down fork of [Fu021/Clash-of-Rust](https://github.com/Fu021/Clash-of-Rust) built with **Rust + Slint + mihomo**, targeting **Windows (`x64`/`arm64`) and macOS (`arm64`/`x64`)** with a minimal UI and lower memory footprint. See [MINIMAL.md](MINIMAL.md) for the full list of kept and removed components.

- **Closing the window frees its memory.** The desktop host and UI process (`clash-desktop-ui`) are separated; closing the window exits the UI process immediately, leaving only the backend and tray (Slint software renderer by default, optional hardware acceleration).
- **4-page minimal desktop UI.** Keeps only **Home, Proxies, Subscriptions, and Settings**, without auxiliary diagnostic pages or background update/overview polling.
- **Desktop and CLI share one backend.** Retains the full `cor` CLI and terminal UI sharing the same backend and configuration.

## Core Features

- **Home:** Power switch and status, routing mode (Rule / Global / Direct), proxy mode (System Proxy / TUN / Off), live speed, and traffic totals.
- **Proxies:** Policy groups, node cards, single/group/all latency tests, search, and sorting.
- **Subscriptions:** Import URLs or local YAML, activate, update, edit, delete, open directory, and view/edit raw YAML.
- **Settings:** Language, autostart, tray speed, mixed port, DNS override, Fake-IP toggle, IPv6, UDP, light/dark theme, accent color, font scale, hardware acceleration, window size, one-click Geo data update, scheduled subscription updates, and periodic latency checks.

## Command Line (`cor`)

Desktop packages include the `cor` CLI and terminal UI:

| Command | Purpose |
| --- | --- |
| `cor` | Open the terminal interface with keyboard, click, and scroll support |
| `cor start` | Start the backend and keep it running after the terminal closes |
| `cor proxy tun` | Enable TUN; first use may require system authorization |
| `cor help` | List all commands |

<p align="center">
  <a href="docs/images/tui-en-0.7.6.png"><img src="docs/images/tui-en-0.7.6.png" width="720" alt="Terminal interface home screen"></a>
</p>

## Installation & Building

Windows (`x64`/`arm64`) installers, macOS (`arm64`/`x64`) DMGs, and `.sha256` checksums are built by the [Build Desktop workflow](.github/workflows/build.yml).

### Build from source

Install stable Rust, Python 3.11+, and your platform's native toolchain (MSVC on Windows, Xcode Command Line Tools on macOS). From the repository root:

```sh
python3 scripts/prepare-resources.py
cargo build --release --target-dir target/desktop -p clash-of-rust -p clash-desktop-ui -p clash-cli --bins --locked
```

Keep the desktop host (`clash-of-rust`) and UI binary (`clash-desktop-ui`) in the same directory.

## License

Original code is licensed under [GPL-3.0-only](LICENSE). Third-party notices and licenses are preserved in [THIRD-PARTY-NOTICES.txt](resources/THIRD-PARTY-NOTICES.txt). mihomo and Slint are used under GPL-3.0.
