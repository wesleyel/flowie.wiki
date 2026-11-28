# 下一阶段排期：1.0 → 同步 → Linux → iOS → 浏览器

状态：定稿（2026-11-26）。本文只保留顺序、里程碑、架构决策（§3）、降险实验（§4）与风险（§5）；各领域的详细设计与任务进度分片管理：

- 同步：[按节点同步](Per-Node-Sync) · [TODO-sync](TODO-sync)
- iOS 与跨平台：[iOS 原生版与跨平台解耦](iOS-Cross-Platform) · [TODO-ios](TODO-ios)
- 浏览器：[浏览器端](Web-Client) · [TODO-web](TODO-web)
- 桌面与 Linux：[Linux 版（预览）](Linux) · [用户反馈汇总](Feedback) · [TODO-desktop](TODO-desktop)
- 排期与历史验收记录：[TODO-release](TODO-release)

## 0. 结论先行

- **顺序**：1.0.0 桌面正式版 → 同步 1.1（自建先行，CloudKit 并行验证）→ iCloud → Linux 预览（并行）→ iOS 原生 v1 → 浏览器。
- **合并逻辑全平台只有一份，用 Rust 写**：GPUI 桌面、Swift iOS（经 UniFFI）、浏览器（wasm）调的是同一个引擎、同一个 `flowie-doc`。
- **平台差异只放在两处**：每个平台各一个同步 driver，和一层界面外壳。新逻辑写一次，界面每个平台各写一次。
- **每个里程碑都能单独发布**，且用户能感知到价值；同步在 beta 阶段放在设置里，先自用验证。

## 1. 里程碑

人周按「单人 + AI 辅助」估算（合计约 18–21 人周，日历 5–6 个月）。

| # | 版本 | 内容 | 人周 | 验收 | 明确不做 |
|---|---|---|---:|---|---|
| **M0** | 1.0.0 | P0.1 确定性 ID → R1 抽出 Workspace → P0.2 星标字段 → P0.3 字符串分数索引 → P0.4a 可达性推导 → P0.5 软删除 → 迁移框架（见[同步](Per-Node-Sync)） | 2–2.5 | 三端已验收并合入 `main`，`BASELINE` 冻结为 5 | P0.4b、P0.6、P0.7 |
| **L** | Linux 预览 | 窗口装饰、MCP socket 路径、输入法冒烟测试、AppImage 和 tar.gz（见 [Linux](Linux)） | 1–2 | Ubuntu ARM64 预览验收通过，待随版本发布 | Flatpak、deb、官方支持 |
| **M1** | 1.1 同步 | P0.4b、P0.6、P0.7（走迁移），P1 引擎与收敛测试，P2 自建服务器，P3 App 集成 | 6–7 + 2 周自用 | 桌面三端互相同步；CI 有端到端集成测试（代码与本地联调已完成） | 三方文本合并、E2EE、Docker 发布、CloudKit Web |
| **M2** | 1.1 或 1.2 | P4 CloudKit：最低 macOS 14，Swift 包 `FlowieCloudKit`，`flowie-cloudkit`，entitlements，Dashboard 部署 schema | 3–4 | 两台 Mac / Mac + iPhone 通过 iCloud 同步（代码已完成，待开发者后台配置与真机联调） | — |
| **M3** | iOS v1 | SwiftUI 外壳 + UIKit 高密度大纲页，UniFFI 调 `flowie-doc`，本地 SQLite + outbox，App Intent 速记，移动到…、最近删除、图片缩略图，App Store 版只走 iCloud，最低 iOS 26，Universal Purchase | 5–6 | 见 [iOS §2.4](iOS-Cross-Platform) 与 [iOS §8](iOS-Cross-Platform)（Step 1–7 代码与模拟器验收已完成，待真机签名与 TestFlight） | 公式渲染、插入图片、拖拽、MCP、分享扩展（放到 iOS 1.1） |
| **M4** | 以后 | 浏览器：TS 界面 + wasm 核心，本地优先、自建同步可选，功能对齐 macOS（见 [浏览器端](Web-Client) §3） | — | 主体与离线 OPFS/SW 已验证；2026-11-28 定下对齐范围，任务见 [TODO-web](TODO-web) | — |

## 2. 先后与交错

```
M0  P0.1 ─ R1 ─ P0.2 ─ P0.3 ─ P0.4a ─ P0.5 ─ 迁移框架 ─▶ 1.0.0
       └─ deny wrappers · core 拆 feature · 时间注入 · wasm CI 检查（随 R1 一起）
    并行：CloudKit 技术验证（2–3 天）· Linux 预览
M1  P0.4b ─ P0.6 ─ P0.7 ─ P1 ─ P2 ─ P3 ─▶ 1.1（自建）
M2  P4（技术验证顺利 → 与 M1 同一版发布；否则 1.2）
M3  flowie-ffi ─ iOS 界面（Op 按需搬进 flowie-doc）─ TestFlight（与 P3/P4 并行）─▶ iOS v1
    iOS 1.1：分享扩展（inbox 文件）
M4  浏览器
```

- **R1 排在 P0.5 之前**：P0.5–P0.7 与 `apply_remote` 共用同一条提交路径，先抽出 `flowie-doc::Workspace` 只改一次。
- **P0.4 拆两半**：可达性推导（P0.4a）进 1.0 支撑软删除；解环/孤儿/「同步中」容器（P0.4b）随 1.1 同步。
- **Linux 与数据层完全解耦**：自建同步上线即自动获得同步能力。

## 3. 已决定（ADR）

1. **1.0 带哪些 P0**：P0.1、R1、P0.2、P0.3、P0.4a、P0.5 + 迁移框架，趁迭代期把会改变数据含义的项一次做完；P0.7 的新增列/表在 1.1 走迁移补上。
2. **从 1.0 起废除「不写迁移」**：`store::open` 按 `PRAGMA user_version` 逐步升级并自动备份；保持 `BASELINE = 5` + 有序 `MIGRATIONS`（不引入 `rusqlite_migration` / `refinery` / Atlas）。
3. **后端顺序**：自建先行（唯一跨全平台、CI 可测）；CloudKit 并行验证；iOS App Store 版只走 iCloud，自建仅保留在调试版与 TestFlight。
4. **iOS 用原生界面**：放弃 GPUI-on-iOS（缺 VoiceOver、`UITextInteraction`、硬件键盘事件）；桌面三端继续 GPUI。
5. **旧的 `flowie-session` 大重构取消**：改为薄的 `flowie-doc`（`Workspace` + `Op` + `Outcome`），按键语义在出现第二个使用方（iOS）时下沉。
6. **文件夹后端不做**：iCloud Drive 后台不可读、iOS 无 Syncthing，以后可作为第三个 driver（同步 P5）。
7. **`collapsed` 不同步**：每台设备各自记录。
8. **浏览器用 TS 界面（轻量框架）+ wasm 核心**：不用 `gpui-pre-web`；同样使用 SQLite（sqlite-wasm + OPFS），schema 只有一份。
9. **定价**：在现有 `flowie.spokey.cn` 上增加 iOS 平台做 Universal Purchase，不做订阅（iCloud 用用户配额，自建用用户机器）。
10. **平台分级**：一级 macOS、iOS；二级 Windows；三级 Linux（预览，靠社区反馈补齐覆盖）。
11. **iOS v1 范围与界面（2026-11-27）**：大纲页用 UIKit（默认字号一屏 20 行以上）；含移动到…、显示/隐藏已完成、最近删除、图片缩略图；四标签（今天/Home/星标 + 搜索）；最低 iOS 26；iCloud 在 Mac 与 iPhone 跑通且带 CloudKit 的 Mac 版上线后才发布。

## 4. 降险实验（技术验证）

| 实验 | 时机 | 状态 | 通过标准 |
|---|---|---|---|
| CloudKit + UniFFI 双平台链接 | M0 并行 | 代码与离线检查已完成，待真机实测 | SwiftUI 空壳与 Rust macOS 二进制均可链接、符号不裁掉；双机同步 1000 条；评估 2 万条限流与回调线程 |
| 树语义收敛模型（`708bdf6`） | M1 开工前 | 已完成 | 独立模型 + proptest：3 副本乱序/重复/移动/删除/恢复/清除后状态一致、无环、不丢内容 |
| wasm 编译与 sqlite-wasm | R1 / M4 | 已完成 | `wasm32-unknown-unknown` 检查进 CI；rusqlite + `sqlite-wasm-rs` + OPFS 验证通过 |
| Wayland 窗口装饰 | Linux 预览 | 已完成 | 嵌套 GNOME Wayland 客户端装饰可用 |

## 5. 风险

- **燃尽**：同步是长隧道，对策是按里程碑独立发布、先藏在设置里自用。
- **丢数据就是一星差评**：首次同步前自动快照、冲突副本找回、界面标 beta、自建收敛测试进 CI。
- **CloudKit**：无法进 CI；Production schema 部署后不可删字段（因此用单加密字段 `envelope` 打包 JSON）；需验证开发/生产环境隔离与换账户。
- **App Review**：iOS 为全新 App 送审，须满足 4.2.3 独立离线可用；GPL 与 App Store 条款冲突，接受外部贡献前需先有 CLA。
- **GPUI 上游**：`gpui-kit` 锁在 `=0.10.0`，每次升级须重做 macOS 私有 API 补丁；Linux 增加一份上游跟踪成本。
- **长期负担**：五个平台靠一次性买断养活，严格按 §3.10 分级投入。
