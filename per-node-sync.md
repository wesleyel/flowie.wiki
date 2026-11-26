# 按节点同步：分层设计与实施计划

状态：已定稿（2026-11-26，§8 的问题已决定，P0 已拆成 commit，见 §7.1）。目标：同一份大纲在多台设备间按节点（bullet）增量同步，后端可以换成 CloudKit 或自部署服务，引擎只写一份。

## 0. 结论先行

- **状态同步，不同步操作日志**：每个节点就是一条记录，节点里每个字段是一个带时钟的 LWW 寄存器。CloudKit 的模型本来就是「一条记录 + 冲突时拿到服务器版本」，用状态同步正好对上；自部署服务也照这个语义来做。
- **服务器只负责存储，合并全部在客户端做**：CloudKit 上没法跑我们的逻辑，所以合并规则只能放在客户端。自部署服务也保持只存储、不合并，这样两个后端走同一套引擎，以后做端到端加密也不用改协议。
- **一共五层**：模型 → 同步元数据与持久化 → 同步引擎（纯逻辑）→ `Remote` 抽象 → 后端适配器（CloudKit 原生 / CloudKit Web / 自部署 HTTP / 内存）。
- **先做自部署和内存后端，再做 CloudKit**：前两者能在 CI 里完整测通，CloudKit 只需要实现一个适配器。

## 1. 现状与必须先处理的问题

现有结构很适合按节点同步：`nodes` 表是扁平行，`parent` + `rank` 决定位置（`crates/flowie-core/src/store/mod.rs`）；ID 是全局 UUIDv4（`tree/id.rs`）；图片按 sha256 内容寻址（`images.rs`）；写入都经过一个后台 writer，每约 200 ms 一个事务（`store/writer.rs`）；`package/merge.rs` 里已经有一套基于内容哈希的三方合并。

下面这些地方在单机上没问题，多设备时会出错，要先改（迭代期间直接改格式，不写迁移）：

| # | 问题 | 位置 | 多设备下的后果 | 处理 |
|---|---|---|---|---|
| 1 | `rank: f64` 精度耗尽时调用 `renumber` 重排整组兄弟节点 | `tree/mod.rs` `rank_at_excluding` / `renumber` | 一次插入改写 N 个节点，同步风暴；两端同时重排会互相覆盖 | 改成字符串分数索引（base62，末尾加随机后缀），永远不重排 |
| 2 | 删除是硬删除，副本存进本地 `trash` 表 | `store/trash.rs` | 远端拿不到「删除」这个事实，删掉的节点会被另一台设备再同步回来 | 删除改成字段 `deleted_at`（软删除，也是 LWW 寄存器）。回收站改成查询「被删除的子树根」，于是回收站和恢复操作自然也能同步。超过保留期再真正清除（tombstone GC） |
| 3 | `Journal` 根节点和每天的日记页用随机 ID | `outline/journal.rs` `journal_root` / `ensure_day` | 两台设备离线时各自建了「2026-11-25」，同步后出现两页 | 用确定性 ID：`uuid_v5(FLOWIE_NS, "journal")`、`uuid_v5(FLOWIE_NS, "journal/2026-11-25")` |
| 4 | 教程节点用随机 ID | `app/tutorial.rs` `insert_tutorial` | 每台新装的设备都会多一份教程 | **不用确定性 ID**：教程正文随语言和平台快捷键变化（`render` 里替换快捷键，iOS 版的课程是手势），同一个 ID 在两台设备上内容不同，LWW 会混成一份。改成本机 meta 记下教程根 ID；首次同步时，如果本机只有这份教程、而且内容和重新生成的教程一致（用 `package::content_hash` 比较），就丢掉本机这份，直接全量下载（§6） |
| 5 | `break_cycles` 把节点挂到 ROOT 并标记 dirty | `tree/mod.rs` `break_cycles` | 并发移动成环后，各端各写一份修复结果，结果不确定，还会在设备间来回改 | 改成**只在视图层确定性地解环，不写回**（见 §3.4） |
| 6 | 撤销把整个 `before` 节点写回去 | `history.rs` / `Change{before, after}` | 撤销会把期间远端改过的其他字段一并覆盖 | 撤销按字段应用；字段当前值已不等于 `after`（被远端改过）时跳过这个字段 |
| 7 | `meta` 里混着 scroll、window 这类本机状态 | `store/mod.rs` | 不该同步 | 明确区分本机 meta 和同步 meta；`collapsed` 是否同步做成设置项（默认同步） |
| 8 | `starred`、`saved_searches` 整份 JSON 存在 meta 里 | `set_meta("starred")` 等 | 星标是用户内容；整份作为一个寄存器时，两端同时加星会丢一个 | 星标改成节点字段 `star: String`（分数索引，空 = 未加星），逐节点 LWW，顺序也能同步。`saved_searches` 放进一条「同步偏好」记录，整份 LWW。`hide_completed`、`zoom`、`scroll`、`window` 留在本机 |
| 9 | 日记按文本找：`find_journal` 找文本为 "Journal" 的节点，`find_day` 用 `text.starts_with(date)`，日记根 ID 还另存在 meta `journal` | `outline/journal.rs` | 和确定性 ID 并存时会找错或重复 | 换成确定性 ID 后全部按 ID 查，删掉 meta `journal` |
| 10 | `ensure_day(with_blank)` 给新日记页加一条随机 ID 的空行 | `outline/journal.rs` | 两台设备各打开一次「今天」，同步后多出一条空行 | 空行也用确定性 ID：`uuid_v5(FLOWIE_NS, "journal/2026-11-25/0")` |

## 2. 分层

```
┌──────────────────────────────────────────────────────────────┐
│ L5  App 集成  (flowie-app)                                    │
│     设置页 · 状态指示 · 冲突/恢复列表 · 首次同步向导            │
├──────────────────────────────────────────────────────────────┤
│ L4  SyncService  (flowie-sync, 线程/actor)                    │
│     调度 push/pull · 退避重试 · 订阅通知 · 把远端变更投递到 UI   │
├──────────────────────────────────────────────────────────────┤
│ L3  Engine  (flowie-sync, 纯逻辑, 无 IO)                       │
│     outbox→记录 · 记录⊕本地 合并 · 解环/孤儿 · 图片依赖排序      │
├──────────────────────────────────────────────────────────────┤
│ L2  trait Remote  (flowie-sync)                               │
│     modify(saves, deletes) · changes(since) · blob put/get/has │
│     · subscribe                                                │
├────────────┬───────────────┬───────────────┬─────────────────┤
│ L1a        │ L1b           │ L1c           │ L1d             │
│ CloudKit   │ CloudKit Web  │ 自部署 HTTP    │ Memory/Loopback │
│ 原生(macOS)│ Services(全平台)│ (flowie-server)│ (测试)          │
├────────────┴───────────────┴───────────────┴─────────────────┤
│ L0  模型与持久化  (flowie-core)                                │
│     Node + 字段时钟 · outbox 表 · sync_state 表 · HLC · 设备 ID  │
└──────────────────────────────────────────────────────────────┘
```

依赖方向：`flowie-app → flowie-sync → flowie-core`；适配器放在 `flowie-sync` 里，用 cargo feature 开关（`cloudkit-native`、`cloudkit-web`、`http`），每个后端的依赖只在打开对应 feature 时编译进来。服务端单独一个 crate `flowie-server`，只依赖 `flowie-sync` 里的协议类型（`flowie-sync::wire`）。

## 3. L0 / L3：数据模型与合并规则

### 3.1 时钟

- 时钟里的写入者不是「设备」，而是 **actor**：每个会写库的进程各一个 `actor_id`（随机 u64，存进本机 meta 的 `actor.<role>`，role = app / share / intents / widget）。iOS 上主 App 和分享扩展、App Intents 会同时写同一个 App Group 里的库，如果共用一个 ID，两个进程可能生成完全相同的 HLC，比较结果就不确定了。meta 里已有的 `device`（设置 → 关于 显示的设备 ID）继续用来显示和标识设备。
- 每个进程启动时用库里最大的时钟初始化自己的 HLC，所以别的进程写过的记录也算在因果顺序里。
- 用 HLC（混合逻辑时钟）：`(wall_ms: u48, counter: u16, actor: u64)`，可以全序比较。每次本地修改先 tick，收到远端记录时用记录里的最大时钟做 merge。用 HLC 而不是纯物理时间，是为了某台设备时钟不准时，因果顺序也不会乱。

### 3.2 节点记录

每个节点一条记录，逐字段带时钟：

```rust
struct NodeRecord {
    id: NodeId,
    created: i64,                       // 只写一次，不参与 LWW
    fields: Fields<Reg<..>>,            // 每个字段 (value, hlc)
}
// 寄存器字段：
//   position = (parent, rank)   —— 作为一个寄存器，保证移动是原子的
//   text, note, kind, completed, collapsed, mirror, image, deleted_at
```

- `modified` 由各字段的最大 HLC 推出来，不单独存。
- 本地存储：`nodes` 表加一列 `clocks BLOB`（每个字段的 HLC，紧凑编码），再加一个 `sync_base BLOB`（最近一次已知的服务器版本，或者它的哈希，给三方合并用）。
- `outbox(id PRIMARY KEY, dirty_mask INTEGER)`：writer 写 `nodes` 的**同一个事务**里同时写 outbox。这样崩溃也不会丢掉待上传的变更。
- `nodes` 再加 `local_seq INTEGER`：本库内单调递增（取 `meta.local_seq` + 1，在写事务里更新）。别的进程（iOS 扩展）写进来的行，主 App 用 `WHERE local_seq > 上次看到的值` 读出来，走和远端记录相同的合并路径（§6）。
- 索引：`nodes(parent)`、`nodes(local_seq)`。扩展往今天的日记里追加内容时，不用把整棵树读进内存（分享扩展的内存上限大约 120 MB），用 SQL 查兄弟节点的最大 rank 就够了。
- 线上的记录分**类型**：`Node`、`Prefs`（同步偏好，现在只放 `saved_searches`）、`Blob`（图片元数据），以后再加 `Import`。`Envelope` 里带 `kind`，以后加类型不用改协议。
- `sync_state(remote TEXT PRIMARY KEY, cursor BLOB, account TEXT, ...)`：每个后端的拉取游标和账号。

### 3.3 合并

`merge(local, remote) -> merged`：逐字段取 HLC 较大的一方。这个操作满足交换律、结合律和幂等性，所以消息按什么顺序到达、重复几次，最后都会收敛。

文本字段（`text`、`note`）的并发编辑：
- **v1**：LWW。双方都改过（两边的 HLC 都比 `sync_base` 新）时，输掉的那个版本不丢，存进本机的「冲突副本」列表，用户可以在 UI 里找回（也可以选择作为兄弟节点插回去）。
- **v2（可选）**：拿 `sync_base` 当共同祖先做三方文本合并（diff3，按字符或词）。合并干净就用合并结果，不干净再退回 v1。个人大纲很少会在两台设备上同时改同一条 bullet，所以 v1 足够上线。

### 3.4 树结构的一致性（各端算出同一个结果，不写回）

存储层只保存各个寄存器收敛后的值；「实际显示成什么树」由这些值确定性地算出来：

- **环**：并发移动可能导致 A 在 B 下面、B 又在 A 下面。按环里各节点 `position` 的 HLC，**最新那次移动作废**，这个节点在视图里挂回它的上一个已知父节点，找不到就挂到 ROOT。所有设备算出来都一样，所以不需要写回。
- **孤儿**：父节点已经被软删除，但有设备往它下面新加了子节点。选择「新增优先」：子树根的 `deleted_at` 在视图里视为被这个新子节点抵消，祖先链自动恢复显示，同时在 UI 里提示「某页因为另一台设备的新内容被恢复」。宁可多恢复，也不丢用户刚写的内容。
- **父节点不存在**（还没拉到）：先挂到一个虚拟的「同步中」容器下，父节点到了再归位。已有的 `from_nodes` 会把孤儿挂到 ROOT，这一步要改。
- **同位置的 rank 相同**：已经用 `then(a.cmp(b))` 按 ID 排序，是确定的。

### 3.5 图片

图片按 sha256 命名，天然幂等。上传顺序保证 **blob 先于引用它的节点记录**（跟本地写入的顺序一样）。下载时，收到 `image` 字段先建行，显示占位图，后台再拉文件（`blobs` 表的宽高跟着节点元数据一起同步，这样行高不会跳）。服务端 blob 的 GC 放到后面，由客户端发起（列出仍被引用的 blob）。

### 3.6 同步范围

- 同步：`nodes`（含软删除）、`blobs` 元数据、图片文件。
- 同步：星标（节点字段 `star`）、`saved_searches`（同步偏好记录，整份 LWW）。
- 不同步：scroll、window、zoom、hide_completed、unread/seen（可选）、写入错误状态。
- `imports` / `import_bases`（分享包的导入状态）：v1 不同步，v2 再作为普通记录类型加进来。

## 4. L3 / L2：引擎接口与 `Remote` 抽象

**引擎不做 IO，也不起线程**，只是一个被外部驱动的状态机：

```rust
impl Engine {
    fn next_saves(&mut self, limit: usize) -> Vec<Envelope>;   // 从 outbox 取下一批
    fn on_saved(&mut self, results: Vec<SaveResult>);          // 成功：清 outbox、更新 etag；冲突：合并后重新入队
    fn on_fetched(&mut self, batch: ChangeBatch) -> ChangeSet; // 合并进本地，返回受影响的节点
}
```

后端有两种驱动方式，共用这一个引擎：
- **拉取式**（自部署 HTTP、Memory，以后的浏览器版）：实现下面的 `Remote` trait，由通用的 `drive(engine, remote)` 循环调度。
- **回调式**（CloudKit 的 CKSyncEngine，macOS 和 iOS 都是）：调度由系统负责，委托回调里直接调用 `next_saves` / `on_saved` / `on_fetched`。iOS 上的后台时机（静默推送、`BGAppRefreshTask`）也都由它管，我们不写定时器。

这样 L3 可以编译到 `wasm32-unknown-unknown`，给以后的浏览器版用。P1 起 CI 加一条 `cargo check -p flowie-sync --target wasm32-unknown-unknown --no-default-features`。

```rust
pub trait Remote: Send {
    /// 条件写：每条 save 带上它的 base etag（None = 新建）。
    /// 返回逐条结果：Ok(new_etag) | Conflict(server_record) | Err。
    fn modify(&mut self, saves: Vec<Save>, deletes: Vec<Delete>) -> Result<Vec<SaveResult>>;
    /// 增量拉取。cursor = None 表示全量。
    fn changes(&mut self, since: Option<Cursor>, limit: usize) -> Result<ChangeBatch>; // records, deleted_ids, cursor, more
    fn blob_has(&mut self, names: &[String]) -> Result<Vec<bool>>;
    fn blob_put(&mut self, name: &str, bytes: &[u8]) -> Result<()>;
    fn blob_get(&mut self, name: &str) -> Result<Vec<u8>>;
    /// 有新变更时回调（APNs / WebSocket / 轮询兜底）。
    fn subscribe(&mut self, wake: Box<dyn Fn() + Send>) -> Result<()>;
    fn capabilities(&self) -> Caps; // 最大批量、最大记录体积、是否支持推送
}
```

- 记录在线上是 `Envelope { id, etag, payload: bytes }`。payload 是序列化后的 `NodeRecord`（JSON 或 postcard，格式带版本号）。适配器只搬运 payload，不解析内容，所以 E2EE 只需要在引擎里加一层 `seal/open`。
- 「条件写 + 冲突时返回服务器记录」正是 CloudKit `serverRecordChanged` 的语义，自部署服务照着实现就行。
- 引擎的推送循环：从 outbox 取一批 → `modify` → 冲突的记录与服务器版本合并后重新入队 → 成功的从 outbox 删掉，并更新 `sync_base`/etag。

## 5. L1：后端适配器

### 5.1 自部署（先做）

`crates/flowie-server`：axum + SQLite（以后可以选 Postgres），单个二进制，另外提供 Docker 镜像。

- 表：`records(zone, id, etag, seq, payload, deleted)`，`seq` 全局自增，用作游标；`blobs(name, size)` 存到磁盘或 S3。
- API：
  - `POST /v1/zones/{zone}/modify`：条件写，etag 不匹配时返回当前记录
  - `GET  /v1/zones/{zone}/changes?since={seq}&limit=`
  - `HEAD|PUT|GET /v1/blobs/{sha256.ext}`（PUT 时服务端校验哈希）
  - `GET  /v1/zones/{zone}/events`：WebSocket，有新 seq 时推送
- 认证：v1 用管理员 CLI 签发的设备 token（Bearer），不做用户体系。一个 zone 对应一个大纲，以后要做共享子树时，也可以给一个共享子树开一个 zone。
- 客户端：`flowie-sync` 里的 `http` 适配器（建议 `ureq` + `tungstenite`，同步 IO，跟现在 writer 线程的模型一致，不用引入 tokio）。浏览器版以后另写一个 `http-web` 适配器（fetch + WebSocket），引擎和协议不变。

### 5.2 CloudKit 原生（macOS 14+ / iOS 17+，App Store / Developer ID 签名版本）

macOS 和 iOS 用同一份适配器代码。最低系统版本 macOS 14、iOS 17，两边都有 CKSyncEngine。

- 私有数据库，自定义 zone `Outline`，记录类型 `Node`，每个节点一个 CKRecord（record name = 节点 ID 的 hex）。payload 存进一个 `encryptedValues` 字段（CloudKit 加密字段），图片用 `CKAsset`，或者单独建一个 `Blob` 记录类型。
- 用 **CKSyncEngine**（macOS 14+，最低系统版本相应从 13.0 升到 14.0，见 §8）：change token、批量、重试、推送订阅、账号切换都由它处理，我们只实现「给我下一批要发的记录」和「处理拉到的记录、处理冲突」两个回调，正好映射到引擎。
- Rust 接入有两条路，**先做技术验证**：
  1. `objc2-cloud-kit` 直接调用。先确认 CKSyncEngine 在 ObjC 头文件里暴露的完整度。
  2. 写一个很薄的 Swift 静态库，通过 C ABI 暴露 5～6 个函数（start、enqueue、callback 注册）。
  建议先花半天验证 1，委托/回调太难用就换 2。iOS 版本来就要 Swift 和 Xcode 工程（分享扩展、小组件、App Intents），所以 2 的额外成本主要落在 macOS 的打包上；验证时只要 1 有一点别扭就选 2，Swift 薄库由 macOS 和 iOS 共用。
- 签名与 entitlements：`com.apple.developer.icloud-container-identifiers`、`com.apple.developer.icloud-services = CloudKit`、`com.apple.developer.aps-environment`，同时需要 provisioning profile。改动点在 `appstore/macos/Flowie.entitlements` 和 `scripts/package-appstore.sh`。Homebrew cask 那个版本如果没有 profile，就用不了原生 CloudKit，只能走 5.3 或者自部署。
- 上线前要在 CloudKit Dashboard 把 schema 部署到 Production，之后字段只能加、不能删，所以 payload 打包成一个字段是对的：以后 schema 怎么变都不碰 CloudKit 的 schema。

### 5.3 CloudKit Web Services（可选，Windows/Linux/无 profile 的构建）

和原生版用同一个容器、zone 和记录，通过 REST（`records/modify`、`changes/zone`）访问，用户在浏览器里登录 Apple ID，拿到 `ckWebAuthToken`。这样 Windows 版也能和 Mac 共用 iCloud 数据。它是原生适配器的补充，放在最后做，做不做看需求。

### 5.4 Memory / Loopback

`MemoryRemote`：进程内的 `HashMap` + seq，可以注入延迟、乱序、重复投递、条件写失败。所有收敛测试都基于它。

## 6. L4 / L5：服务与 App 集成

- `SyncService` 负责驱动引擎（§4）：拉取式后端时，它是一个独立线程（和 `flowie-store` 线程平级），自己调度推送和拉取；CloudKit 时，它只负责把 CKSyncEngine 的回调转给引擎。拉取结果交给 UI 线程。
- **远端变更怎么进 UI**：在 `Tree` 上加 `apply_remote(records) -> ChangeSet`。它会更新索引和 revision，但**不进 journal，也不进 undo**，只标记 dirty 落盘，且不写 outbox。`ChangeSet` 列出受影响的节点（以及结构有没有变），和本地命令的 `Outcome` 用同一个类型（见 [iOS 版与跨平台](ios-cross-platform.md) 的 `flowie-session`），界面只有一条按节点刷新的路径。一批记录先全部写进记录层，最后只重新推导一次视图（首次同步时会连续来很多批）。
- **正在编辑的那一行被远端改了**：编辑器里的缓冲以本地为准，失焦时再按字段合并（复用 `7091bf6` 里保留待提交编辑的逻辑）。输入法组字期间（marked text）绝不改动焦点行。这条规则写在 `flowie-session` 里，不写在 GPUI 里。
- **其他进程写进来的变更**（iOS 扩展）：主 App 回到前台或收到 Darwin 通知时，按 `local_seq` 读出新行，走 `apply_remote` 的同一条路径。
- **iOS 生命周期**：进入后台前 flush writer（outbox 也一起落盘），然后结束写事务、释放 App Group 里数据库的锁，否则系统会以 `0xdead10cc` 杀掉进程；推送和拉取只在主 App 里做，扩展只写 `nodes` 和 `outbox`。
- **首次同步**：
  - 云端为空：全量上传。
  - 本地为空，或者只有一份没改过的教程（§1 #4）：丢掉本地，全量下载。
  - 两边都有数据：给出选项「合并（默认，ID 全局唯一，结果就是并集）/ 用云端替换本机（本机先导出 `.flowie` 备份）」。
- **设置页**（`settings/` 新增 Sync）：后端选择（iCloud / 自部署 URL + token / 关闭）、立即同步、上次同步时间、错误信息、冲突副本列表。
- **状态**：标题栏或底部一个小图标，显示「已同步 / 同步中 / 离线 / 出错」。跟现在 `Writer::last_error` 的提示整合在一起。
- **MCP**：agent 写入的内容自然会进入同步，不用特殊处理。

## 7. 实施阶段

| 阶段 | 内容 | 产出 / 验收 |
|---|---|---|
| **P0 格式准备** | §1 的 1–10，拆成 7 个 commit，见 §7.1 | 不联网也能上线；现有测试全部通过；对用户只升级一次 FORMAT |
| **P1 引擎** | `flowie-sync` crate：`NodeRecord`、合并、推送/拉取循环、`Remote` trait、`MemoryRemote` | **收敛性质测试**：N 个副本随机做编辑、移动、删除、恢复，随机顺序、随机重复交换，断言最终状态相同、树无环、没有丢失任何未删除内容 |
| **P2 自部署（最小版）** | `flowie-server` + `http` 适配器 + WebSocket 通知。先只做到能跑 CI 集成测试，Docker 和对外发布放到 P5 | 两个 Flowie 实例连同一台服务器，端到端同步；CI 里起服务器跑集成测试 |
| **P3 App 集成** | SyncService 线程、`apply_remote`、设置页、状态、首次同步向导、冲突副本 UI、i18n | 手工测试矩阵：离线编辑 → 上线；同一行并发编辑；删除和新增子节点并发；大图片 |
| **P4 CloudKit 原生**（第一个给用户用的后端） | 技术验证（objc2 还是 Swift shim）→ 适配器 → entitlements 和打包 → Dashboard 部署 schema | App Store 构建里两台 Mac 通过 iCloud 同步 |
| **P5 增强（可选）** | 三方文本合并、E2EE（自部署）、自部署的 Docker 与对外发布、CloudKit Web、服务端 blob GC、分享包状态同步、共享子树（zone） | 按需 |

P0 本身也有价值（软删除和确定性 ID 让回收站和导入更稳）。它会改数据库格式，适合在 1.0.0 定版前、还是 rc 阶段时做（1.0.0 还在 rc 阶段，格式未冻结）。

### 7.1 P0 的 commit 拆分

| # | 内容 | 规模 | 改格式 | 依赖 |
|---|---|---|---|---|
| P0.1 | 确定性 ID：日记根、日记页、日记页空行；日记全部按 ID 查找，删掉 meta `journal`；`journal_root` / `ensure_day` / `day_id(date)` 从 `outline/journal.rs` 搬进 `flowie-core`，不依赖 GPUI（iOS 分享扩展要用，也就是 iOS 计划阶段 A.1 的「日记抽出」）。教程改成本机 meta 记根 ID（§1 #3 #4 #9 #10） | 小 | 否 | — |
| P0.2 | meta 拆成本机 / 同步两类；星标改成节点字段 `star`（§1 #7 #8） | 小到中 | 是 | — |
| P0.3 | rank 改成字符串分数索引，删掉 `renumber`；改 `tree/`、`structure.rs`、`package/import`/`merge`（分享包导入时 rank 是重新算的，包格式不受影响）。字母表按 ASCII 顺序（`0-9A-Za-z`），保证 SQLite 默认的 BINARY 排序和 Rust 的字节序一致，扩展可以直接用 SQL 取 `MAX(rank)`（§1 #1） | 中 | 是 | — |
| P0.4 | 视图层：`Tree` 分成「记录」和「推导出的索引」两层。推导层确定性地解环、处理孤儿、把缺父节点的放进「同步中」容器，都不写回；`break_cycles` 不再写 dirty（§1 #5，§3.4） | 中到大 | 否 | — |
| P0.5 | 软删除：`deleted_at`，去掉 `trash` 表和 `Writer::trash/untrash`；回收站改成查询被删除的子树根；搜索、链接、MCP 跳过不可达节点（§1 #2） | 大 | 是 | P0.4 |
| P0.6 | `Change { id, before: Option<Node>, after: Option<Node> }` 改成按字段的补丁（`{ id, field, before, after }`，建行和删行单独表示）。撤销按字段应用，字段已被远端改过就跳过。同一份补丁也给 outbox 的 `dirty_mask` 和按节点刷新界面用，后面 `flowie-session` 的撤销分组直接拿来用（§1 #6） | 中 | 否 | — |
| P0.7 | HLC（按进程分 actor）、`clocks` / `sync_base` / `local_seq` 列、`nodes(parent)` 和 `nodes(local_seq)` 索引、`outbox` / `sync_state` 表；writer 在同一事务里写 outbox（§3.1 §3.2） | 中 | 是 | — |

P0.4 放在软删除前面，是因为软删除只给子树根打标记，子节点不动，「节点能否显示」本来就要由视图层推导，和解环是同一套机制。

**格式升级与 rc 用户**：开发时每个 commit 都可以改 FORMAT；但 P0 全部完成前不发新的 rc，让用户只升级一次。旧库会被改名成 `.old-<毫秒>` 放到一边，App 里没有提示。所以发 P0 那一版时，release notes 和 TestFlight 说明要写明「升级前先导出 `.flowie`」，不写迁移代码。

## 8. 已决定（2026-11-26）

1. `collapsed` 默认同步，可以在设置里关掉。
2. 软删除的保留期沿用现在回收站的保留期；跨设备时以服务器时间为准。
3. 自部署认证 v1 只用管理员签发的设备 token，不做多用户。
4. 最低系统版本从 macOS 13.0 升到 14.0，原生 CloudKit 直接用 CKSyncEngine，不自己维护 change token。
5. CloudKit Web（Windows/Linux 用 iCloud）先不做，留在 P5 视需求再定。
6. 后端顺序：P2 自部署只做最小版，主要用来跑 CI 集成测试；第一个给用户用的后端是 P4 CloudKit。
7. 星标改成节点字段 `star`；`saved_searches` 作为同步偏好记录整份 LWW（§1 #8）。

8. 教程不用确定性 ID，首次同步时丢掉本机未改动的教程（§1 #4）。
9. 时钟按进程分 actor，不按设备（§3.1）；引擎不做 IO，CloudKit 由 CKSyncEngine 回调驱动（§4）。

## 9. 与 iOS / 跨平台规划的对齐（2026-11-26）

对照[iOS 版与跨平台](ios-cross-platform.md)（GPUI 一套界面 + 不依赖 GPUI 的 `flowie-session` + `flowie-ffi` 给 Swift 扩展用 + 以后的浏览器版），把会影响存储格式和接口的地方提前定下来。1.0.0 定版后格式冻结，这些都要在 P0 / P1 里一次做对。

| iOS / 跨平台的设想 | 对同步的要求 | 落到哪里 |
|---|---|---|
| 分享扩展、App Intents 往「今天的日记」里写，和主 App 共用 App Group 里的同一个库 | 扩展不依赖 GPUI、不读整棵树就能找到今天的日记页并追加内容 | 日记逻辑搬进 `flowie-core`（P0.1）；确定性 ID；`nodes(parent)` 索引；rank 字母表能直接用 SQL 比较（P0.3） |
| 同上：多个进程同时写一个库 | HLC 不能撞；主 App 要能发现别的进程写的变更；崩溃不丢上传 | actor 按进程分（§3.1）；`local_seq` 列（§3.2）；外部变更走 `apply_remote`（§6）；outbox 与数据同一事务 |
| iOS 进程随时被挂起或杀掉 | 推送、拉取能随时中断、随时恢复；不自己写定时器 | 引擎不做 IO（§4）；CKSyncEngine 负责后台时机；进后台前 flush 并释放锁（§6） |
| `flowie-session`：`Command → Outcome`、按节点刷新界面、撤销分组从 `Outcome` 来 | 远端变更和本地命令用同一种变更描述 | `Change` 改成按字段补丁（P0.6）；`apply_remote` 返回和 `Outcome` 同类型的 `ChangeSet`（§6） |
| 光标用「节点 ID + UTF-8 偏移」；iOS 输入法组字 | 远端改动不能打断组字，也不能把光标弄乱 | 焦点行在组字期间不接受远端文本；规则放在 `flowie-session`（§6） |
| macOS 和 iOS 都用 CloudKit；iOS 本来就有 Swift 代码 | 一份适配器两端共用 | §5.2：最低 macOS 14 / iOS 17；技术验证倾向 Swift 薄库 |
| 数据目录由宿主传入（iOS 沙盒 / App Group） | 引擎和图片下载不自己计算路径 | `flowie-sync` 的数据库路径和图片目录都由调用方传入 |
| 教程按平台不同（快捷键 vs 手势） | 新设备加入同步时不产生第二份或混在一起的教程 | §1 #4、§6 首次同步 |
| 以后的浏览器版（`gpui-pre-web` + 自部署后端） | 引擎和协议能编译成 WASM；HTTP 适配器可替换 | §4 的 wasm32 检查；§5.1 的 `http-web` 适配器 |
| 以后要加的同步内容（偏好、分享包导入状态） | 加类型不改协议、不动 CloudKit schema | `Envelope` 带 `kind`（§3.2） |

**两份计划的先后**：P0.1 同时完成 iOS 阶段 A.1 里的「日记抽出」；P0.6 的按字段补丁是 iOS 阶段 A.2 / A.3（`Command` / `Outcome`、撤销分组）的基础，所以 P0.6 要先于阶段 A.2 做。iOS 阶段 D.1（接入同步）依赖本条目的 P0–P4。
