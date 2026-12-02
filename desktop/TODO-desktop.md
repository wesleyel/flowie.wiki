# 桌面端、Linux 与用户反馈 TODO

## 待办 · Next

- [x] 修复 Linux X11/Openbox 下永久删除确认框英文风险说明裁切 @low #linux
  2026-11-28 修复（601e47a）：Linux 上用 cx.set_prompt_builder 换成 Flowie 自己的 sheet（ui/prompt.rs），文字在 400px 内换行，跟随主题；GPUI 兜底框固定 288px 且说明不换行。Mac 上强制开启渲染核对过；Linux 真机待下次验收。
- [x] 修复 Linux AppImage 缺少 libxkbcommon-x11 动态库 @low #linux
  2026-11-28 实现（6c8bcef）：bundle-linux.sh 用 ldd 找到构建机上的三个库拷进 usr/lib，patchelf --force-rpath 设 $ORIGIN/../lib（libxkbcommon-x11 设 $ORIGIN）；linux-deps.sh package 补 patchelf；release.yml 解包 AppImage 用 ldd 校验三个库都来自包内。待手动触发 Desktop Packages 或下次发版验证。
- [x] 图片支持 SVG、caption 开头删除转为普通节点、文本中插入图片转为图片节点 @medium #image
- [x] 支持 PageUp/PageDown/Home/End 导航及 Shift+End 等选区快捷键 @medium #editor
- [x] 设置页重设计：分类侧栏 + 搜索、分组卡片行、设置组件（PR #31） @medium #settings #ui
  参考：侧栏顶部搜索设置，按分类分组（选项 / 集成），图标 + 名称，选中为灰色填充；右侧内容为分组卡片，每行左侧标题+说明、右侧控件，行间分隔线。
  组件放在 flowie-ui：SettingsGroup、SettingRow、NavItem、Switch，替换 SettingField。

## 长期 · Later

- [ ] 反链条目优化：行内样式、隐藏当前页链接、长条目默认 3 行折叠 @low #backlink
  详见 [Backlink-Entries](Backlink-Entries)：底部引用来源（`outline/rows.rs:120`）与引用弹窗（`overlays/popover.rs:242`）当前经 `markup::plain_text` 去掉了行内样式。
- [ ] 全局快捷键呼出 Quick Capture 小窗（直接记入今天日记） @low #feedback
  社区功能许愿（Discussion #7），按规则记录待排期，未明确要求前不实现。
- [ ] Linux 后续桌面环境与输入法兼容性覆盖 @low #linux
  待补覆盖：KDE、fcitx5、X11 XIM、原生 GPU 与分数缩放、缺 xdg-desktop-portal 路径（见 [Linux](Linux)）。
- [ ] MCP `agent/tools.rs` 按需迁移调用 `flowie-doc` Op（R2） @low #refactor
  不阻塞任何里程碑，按需重构（见 [iOS §3.2](iOS-Cross-Platform)）。

## 已完成 · Done
