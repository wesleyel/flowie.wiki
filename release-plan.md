# 下一阶段排期：1.0 → 同步 → Linux → iOS → 浏览器

状态：定稿（2026-11-26）。四个角色（同步、平台解耦、iOS、交付节奏）讨论了两轮，每个角色都只和协调人对话，由协调人汇总分歧、交给各方反驳。这里只记顺序、范围、依赖和决定，各领域的细节在对应条目里：

- [按节点同步](per-node-sync.md)
- [iOS 原生版与跨平台解耦](ios-cross-platform.md)
- [Linux 版（预览）](linux.md)

## 0. 结论先行

- **顺序**：
  1. 1.0.0 正式版：把会锁死格式的 P0 做完，加上迁移框架。
  2. 同步 1.1：自建服务器先开发，CloudKit 技术验证同时进行。
  3. iCloud。
  4. Linux 预览版：和 1、2 并行做。
  5. iOS 原生 v1。
  6. 浏览器。
- **合并逻辑全平台只有一份，用 Rust 写**：GPUI 桌面、Swift iOS（经 UniFFI）、浏览器（wasm）调的是同一个引擎、同一个 `flowie-doc`。
- **平台差异只放在两处**：每个平台各一个同步 driver，和一层界面外壳。新逻辑写一次，界面每个平台各写一次。
- **每个里程碑都能单独发布**，而且用户能感知到价值。同步在 beta 阶段放在设置里，先自己日常使用。

## 1. 里程碑

人周按「单人 + AI 辅助」估算。

| # | 版本 | 内容 | 人周 | 验收 | 明确不做 |
|---|---|---|---|---|---|
| **M0** | 1.0.0 | P0.1 确定性 ID → R1 抽出 Workspace → P0.2 星标字段 → P0.3 字符串分数索引 → P0.4a 可达性推导 → P0.5 软删除 → 迁移框架（见[同步 §7.1](per-node-sync.md)） | 2–2.5 | 现有测试全部通过；1.0 之后的格式变化都能自动升级；App Store 正式发售 | P0.4b、P0.6、P0.7 |
| **L** | Linux 预览 | 窗口装饰、MCP socket 路径、输入法冒烟测试、AppImage 和 tar.gz（见 [Linux](linux.md)） | 1–2 | GNOME 和 KDE 上窗口能拖动、能关闭，fcitx5 能输入中文 | Flatpak、deb、官方支持 |
| **M1** | 1.1 同步 | P0.4b、P0.6、P0.7（走迁移），P1 引擎加收敛性质测试，P2 自建服务器，P3 App 集成（设置页、状态图标、首次同步向导、同步前快照） | 6–7，另加 2 周日常使用 | Mac、Windows、Linux 之间互相同步；CI 里有端到端集成测试 | 三方文本合并、E2EE、Docker 发布、CloudKit Web |
| **M2** | 1.1 或 1.2 | P4 CloudKit：最低系统升到 macOS 14，Swift 包 `FlowieCloudKit`，entitlements，在 Dashboard 部署 schema | 3–4 | 两台 Mac 通过 iCloud 同步 | — |
| **M3** | iOS v1 | SwiftUI + UIKit 原生界面，UniFFI 调 `flowie-doc`，本地 SQLite + outbox，「记到今天日记」的 App Intent，iCloud 为主、自建标 beta，Universal Purchase | 5–6 | 见 [iOS §2.4](ios-cross-platform.md) | 公式渲染、插入图片、拖拽、MCP、分享扩展（放到 iOS 1.1） |
| M4 | 以后 | 浏览器：TS 界面 + wasm 核心，只接自建 | — | — | — |

合计约 18–21 人周，按日历算 5–6 个月。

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

- **R1 必须排在 P0.5 之前。** P0.5、P0.6、P0.7 和 `apply_remote` 改的都是同一条提交路径（`outline/history.rs` 的 `commit_with_imports_and_trash` 加 `main.rs` 的打开流程）。先把它抽到不依赖 GPUI 的地方，就只需要改一次。R1 限时 3 天，行为不变，一个 commit 完成，不能慢慢长成旧方案里的大 session。
- **P0.4 拆成两半。** 软删除需要「节点能不能显示」由视图层推导，所以 P0.4a 放在 1.0 里。解环、孤儿、「同步中」容器只有多设备才用得到，放在 P0.4b，随 1.1 一起做。
- **Linux 和数据层完全解耦**，可以插在 1.0 和同步的空档里做，比如等审核、等 CloudKit 配置的时候。自建同步上线那天，Linux 自动就能同步。

## 3. 已决定（2026-11-26）

1. **1.0 带哪些 P0**：P0.1、R1、P0.2、P0.3、P0.4a、P0.5，加迁移框架。理由是趁「迭代期不写迁移」的规则还有效，把会改变已有数据含义的项（ID、星标、rank、删除）一次做完，能少写 3 段迁移。P0.7 的列和表都是新增的，1.1 用 `ALTER TABLE` 补上即可，已有节点的时钟从 `modified` 推出来。
2. **从 1.0 起废除「不写迁移」**：迁移框架放在 `store::open` 里，按 `PRAGMA user_version` 逐步升级，升级前先把库复制成备份。CLAUDE.md 和对应的 memory 在发布 1.0 的那个 commit 里一起改。在那之前规则照旧。
   - 迁移框架保持现状：`BASELINE` + 有序的 `MIGRATIONS` 列表，用 `user_version` 记录版本，按顺序执行，不做乱序补缺。不换成 `rusqlite_migration` / `refinery`，开发流程里也不引入 Atlas（2026-11-26 决定）。
   - **发布 1.0 的那个 commit 里，把 `BASELINE` 定为 5。** 开发期间格式 4 出现过好几种表结构（P0.3、P0.2、P0.5 各改过一次），把 `BASELINE` 升到 5，这些开发库就会都被当作 rc 库挪到一边，不会被当成合法的 1.0 库打开。
3. **后端顺序**：
   - 自建先开发，它是第一个给用户用的后端。Linux、Windows、浏览器只能用它，它也能在 CI 里完整测通。
   - CloudKit 的技术验证从 M0 起并行做。验证顺利，两个后端同一版发布；不顺利，自建先发，iCloud 下一版再发。
   - iOS 首发以 iCloud 为主，自建标 beta。HTTP driver 就是 Rust 现成的那一份，iOS 不用另写。
4. **iOS 用原生界面**，放弃 GPUI-on-iOS。原因：VoiceOver、系统的文本选择手柄和编辑菜单、硬件键盘事件，GPUI 的 iOS 后端都缺；而 iOS 只需要一个精简版。桌面三端继续用 GPUI。
5. **旧的 flowie-session 大重构取消**，改成薄的 `flowie-doc`（Workspace + Op + Outcome）。按键语义等出现第二个使用方时再下沉，iOS 就是这个第二个使用方。
6. **文件夹后端不做**，指的是把每个 actor 的追加日志放进 iCloud Drive 或 Syncthing。原因：iOS 后台读不到 iCloud Drive；iOS 上没有 Syncthing；用户要的是「自建服务器」。以后可以作为第三个 driver（同步 P5）。
7. **`collapsed` 不同步**，每台设备各自记录。
8. **浏览器用原生 TS 界面加 wasm 核心**，不用 `gpui-pre-web`。浏览器端也用 SQLite（sqlite-wasm + OPFS），schema 只有一份。
9. **定价**：
   - 在现有 App 记录（`flowie.spokey.cn`）上加 iOS 平台，做 Universal Purchase，老用户自动获得 iOS 版。
   - 涨价（倾向 $9.99）要等 iOS 和同步都稳定以后再定，beta 期间不涨。
   - 不做订阅：iCloud 用的是用户自己的配额，自建服务器是用户自己的机器，开发者没有持续成本。
10. **平台分级**：一级 macOS、iOS；二级 Windows；三级 Linux（预览版，靠社区反馈）。

## 4. 降险实验（技术验证）

| 实验 | 时机 | 时长 | 通过标准 |
|---|---|---|---|
| CloudKit + UniFFI 双平台链接 | M0 期间并行 | 2–3 天 | 用 stub 引擎导出 UniFFI 绑定，`FlowieCloudKit` 接开发容器。SwiftUI 空壳和 Rust macOS 二进制都能链接，Swift 调的 UniFFI 符号没被裁掉。两台设备同步 1000 条。记录冷启动全量上传 2 万条的耗时（每批上限 400 条，有限流）。弄清委托回调跑在哪个线程。确认 Developer ID 签名的构建能不能通过 provisioning profile 拿到 CloudKit |
| 树语义收敛模型 | M1 开工前 | 2 天 | 约 300 行的独立模型加 proptest：3 个副本随机移动、删除、恢复、新增子节点，最终状态一致、无环、不丢未删除的内容。另外覆盖一种情况：节点过保留期被真正清除后，离线设备回来往它下面加子节点 |
| wasm 编译 | 随 R1 | 1 天 | `cargo check -p flowie-core --no-default-features --target wasm32-unknown-unknown` 列出全部阻塞点，并确定 `store` / `writer-thread` 的 feature 怎么拆。rusqlite 能否在 wasm 上用，留到浏览器开工前再验证 |
| Wayland 窗口装饰 | Linux 预览开工时 | 1 天 | GNOME 上客户端装饰的拖动、关闭、缩放都可用 |

## 5. 风险

- **燃尽**：同步是一段好几周看不到新功能的长隧道。对策：每个里程碑单独发布；同步先藏在设置里，自己先用。
- **丢数据就是一星差评**：首次同步前自动快照，加冲突副本，界面上标「beta」，自建服务器的收敛测试进 CI。
- **CloudKit**：没法在 CI 里测；Dashboard 上的 schema 部署到 Production 后收不回来（所以 payload 打包成一个字段）；还要处理开发和生产环境分开、切换账号。
- **App Review**：iOS 是全新 App 送审，要满足 4.2.3「能独立使用」，所以 v1 必须能离线编辑。另外，GPL 和 App Store 条款有冲突，接受外部贡献前要先有 CLA。
- **GPUI 上游**：gpui-kit 锁在 `=0.10.0`，每次升级都要重做 macOS 私有 API 补丁。多支持一个 Linux 后端，就多一份要跟踪的上游。iOS 走原生正好绕开 `gpui-ios`。
- **长期负担**：五个平台只靠一次性买断养活，所以按第 3 节第 10 条分级投入。
