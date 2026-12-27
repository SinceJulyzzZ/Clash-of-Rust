# Clash-of-Rust Minimal Fork (`minimal`)

本分支基于 `Fu021/Clash-of-Rust` 精简，面向 **Windows (`x64`/`arm64`) 与 macOS (`arm64`/`x64`)**，以极简界面与更低内存占用为目标。

## 保留内容

- **核心与代理**：
  - Mihomo 内核集成、订阅自带分流规则（规则 / 全局 / 直连）
  - 系统代理与 TUN 全局接管、代理组与节点切换、节点/分组/全部测速、搜索与排序
  - 托盘常驻 + 独立 UI 进程（关闭窗口自动释放 `clash-desktop-ui` 内存，默认 Slint 软件渲染）
- **4 个桌面页面**：
  - **首页**：连接开关与状态、路由模式（规则/全局/直连）、代理模式（系统代理/TUN/关闭）、实时速率与累计流量
  - **代理**：代理组、节点卡片、测速、搜索、排序
  - **订阅**：导入链接/本地 YAML、启用、更新、编辑、删除、打开目录、查看/编辑源码
  - **设置**：语言、自启动、托盘速率、混合端口、DNS 覆盖、Fake-IP 开关、IPv6、UDP、主题模式/强调色/字号/硬件加速/窗口大小、**Geo 数据一键更新**、订阅自动更新与定时测速间隔
- **命令行客户端**：完整保留 `apps/cli`（`cor`）
- **构建工作流**：`.github/workflows/build.yml` 覆盖 Windows (`x64`/`arm64`) 安装包与 macOS (`arm64`/`x64`) DMG

## 移除内容

- **移动端与非目标平台**：`apps/android`、`apps/ios`、`crates/mobile-ffi`、`crates/client-ui/ui/mobile`、`native/mihomo-mobile`、`vendor/slint-android-activity`、`website/`、`wrangler.toml`、Linux 打包文件与各发行版兼容工作流
- **桌面非核心页面（9 个）**：连接（Connections）、规则编辑器（Rules + 快捷规则）、日志（Logs）、网络诊断（Network）、IP 检测（IP Check）、AI / Claude 检测与保护（AI Check）、Fake-IP 排除项编辑器、局域网共享页面、内核版本管理器（Core Manager / Oxidepath 预览）
- **桌面后台轮询与视觉包袱**：首页自动网络概览探测（`NetworkOverview`）、首页近期连接列表、应用/内核自动检查更新轮询、启动系统通知权限弹窗与测试通知、冬季主题商店与装饰图片资源；Mihomo 运行时 `log-level` 调整为 `warning` 以减少日常日志分配
