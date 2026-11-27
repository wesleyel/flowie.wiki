# 按节点同步：分层设计与核心规范

状态：已定稿（2026-11-26 初稿与二次修订；2026-11-27 补全 CloudKit 落地约束）。本文保留长期有效的分层设计、数据模型、合并不变量、线上协议与后端规范；实施进度、已完成记录与待办见 [TODO-sync](TODO-sync)。

目标：同一份大纲在多台设备间按节点（bullet）增量同步。后端可以是 CloudKit，也可以是自建服务，引擎只写一份。

## 0. 结论先行

- **同步状态，不同步操作日志**：每个节点是一条记录，每个字段是一个带时钟的 LWW 寄存器，与 CloudKit「单条记录 + 冲突返回服务器版本」模型完全一致，自建服务照此语义实现。
- **服务器只存储，合并全在客户端**：两端走同一套引擎，后续 E2EE 不改协议。
- **合并逻辑全平台只有一份（Rust）**：GPUI 桌面、Swift iOS（UniFFI）、wasm 浏览器共用同一引擎。排除在 Swift 重写、`NSPersistentCloudKitContainer`、Swift 直写 SQLite。
- **四层结构**：模型与持久化（L0）→ Workspace（L2）→ 纯状态机引擎（L1）→ 平台 Driver（L3：桌面 HTTP / Apple CKSyncEngine / 浏览器 fetch / MemoryServer）。不设统一的阻塞式 `Remote` trait。
- **自建先开发，CloudKit 并行验证**：自建可进 CI 且覆盖 Windows / Linux / 浏览器；CloudKit 为 Mac App Store 与 iOS App Store 主后端。

## 1. 多设备前置约束（已在 M0 / M1 解决）

| # | 问题 | 落地方案 |
|---|---|---|
| 1 | `f64` rank 精度耗尽触发 `renumber` 同步风暴 | base62 字符串分数索引（ASCII `0-9A-Za-z`，与 SQLite `BINARY` 排序一致），永不重排 |
| 2 | 硬删除 + 本地 `trash` 表无法跨设备同步 | 软删除字段 `deleted_at`（LWW 寄存器），回收站查询被删除子树根；清除写带时钟墓碑 `purged(id, at)` |
| 3 | 日记根、日记页、日记首空行随机 ID 并发重复 | 确定性 UUIDv5：`journal`、`journal/YYYY-MM-DD`、`journal/YYYY-MM-DD/0`，全部按 ID 查找 |
| 4 | 教程随语言/平台不同，不可用确定性 ID | 本机 meta 记教程根 ID；首次同步若本机仅含未改动教程（`content_hash` 比对）则丢弃后全量下载；iOS 不插教程 |
| 5 | `break_cycles` 写回导致各端结果抖动 | 仅在视图推导层确定性解环，不写回存储（§3.4） |
| 6 | 整节点撤销会覆盖远端其他字段修改 | 按字段补丁（`tree/change.rs`），仅在字段当前值仍等于 `after` 时写回 |
| 7 | `meta` 混放本机与内容状态 | 明确区分本机 meta 与同步状态；`collapsed` 不进同步记录、不写 outbox |
| 8 | `starred` / `saved_searches` 整份 JSON 易丢更新 | 星标改为节点字段 `star`（分数索引）；`saved_searches` 走 `Prefs` 记录整份 LWW；`hide_completed`/`zoom`/`scroll`/`window` 留本机 |

## 2. 分层

```
┌──────────────────────────────────────────────────────────────┐
│ L4  App 集成  flowie-app（GPUI）/ iOS App（Swift）/ 浏览器（TS） │
│     设置页 · 状态指示 · 首次同步向导 · 冲突副本                    │
├──────────────────────────────────────────────────────────────┤
│ L3  Driver（每平台一个，负责 IO 与调度）                          │
│     桌面 HTTP：ureq + 线程（flowie-sync feature `http`）         │
│     Apple：CKSyncEngine（Swift 包 FlowieCloudKit）               │
│     浏览器：fetch，跑在 Web Worker 里（flowie-wasm）              │
│     测试：MemoryServer                                           │
├──────────────────────────────────────────────────────────────┤
│ L2  Workspace  flowie-doc（实现 RecordStore + NativeSync）        │
│     打开 · 提交 · apply_remote → ChangeSet · begin/end_edit       │
├──────────────────────────────────────────────────────────────┤
│ L1  Engine  flowie-sync（纯状态机，无 IO，无线程，可编 wasm）      │
│     outbox→记录 · 合并 · 退避策略 · 图片依赖排序 · wire           │
├──────────────────────────────────────────────────────────────┤
│ L0  模型与持久化  flowie-core                                    │
│     Node + 字段时钟 · outbox / bases / purged / sync_state · HLC  │
└──────────────────────────────────────────────────────────────┘
```

依赖方向：`flowie-app` / `flowie-ffi` / `flowie-wasm` → `flowie-doc` → `flowie-sync` → `flowie-core`；`flowie-server` 仅依赖 `flowie-sync::wire`。crate 全图见 [iOS §3](iOS-Cross-Platform)。

## 3. L0 / L1：数据模型与合并规则

### 3.1 时钟

- 写入者按进程分 **actor**（随机 u64，存本机 meta `actor.<role>`，如 `actor.app`；0 留给旧数据推导）；启动时用库内最大时钟初始化 HLC。`device` 继续仅用于界面显示。
- **HLC**：`(wall_ms: u48, counter: u16, actor: u64)`，全序比较；本地写入先 tick，收到远端记录用最大时钟 merge。

### 3.2 节点记录与存储表

```rust
struct NodeRecord {
    id: NodeId,
    created: Hlc,             // 创建时钟，只写一次，不参与 LWW（§3.4 用作「新增优先」）
    fields: Fields<Reg<..>>,  // 每个字段 (value, hlc)
}
// 寄存器字段：
//   position = (parent, rank, from)  —— 原子移动；from 为移动前父节点，供解环用（§3.4）
//   text, note, kind, completed, mirror, image, star, deleted_at
// 不同步：collapsed（本机）
```

- `modified` 由各字段最大 HLC 推导；未单独修改字段前，节点共用一个时钟以降低内存占用。
- 本地存储（format 6）：
  - `nodes` 新增 `clocks BLOB`、`moved_from`、`extra TEXT`（原样往返未知字段，防旧客户端抹掉新字段）、`local_seq INTEGER`（单调递增，预留多进程）；索引 `nodes(parent)`、`nodes(local_seq)`。
  - `outbox(id PRIMARY KEY, dirty_mask INTEGER)`：与 `nodes` 在同一事务写入，`dirty_mask` 用 `hlc::Reg` 位，`hlc::REMOVED`（第 15 位）表示整条删除。
  - `bases(id, etag, record)`：独立表保存最后一次已知服务器版本（含已删除记录），供条件写「本地 ⊔ base」防覆盖与冲突副本判断。
  - `purged(id, at)`：**带时钟的墓碑**，记下硬删除时钟；晚于该时钟的字段写入可让记录继续存在（宁可多留内容，且撤销合并后其他端不丢行）。
  - `sync_state(remote, cursor, account, ...)`：记录各后端游标、账号与上次同步后端（换后端时整份入 outbox 重发）。
- 线上记录类型（`Envelope.kind`）：`Node`、`Prefs`（`saved_searches`）、`Blob`（图片元数据）、`Meta`（`min_writer_version`），后续可扩展 `Import`。

### 3.3 合并

- `merge(local, remote)`：逐字段取 HLC 较大者（交换律、结合律、幂等性）。
- **防覆盖不变量**：后端只存储不合并，因此发送的是「本地 ⊔ base」，条件写校验 base etag；仅当「本地已包含于发出的记录」时才清 outbox。
- 文本字段（`text`、`note`）并发编辑：v1 用 LWW，双方均新于 base 时保留输掉的版本到「冲突副本」（设置 → 同步可恢复或忽略）；v2（P5）可选 diff3。

### 3.4 树结构一致性（纯视图推导，不写回）

- **可达性（P0.4a）**：软删除只标记子树根，节点可见性由祖先链推导。
- **解环（P0.4b）**：环中按 `position` 的 HLC（相同时按节点 ID）取最新一次移动作废，在视图中挂回 `moved_from`；若 `moved_from` 不存在/已清除/仍成环则挂到 ROOT。
- **孤儿与「新增优先」**：父节点软删除但子树存在未删除且 `created` 晚于删除时钟的节点时，该删除作废并恢复显示（只看创建，不看移动/改字）。已知局限：极度偏慢设备离线期间新增可能不触发复活，但留在回收站不会丢。
- **父节点未到达**：视图先隐藏/归入虚拟「同步中」容器，父节点到达后归位；父节点在 `purged` 中的记录显示在顶层。
- **同 rank 排序**：按 `then(a.cmp(b))` 以节点 ID 确定性排序。
- **验证模型**：`crates/flowie-core/tests/sync_model.rs` 与三设备真实 `Tree` 收敛测试覆盖乱序、重复、丢失响应与硬删除墓碑。

### 3.5 图片

- 按 sha256 内容寻址，天然幂等；上传保证 **blob 先于引用它的节点记录**；下载先按 `blobs` 宽高占位再异步拉文件，行高不跳动。
- 远端 blob 名由引擎函数生成（当前 = sha256，E2EE 时改为 HMAC）；服务端 GC 延后至 P5。

### 3.6 同步范围

- **同步**：`nodes`（含软删除）、`blobs` 元数据、图片文件（自建：`/v1/blobs/{name}`；iCloud：增量 `Blob` 记录类型，`NativeSync::next_saves` 把文件排在引用它的节点之前）、星标 `star`、`saved_searches`（`Prefs`）。
- **不同步**：`collapsed`、scroll、window、zoom、hide_completed、unread/seen、写入错误状态、`imports`/`import_bases`（v1 暂不同步）。

## 4. L1：引擎接口与 Driver

引擎无 IO、无线程，由外部 Driver 驱动：

```rust
impl Engine {
    fn next_saves(&mut self, store: &mut dyn RecordStore, limit: usize) -> Vec<Envelope>;
    fn on_saved(&mut self, store: &mut dyn RecordStore, results: Vec<SaveResult>);
    fn on_fetched(&mut self, store: &mut dyn RecordStore, batch: ChangeBatch) -> ChangeSet;
    fn backoff(&self) -> Backoff;
}
```

- 时间和随机数由调用方注入（保证 `wasm32-unknown-unknown` 通过 CI 检查）；`flowie-core` 拆 `store` 与 `writer-thread` feature。
- 收敛测试直接驱动状态机 + `MemoryServer`，不经网络。

### 4.1 线上协议（跨端定死）

`Envelope { v, kind, id, etag, enc, payload }`，适配器只搬运不解析 payload。

| 项 | 决定 | 理由 |
|---|---|---|
| payload 编码 | **JSON**（不用 postcard） | 保留字段名，旧客户端不丢未知字段 |
| 未知字段 | 存入 `nodes.extra` 原样往返 | 跨版本混用不抹掉新字段 |
| 版本控制 | `v` + zone `Meta.min_writer_version` | 旧客户端遇更高要求自动只读并提示升级 |
| HLC / NodeId | HLC `wall12-ctr4-actor16` 十六进制；NodeId 32 位十六进制 | 字典序即时间序，避开 JS `2^53` 精度限制 |
| 枚举 | 字符串标签（如 `"todo"`） | 加值/调序不读错 |
| E2EE 预留 | `enc: {alg, key_id, nonce} \| null` | 后续加密不改协议 |
| 黄金测试向量 | `flowie-sync/testdata/*.json` | native 与 wasm 双端校验 |

## 5. L3：后端 Driver

### 5.1 自建服务器（`crates/flowie-server`）

- axum + SQLite 单二进制；表 `records(zone, id, etag, seq, payload, deleted)`（`seq` 自增游标）与磁盘 `blobs`。
- API：`POST /v1/zones/{zone}/modify`（条件写，冲突返回当前记录）、`GET /v1/zones/{zone}/changes?since={seq}&limit=&wait=30`（长轮询，不做 WebSocket）、`HEAD|PUT|GET /v1/blobs/{name}`（PUT 校验哈希）。
- 认证：管理员 CLI 签发设备 Bearer token，TLS 交反向代理；单 zone 对应单大纲（未来共享子树可独立 zone）。
- 客户端：桌面用 `flowie-sync` `http` feature（ureq 同步线程，不引 tokio）；iOS 调试/TestFlight 复用同一份 HTTP driver；浏览器用 Worker `fetch`。

### 5.2 CloudKit 原生（macOS 14+ / iOS 26+，CKSyncEngine）

- 私有数据库，自定义 zone `Outline`，唯一记录类型 **`Record`**，唯一字段加密字符串 **`envelope`**（放完整信封 JSON，不建索引；完整 schema 见仓库 `docs/sync.md`）。图片暂不走 iCloud，后续作为只增 `Blob`（`CKAsset`）schema 部署。
- **Swift 包 `apple/FlowieKit` 的 `FlowieCloudKit`**：macOS 与 iOS 共用，通过 `CloudSyncHost` 协议转发 `CKSyncEngine` 回调给 `flowie-doc::NativeSync`（放弃 `objc2-cloud-kit`）。
- **macOS（`crates/flowie-cloudkit`）**：`build.rs` 直接调 `swiftc` 编译静态库（非默认关闭 feature，CI 自动覆盖链接；`FLOWIE_CLOUDKIT=0` 或非 macOS 编为空壳）；通过 JSON 消息队列在主线程 `CloudDriver::pump` 应答；先用 `SecTask` 检查 iCloud entitlement，未签名构建（源码/Homebrew/GitHub）直接提示不可用而不碰 `CKContainer`；因 GPUI 不转发静默推送，辅以每分钟轮询兜底。
- **iOS**：启动即注册 `remote-notification` 静默推送；首次同步先拉后发；zone 被删时自动重建整份重发；换账户重置状态并重发。
- **已知限制**：单条记录超过 CloudKit 1 MB 上限会存不上；退出 iCloud 保留本机大纲不删；图片暂显示占位图。

### 5.3 CloudKit Web Services（不做）

Windows / Linux 不接 iCloud Web，统一走自建服务器。

### 5.4 MemoryServer

进程内 `HashMap + seq`，可注入延迟、乱序、重复与条件写冲突，驱动全部收敛测试。

## 6. L2 / L4：Workspace 与 App 集成

- **远端变更入 UI**：`Workspace::apply_remote(records) -> ChangeSet`（与本地 Op 的 `Outcome` 同类型），不进 undo / outbox，整批写入后仅重推导一次视图。
- **正在编辑的行**：本地缓冲优先，输入法组字期间绝不改焦点行，失焦后按字段合并（复用 `7091bf6` 保留待提交编辑逻辑，写在 `flowie-doc` `begin_edit` / `end_edit`）。
- **iOS 生命周期与多进程**：v1 不做多进程写库，进后台前必须 `end_edit` + `flush` 释放文件锁（防 `0xdead10cc`）；`local_seq` 预留给未来小组件。
- **首次同步**：同步前自动 `VACUUM INTO` / `.flowie` 快照；云端空则全量上传；本机空或仅未改教程则全量下载；两边都有数据则合并并集或提供「从服务器重新开始」（旧库改名保留）。
- **UI 与生态**：设置 → 同步（关闭 / iCloud / 自建）、顶栏状态图标、冲突副本找回界面、MCP 写入自动入同步、教程增加同步一课。

## 7. 实施阶段与进度

阶段进度（M0/M1/P0–P4 代码已完成项）与剩余待办（真机联调、CloudKit Dashboard 部署 Production、P5 增强项）已迁移至 [TODO-sync](TODO-sync) 统一管理。

## 8. 已决定

1. `collapsed` 不同步；软删除保留期沿用回收站规则，跨设备以服务端时间为准。
2. 自建认证 v1 用设备 token、长轮询（不做 WebSocket）；macOS 最低 14.0 用 `CKSyncEngine`，放弃 `objc2-cloud-kit` 与 CloudKit Web。
3. 后端顺序：自建先行，CloudKit 并行验证；iOS 正式版只走 iCloud，自建限调试版/TestFlight。
4. 星标改节点字段 `star`，`saved_searches` 走 `Prefs`；教程不设确定性 ID，iOS 不插教程。
5. 时钟按进程分 actor；引擎无 IO、无统一 `Remote` trait。
6. 线上协议 JSON + `extra` + `min_writer_version` + 十六进制 HLC + 字符串枚举 + E2EE 预留。
7. 浏览器共用 SQLite（sqlite-wasm + OPFS），不另做 IndexedDB；文件夹后端留作 P5。

## 9. 与 iOS / 跨平台的对齐

| 设想 | 对同步的要求 | 落点 |
|---|---|---|
| iOS 原生只做投影 | 合并、树推导、提交全在 Rust | `flowie-ffi` 暴露 `Outline` / `Outcome` / `NativeSync` |
| App Intent 速记 | 不读整棵树即可追加今日日记 | `flowie-core::journal` 确定性 ID + `nodes(parent)` 索引 + ASCII rank |
| 分享扩展（iOS 1.1） | 避免多进程写 SQLite | 写 inbox 文件，主 App 导入 |
| 进程随时被挂起/杀掉 | 同步随时可中断恢复 | 纯状态机引擎 + `CKSyncEngine` + 退后台 `end_edit`/`flush` |
| 过审滞后版本混用 | 旧端不抹掉新字段 | `nodes.extra` + `min_writer_version` 只读降级 |
| 输入法组字与光标 | 远端改动不打断组字 | `flowie-doc` `begin_edit`/`end_edit` + UTF-16 边界 |
| 跨端按节点刷新 | 远端与本地同一种变更描述 | `ChangeSet` == `Outcome` + 按字段补丁 |
| 路径宿主注入 | 支持 iOS App Group 容器 | `Workspace::open(db, images_dir, actor_role)` |
