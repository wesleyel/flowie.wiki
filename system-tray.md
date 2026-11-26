# Windows / Linux 系统托盘与关闭窗口行为

背景：Windows 和 Linux 用户常希望点击窗口关闭按钮（×）时让应用常驻系统托盘而不是直接退出，避免频繁冷启动，同时保证 MCP 后台访问持续可用（见 [用户反馈汇总](feedback.md)）。macOS 保持原生行为，不使用托盘。

## 设计与行为

- **平台范围**：仅 Windows 和 Linux；macOS 保持 `QuitMode::LastWindowClosed` 与原有关闭流程不变。
- **关闭窗口 vs 明确退出**：
  - 点击窗口 `×`（含 Linux 自绘标题栏关闭按钮、`Alt+F4`）按 `config.close_action` 决定：`ask`（默认，每次询问）/ `tray`（隐藏到系统托盘）/ `quit`（直接退出）。
  - `Ctrl+Q`、「文件 → 退出 Flowie」与托盘菜单「退出 Flowie」始终彻底退出（先 flush 数据库，失败时弹未保存确认框；若窗口已隐藏在托盘则先重新打开窗口再提示）。
- **关闭确认弹窗**：默认 `ask` 模式下弹出模态框，提供「隐藏到托盘」「直接退出」「取消」按钮，以及「记住我的选择」复选框（勾选后会持久化到 `settings.json` 的 `close_action`）。
- **设置项**：「设置 → 通用」（仅 Windows / Linux 显示）提供三段切换（每次询问 / 隐藏到托盘 / 直接退出）。
- **无托盘环境自动降级**：当平台托盘不可用时（例如默认 GNOME 未安装 AppIndicator 扩展、无 `org.kde.StatusNotifierWatcher` 宿主），关闭窗口自动降级为直接退出，并在设置页给出提示，避免窗口关闭后用户找不到入口。

## 实现方式

- **窗口生命周期**：GPUI 的 Windows/Linux 后端未实现 `hide()`，因此改为 `QuitMode::Explicit` + `WindowHost` 托管单个 `Entity<Outline>`。隐藏到托盘时关闭 GPUI 窗口（顺带释放渲染资源），进程、托盘与 MCP socket 继续运行；点击托盘、二次启动（`app.activate`）或打开 `.flowie` 文件时用同一 `Outline` 重建窗口并恢复位置与滚动状态。
- **Windows 托盘**（`app/tray.rs`）：复用已在依赖树中的 `windows-sys`，独立消息线程创建隐藏顶层窗口（接收 `TaskbarCreated` 广播以在 `explorer.exe` 重启后自动重建图标），通过 `Shell_NotifyIconW` 和原生右键菜单支持点击显示与退出。
- **Linux 托盘**（`app/tray.rs`）：复用已在依赖树中的 `zbus`（纯 Rust D-Bus，零 GTK / libappindicator 依赖）与 `png`，实现 `org.kde.StatusNotifierItem` + `com.canonical.dbusmenu`，内嵌 32×32 ARGB 图标并定期检测 `StatusNotifierWatcher` / `IsStatusNotifierHostRegistered` 实时反映托盘可用性。
