<p align="center">
  <img src="resources/icons/app.png" width="80" height="80" alt="Clash of Rust 图标">
</p>
<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="resources/icons/wordmark-dark.svg">
    <img src="resources/icons/wordmark-light.svg" width="320" alt="Clash of Rust">
  </picture>
</h1>

<p align="center">
  <a href="README.en.md" lang="en">English</a> · <a href="MINIMAL.md">精简说明 (MINIMAL.md)</a>
</p>
<p align="center">极简桌面代理客户端 · Windows &amp; macOS · 关窗释内存 · 命令行</p>
<p align="center">
  <a href="https://github.com/SinceJulyzzZ/Clash-of-Rust/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/SinceJulyzzZ/Clash-of-Rust/build.yml?branch=minimal&amp;label=Build" alt="minimal 分支构建状态"></a>
</p>

本仓库默认分支（`minimal`）基于 [Fu021/Clash-of-Rust](https://github.com/Fu021/Clash-of-Rust) 精简而来，基于 **Rust + Slint + mihomo**，面向 **Windows (`x64`/`arm64`) 与 macOS (`arm64`/`x64`)**，以极简界面与更低内存占用为目标。完整的保留与移除清单见 [MINIMAL.md](MINIMAL.md)。

- **关窗即释放界面内存**：桌面宿主与独立窗口进程（`clash-desktop-ui`）分离，关闭窗口后界面进程随即退出，仅留后台与托盘（默认 Slint 软件渲染，可选硬件加速）。
- **4 页极简桌面界面**：只保留 **首页、代理、订阅、设置** 四个核心页面，移除非核心工具页与后台网络/更新轮询。
- **桌面与命令行共用后台**：完整保留 `cor` 命令行与终端界面，与桌面端共用同一后台与配置。

## 核心功能

- **首页**：连接开关与状态、路由模式（规则 / 全局 / 直连）、代理模式（系统代理 / TUN / 关闭）、实时速率与累计流量。
- **代理**：代理组、节点卡片、节点/分组/全部测速、搜索与排序。
- **订阅**：导入链接或本地 YAML、启用、更新、编辑、删除、打开目录、查看与编辑源码。
- **设置**：语言、开机自启动、托盘速率、混合端口、DNS 覆盖、Fake-IP 开关、IPv6、UDP、浅/深色主题、强调色、字号、硬件加速、窗口大小、Geo 数据一键更新、订阅自动更新与定时测速间隔。

## 命令行 (`cor`)

桌面安装包均附带 `cor` 命令行与终端界面：

| 命令 | 作用 |
| --- | --- |
| `cor` | 打开终端界面，支持键盘、鼠标点击和滚轮 |
| `cor start` | 在后台启动，关闭终端后继续运行 |
| `cor proxy tun` | 启用 TUN，首次开启可能需要系统授权 |
| `cor help` | 查看全部命令 |

<p align="center">
  <a href="docs/images/tui-0.7.6.png"><img src="docs/images/tui-0.7.6.png" width="720" alt="终端界面首页"></a>
</p>

## 安装与构建

预构建产物（Windows `x64`/`arm64` 安装包、macOS `arm64`/`x64` DMG 及 `.sha256` 校验文件）由 [Build Desktop 工作流](.github/workflows/build.yml) 自动构建。

### 本地编译

准备 Rust stable、Python 3.11+ 和对应平台的原生工具链（Windows 使用 MSVC，macOS 使用 Xcode Command Line Tools）。在仓库根目录运行：

```sh
python3 scripts/prepare-resources.py
cargo build --release --target-dir target/desktop -p clash-of-rust -p clash-desktop-ui -p clash-cli --bins --locked
```

桌面宿主与界面程序需放在同一目录下运行。

## License

原创代码采用 [GPL-3.0-only](LICENSE)，保留上游第三方组件声明与许可证（见 [THIRD-PARTY-NOTICES.txt](resources/THIRD-PARTY-NOTICES.txt)）。mihomo 与 Slint 按 GPL-3.0 使用。
