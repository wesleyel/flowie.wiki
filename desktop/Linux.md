# Linux 版（预览）

目标：发布 Linux 本地版，标为「预览」。这件事和数据层完全解耦，可以插在 1.0 和同步开发的空档里做，比如等审核、等 CloudKit 配置的时候。自建同步（1.1）上线那天，Linux 自动就能同步。iCloud 在 Linux 上不提供，因为 CloudKit Web 不做。

## 现状

本地预览已实现并通过本轮验收。PR CI 运行检查；`v1.0.0` 标签触发 x86_64 的 tar.gz 和 AppImage 打包，ARM64 虚拟机验收不代表提供 ARM64 正式下载包。实测环境和覆盖范围见 [排期与发布 TODO](TODO-release)。

## 实施与覆盖

| 项 | 原问题 | 实现与测试 |
|---|---|---|
| **窗口装饰** | GNOME Wayland 不提供服务端装饰，窗口缺少标题栏和操作按钮 | 请求服务端装饰，必要时回退到 Flowie 自绘的菜单栏拖动区、按钮和缩放边缘；`FLOWIE_X11=1` 可兜底。已在嵌套 GNOME Wayland 验证还原和关闭，未覆盖 KDE 及完整拖动/缩放矩阵 |
| MCP socket | 原先使用 `/tmp` | 优先 `$XDG_RUNTIME_DIR`，再退到 `/run/user/<uid>` 和 `/tmp`。Ubuntu 实测 MCP 能连接运行中的 GUI 并读写 |
| 输入法 | 中文组字需在不同桌面后端验证 | 嵌套 GNOME Wayland + IBus 仓颉五代已验证预编辑、候选和上屏落库；fcitx5、X11 XIM 未覆盖 |
| 文件对话框与字体 | 无 xdg-desktop-portal 时文件选择器可能打不开；CJK 依赖系统字体 | 文件对话框失败时有提示；portal 和 Noto CJK 依赖已写入构建说明，未实测缺 portal 的路径 |
| 渲染与窗口位置 | Wayland 不允许客户端自行设置窗口位置；虚拟机与真机 GPU 有差异 | 验收覆盖软件渲染的 X11 和嵌套 Wayland；原生 GPU、分数缩放及位置恢复未专项验证 |
| 打包 | 缺 Linux 下载包和桌面集成 | 已提供 tar.gz、AppImage、`flowie.spokey.cn.desktop`、图标和 `.flowie` MIME 定义；Ubuntu ARM64 上两个包均已启动，AppImage 使用 FUSE 直接运行 |

## 不做

- Flatpak：它会把数据目录重定向到 `~/.var/app`，还要另外验证 MCP socket 能否和宿主共享。等有需求再做。
- deb、rpm。
- 官方的 AUR 包，交给社区维护。
- 官方支持承诺。Linux 是三级平台（[排期 §3](Release-Plan)），预览版靠社区反馈。

## 验收与已知问题

- 2026-11-26：Ubuntu ARM64 预览验收通过，本轮不再补测；尚未覆盖的桌面环境、输入法和 GPU 配置留作后续兼容性测试。
- 已修复（2026-11-28，`601e47a`）：X11/Openbox 下永久删除确认框的英文风险说明被裁切。原因是 GPUI 在 Linux 没有原生提示框，兜底框固定 288px 且说明不换行；现在 Linux 上的 `window.prompt` 都画成 Flowie 自己的 sheet（`ui/prompt.rs`）。
- 文档：README、官网、`llms.txt` 只加 Linux 的下载入口和「预览」标注，不写 Linux 的 UX 细节。
