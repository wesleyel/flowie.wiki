# 按节点同步：分层设计与实施计划

状态：已定稿。2026-11-26 初稿；同日按[下一阶段排期](Release-Plan)二次修订。二次修订改了这几处：

- iOS 改成原生界面。
- 删掉统一的 `Remote` trait，改成每个平台一个 driver。
- CloudKit 改走 Swift 包。
- P0 拆成 1.0 前、1.0 后两部分。
- `collapsed` 不再同步。
- 线上协议定死。

目标：同一份大纲在多台设备间按节点（bullet）增量同步。后端可以是 CloudKit，也可以是自建服务，引擎只写一份。

## 0. 结论先行

- **同步状态，不同步操作日志**：每个节点是一条记录，节点的每个字段是一个带时钟的 LWW 寄存器。CloudKit 的模型本来就是「一条记录，冲突时拿到服务器版本」，同步状态正好对得上。自建服务也照这个语义实现。
- **服务器只负责存储，合并全部在客户端做**：CloudKit 上跑不了我们的逻辑，合并规则只能放在客户端。自建服务也只存储、不合并，这样两个后端走同一套引擎，以后做端到端加密也不用改协议。
- **合并逻辑全平台只有一份，用 Rust 写**：GPUI 桌面、Swift 写的 iOS（经 UniFFI）、wasm 浏览器都调同一个引擎。以下做法都排除：在 Swift 里重写、用 NSPersistentCloudKitContainer、让 Swift 直接写 SQLite。HLC 比较、分数索引、解环、「新增优先」这些规则，任何一端差一位就不收敛，数据会在设备之间来回翻。
- **分层**：
  1. 模型与持久化
  2. Workspace（打开、提交、应用远端变更）
  3. 引擎（纯状态机，不做 IO）
  4. 每个平台一个 driver：桌面 HTTP、Apple CKSyncEngine、浏览器 fetch、测试用的内存实现

  不再有统一的阻塞式 `Remote` trait：浏览器的 fetch 是异步的，CKSyncEngine 是回调式的，两者都套不进同一个签名。
- **自建先开发，CloudKit 技术验证并行**：自建能在 CI 里完整测通，也是 Linux、Windows、浏览器唯一能用的后端。CloudKit 技术验证从 1.0 开发期就开始，顺利的话两个后端同一版发布（§7、§8）。

## 1. 现状与必须先处理的问题

现有结构很适合按节点同步：

- `nodes` 表是扁平行，`parent` + `rank` 决定位置（`crates/flowie-core/src/store/mod.rs`）。
- ID 是全局 UUIDv4（`tree/id.rs`）。
- 图片按 sha256 内容寻址（`images.rs`）。
- 写入都经过一个后台 writer，大约每 200 ms 一个事务（`store/writer.rs`）。
- `package/merge.rs` 里已经有一套基于内容哈希的三方合并。

下面这些地方单机没问题，多设备时会出错，要先改。1.0 之前做的直接改格式、不写迁移；1.0 之后做的走迁移框架（§7）：

| # | 问题 | 位置 | 多设备下的后果 | 处理 |
|---|---|---|---|---|
| 1 | `rank: f64` 精度耗尽时调用 `renumber` 重排整组兄弟节点 | `tree/mod.rs` `rank_at_excluding` / `renumber` | 一次插入改写 N 个节点，引发同步风暴；两端同时重排会互相覆盖 | 改成字符串分数索引（base62，末尾加随机后缀），永不重排 |
| 2 | 删除是硬删除，副本存进本地 `trash` 表 | `store/trash.rs` | 远端拿不到「删除」这个事实，删掉的节点会被另一台设备同步回来 | 删除改成字段 `deleted_at`（软删除，也是 LWW 寄存器）。回收站改成查询「被删除的子树根」，回收站和恢复操作因此也能同步。超过保留期再真正清除（tombstone GC） |
| 3 | `Journal` 根节点和每天的日记页用随机 ID | `outline/journal.rs` `journal_root` / `ensure_day` | 两台设备离线时各自建了「2026-11-25」，同步后出现两页 | 用确定性 ID：`uuid_v5(FLOWIE_NS, "journal")`、`uuid_v5(FLOWIE_NS, "journal/2026-11-25")` |
| 4 | 教程节点用随机 ID | `app/tutorial.rs` `insert_tutorial` | 每台新装的设备都会多一份教程 | **不用确定性 ID**：教程正文随语言和平台快捷键变化，同一个 ID 在两台设备上内容不同，LWW 会混成一份。改成本机 meta 记下教程根 ID。首次同步时，如果本机只有这份教程，而且内容和重新生成的一致（用 `package::content_hash` 比较），就丢掉本机这份，直接全量下载（§6）。iOS 首次启动不插入教程 |
| 5 | `break_cycles` 把节点挂到 ROOT 并标记 dirty | `tree/mod.rs` `break_cycles` | 并发移动成环后，各端各写一份修复结果，结果不确定，还会在设备间来回改 | 改成**只在视图层确定性地解环，不写回**（§3.4） |
| 6 | 撤销把整个 `before` 节点写回去 | `history.rs` / `Change{before, after}` | 撤销会把这期间远端改过的其他字段一起覆盖 | 撤销按字段应用；字段当前值已经不等于 `after`（被远端改过）时，跳过这个字段 |
| 7 | `meta` 里混着 scroll、window 这类本机状态 | `store/mod.rs` | 这些不该同步 | 明确区分本机 meta 和同步 meta。`collapsed` 仍是 `nodes` 的列，但不进同步记录、不写 outbox，每台设备各自记录（§8） |
| 8 | `starred`、`saved_searches` 整份 JSON 存在 meta 里 | `set_meta("starred")` 等 | 星标是用户内容；整份作为一个寄存器时，两端同时加星会丢掉一个 | 星标改成节点字段 `star: String`（分数索引，空表示未加星），逐节点 LWW，顺序也能同步。`saved_searches` 放进一条「同步偏好」记录，整份 LWW。`hide_completed`、`zoom`、`scroll`、`window` 留在本机 |
| 9 | 日记按文本查找：`find_journal` 找文本为 "Journal" 的节点，`find_day` 用 `text.starts_with(date)`，日记根 ID 还另存在 meta `journal` | `outline/journal.rs` | 和确定性 ID 并存时会找错或重复 | 换成确定性 ID 后全部按 ID 查，删掉 meta `journal` |
| 10 | `ensure_day(with_blank)` 给新日记页加一条随机 ID 的空行 | `outline/journal.rs` | 两台设备各打开一次「今天」，同步后多出一条空行 | 空行也用确定性 ID：`uuid_v5(FLOWIE_NS, "journal/2026-11-25/0")` |

## 2. 分层

```
┌──────────────────────────────────────────────────────────────┐
│ L4  App 集成  flowie-app（GPUI）/ iOS App（Swift）/ 浏览器（TS） │
│     设置页 · 状态指示 · 首次同步向导 · 冲突副本                    │
├──────────────────────────────────────────────────────────────┤
│ L3  Driver（每个平台一个，负责 IO 和调度，约 150 行）             │
│     桌面 HTTP：ureq + 线程（flowie-sync feature `http`）         │
│     Apple：CKSyncEngine（Swift 包 FlowieCloudKit）               │
│     浏览器：fetch，跑在 Web Worker 里（以后，flowie-wasm）         │
│     测试：MemoryServer                                           │
├──────────────────────────────────────────────────────────────┤
│ L2  Workspace  flowie-doc（实现 RecordStore）                    │
│     打开 · 提交 · apply_remote → ChangeSet · begin/end_edit       │
├──────────────────────────────────────────────────────────────┤
│ L1  Engine  flowie-sync（纯状态机，无 IO，无线程，可编到 wasm）   │
│     outbox→记录 · 记录⊕本地 合并 · 退避策略 · 图片依赖排序 · wire  │
├──────────────────────────────────────────────────────────────┤
│ L0  模型与持久化  flowie-core                                    │
│     Node + 字段时钟 · outbox / sync_state 表 · HLC · 视图层推导   │
└──────────────────────────────────────────────────────────────┘
```

依赖方向：`flowie-app` / `flowie-ffi` → `flowie-doc` → `flowie-sync` → `flowie-core`。

- 引擎不依赖 rusqlite，通过 `RecordStore` trait 访问存储，大约 5 个方法：取 outbox、应用合并结果、确认已上传、读写游标。
- 这个 trait 由 `flowie-doc` 的 `Workspace` 实现，不直接对接 SQLite：远端记录要同时进内存里的 `Tree` 和 Writer 的事务。driver 驱动引擎时，把 Workspace 作为存储传进去。
- `flowie-server` 只依赖 `flowie-sync::wire`。
- CloudKit 的 Swift 包在 macOS 上由 `flowie-cloudkit` crate 链接（§5.2）。
- crate 全图见 [iOS 原生版与跨平台解耦](iOS-Cross-Platform) §3。

## 3. L0 / L1：数据模型与合并规则

### 3.1 时钟

- 时钟里的写入者不是「设备」，而是 **actor**：每个会写库的进程各有一个 `actor_id`，是随机 u64，存进本机 meta 的 `actor.<role>`（role 取 app / share / intents / widget）。iOS v1 只有主 App 进程写库，但以后的扩展和小组件是另外的进程，按进程分 actor 没有成本。meta 里已有的 `device`（设置 → 关于 里显示的设备 ID）继续用来显示和标识设备。
- 每个进程启动时，用库里最大的时钟初始化自己的 HLC。
- 用 HLC（混合逻辑时钟）：`(wall_ms: u48, counter: u16, actor: u64)`，可以全序比较。每次本地修改先 tick；收到远端记录时，用记录里的最大时钟做 merge。用 HLC 而不用纯物理时间，是为了某台设备时钟不准时，因果顺序也不会乱。线上编码见 §4.1。

### 3.2 节点记录

每个节点一条记录，逐字段带时钟：

```rust
struct NodeRecord {
    id: NodeId,
    created: Hlc,                       // 创建时的时钟，只写一次，不参与 LWW（§3.4 用它判断「新增」）
    fields: Fields<Reg<..>>,            // 每个字段 (value, hlc)
}
// 寄存器字段：
//   position = (parent, rank, from)  —— 作为一个寄存器，保证移动是原子的；
//                                       from 是移动前的父节点，解环时用（§3.4）
//   text, note, kind, completed, mirror, image, star, deleted_at
// 不进记录：collapsed（本机，§1 #7）
```

- `modified` 由各字段的最大 HLC 推出来，不单独存。
- 本地存储：`nodes` 表加一列 `clocks BLOB`（每个字段的 HLC，紧凑编码），再加一列 `sync_base BLOB`（最近一次已知的服务器版本或它的哈希，给冲突副本判断和以后的三方合并用）。
- `nodes` 加一列 `extra TEXT`（JSON）：读到不认识的字段就原样存下，写回时带上。iOS 过审有延迟，各端版本混用是常态；没有这一列，旧客户端会把新字段按 LWW 抹掉（§4.1）。
- `outbox(id PRIMARY KEY, dirty_mask INTEGER)`：writer 写 `nodes` 时，在**同一个事务**里写 outbox，这样崩溃也不会丢掉待上传的变更。
- `nodes` 再加一列 `local_seq INTEGER`，本库内单调递增，给以后的多进程场景用（§6）。
- 索引：`nodes(parent)`、`nodes(local_seq)`。往今天的日记里追加内容时，不用把整棵树读进内存，用 SQL 查兄弟节点的最大 rank 就够了。
- 线上的记录分**类型**：`Node`、`Prefs`（同步偏好，现在只放 `saved_searches`）、`Blob`（图片元数据）、`Meta`（zone 级信息，如 `min_writer_version`），以后再加 `Import`。`Envelope` 里带 `kind`，以后加类型不用改协议。
- `sync_state(remote TEXT PRIMARY KEY, cursor BLOB, account TEXT, ...)`：每个后端的拉取游标和账号。
- `purged(id PRIMARY KEY)`：真正清除过的节点 ID，只增不减。收到这些 ID 的记录一律丢弃，否则离线设备带回来的旧记录会把清除掉的节点复活（§3.4）。线上对应服务端保留的删除墓碑（自建的 `records.deleted`、CloudKit 的记录删除），每条只有 16 字节的 ID。

### 3.3 合并

`merge(local, remote) -> merged`：逐字段取 HLC 较大的一方。这个操作满足交换律、结合律和幂等性，所以消息不论以什么顺序到达、重复几次，最后都会收敛。

文本字段（`text`、`note`）的并发编辑：
- **v1**：LWW。如果双方都改过（两边的 HLC 都比 `sync_base` 新），输掉的版本不丢，存进本机的「冲突副本」列表。beta 阶段可以只记录不展示，正式版前补上界面（找回，或者作为兄弟节点插回去）。
- **v2（可选，P5）**：以 `sync_base` 为共同祖先做三方文本合并（diff3）。

### 3.4 树结构的一致性（各端算出同一个结果，不写回）

存储层只保存各个寄存器收敛后的值，「实际显示成什么树」由这些值确定性地算出来：

- **可达性（P0.4a，1.0）**：软删除只给子树根打标记，节点能不能显示由祖先链推导。
- **环（P0.4b）**：并发移动可能导致 A 在 B 下面、B 又在 A 下面。按环里各节点 `position` 的 HLC，**最新那次移动作废**：这个节点在视图里挂回 `position.from`（移动前的父节点）。寄存器只保留最新值，推不出「上一个父节点」，所以 `from` 要随移动一起写进 position。`from` 不存在、已清除，或挂回去又成环，就挂到 ROOT。所有设备算出来都一样，不需要写回。
- **孤儿（P0.4b）**：父节点已经软删除，但另一台设备往它下面新加了子节点。采用「新增优先」：视图里，只要子树里有一个**自身没被删除**、`created` 晚于子树根 `deleted_at` 时钟的节点，这次删除就作废，祖先链恢复显示，同时在 UI 里提示「某页因为另一台设备的新内容被恢复」。只看创建，不看移动和改字：子树里并发的排序或改文字不会让整页复活，移进已删除子树的节点留在回收站里，可以恢复。
  - **已知局限**：比较的是时钟，不是因果。时钟偏慢的设备在不知情时往被删的页下新加子节点，新节点的时钟可能早于删除，这页就不会复活；新节点和它一起留在回收站，恢复这页就能看到，不会丢。HLC 在每次同步时追上对方的时钟，所以只在偏慢的设备离线期间出现。
- **父节点不存在**（还没拉到）：先挂在一个虚拟的「同步中」容器下，父节点到了再归位。现有的 `from_nodes` 会把孤儿挂到 ROOT，这一步要改。
- **真正清除后离线设备才回来**：清除时 ID 进 `purged` 集合，同步到所有设备（§3.2）。之后收到这些 ID 的记录一律丢弃，旧设备上对它们的编辑也不会复活它们。父节点已清除的记录挂到 ROOT 显示，不留在「同步中」。离线设备不需要全量重新同步。
- **模型**：上面这些规则先在 `crates/flowie-core/tests/sync_model.rs` 里用一个独立模型验证（2026-11-26，`383df44`）。3 个时钟有偏差的副本随机编辑、移动、删除、恢复、清除，乱序、重复、部分交换记录，最后全量同步；用 proptest 生成和收缩历史。断言：各端记录和视图一致、无环、不留在「同步中」、不丢记录、清除不被复活、被隐藏的节点都能用「它之后的某次删除」解释。P0.4b 把规则搬进 `Tree` 时复用这套测试框架。
- **同一位置 rank 相同**：已经用 `then(a.cmp(b))` 按 ID 排序，结果确定。

### 3.5 图片

图片按 sha256 命名，天然幂等。上传时保证 **blob 先于引用它的节点记录**。下载时收到 `image` 字段先建行，显示占位图，后台再拉文件（`blobs` 表的宽高跟着节点元数据一起同步，行高不会跳）。blob 在远端的名字由引擎函数生成：现在等于 sha256，开启 E2EE 后改成 HMAC。服务端 blob 的 GC 放到后面做，由客户端发起。

### 3.6 同步范围

- 同步：`nodes`（含软删除）、`blobs` 元数据、图片文件。
- 同步：星标（节点字段 `star`）、`saved_searches`（同步偏好记录，整份 LWW）。
- 不同步：`collapsed`、scroll、window、zoom、hide_completed、unread/seen、写入错误状态。
- `imports` / `import_bases`（分享包的导入状态）：v1 不同步，以后作为普通记录类型加进来。

## 4. L1：引擎接口与 driver

**引擎不做 IO，也不起线程**，只是一个被外部驱动的状态机：

```rust
impl Engine {
    fn next_saves(&mut self, store: &mut dyn RecordStore, limit: usize) -> Vec<Envelope>;
    fn on_saved(&mut self, store: &mut dyn RecordStore, results: Vec<SaveResult>);   // 成功：清 outbox、更新 etag；冲突：合并后重新入队
    fn on_fetched(&mut self, store: &mut dyn RecordStore, batch: ChangeBatch) -> ChangeSet;
    fn backoff(&self) -> Backoff;  // 纯 struct，各 driver 共用
}
```

- **时间和随机数由调用方传入。** 下面这些在 `wasm32-unknown-unknown` 上会 panic，要改：
  - `tree/node.rs` 的 `now_millis`（用 `SystemTime`）
  - `history.rs` 的 `Instant::now`
  - `search.rs` 的 `chrono::Local::now`

  另外，uuid v4 在 wasm 上要打开 getrandom 的 js 支持。
- **每个平台一个 driver**，`flowie-sync::wire` 只提供请求构造和响应解析：
  - 桌面 HTTP：ureq 加一个独立线程，用长轮询。
  - Apple：CKSyncEngine 的委托回调直接调用上面三个方法，后台时机（静默推送、`BGAppRefreshTask`）由系统管理，我们不写定时器。
  - 浏览器：fetch，和整个核心一起跑在 Web Worker 里。
  - 测试：`MemoryServer`（§5.4）。
- 收敛测试直接驱动状态机，不经过 driver。
- 「条件写 + 冲突时返回服务器记录」正是 CloudKit `serverRecordChanged` 的语义，自建服务照着实现即可。
- 推送循环：从 outbox 取一批 → 发送 → 冲突的记录与服务器版本合并后重新入队 → 成功的从 outbox 删掉，并更新 `sync_base` 和 etag。
- **wasm 检查从 1.0 开发期开始**（随 R1），不等到 P1：`cargo check -p flowie-core -p flowie-sync --no-default-features --target wasm32-unknown-unknown`。core 拆两个 feature：`store`（schema 和 SQL，native 和 wasm 都能编）、`writer-thread`（只给 native）。

### 4.1 线上协议（为多种客户端提前定死）

`Envelope { v, kind, id, etag, enc, payload }`。适配器只搬运 payload，不解析内容。

| 项 | 决定 | 理由 |
|---|---|---|
| payload 编码 | **JSON**，不用 postcard | postcard 不带字段名，旧客户端读到新字段会直接丢掉，再按 LWW 写回去，把新字段覆盖掉 |
| 未知字段 | 存进 `nodes.extra`，原样往返 | 跨版本不丢数据的前提 |
| 版本 | 信封带 `v`；zone 里放一条 `Meta` 记录，写明 `min_writer_version`。客户端版本过低时进入只读，并提示升级（不拒绝打开） | 防止旧客户端写坏数据 |
| HLC 编码 | 定宽十六进制字符串 `wall12-ctr4-actor16`，字典序就是时间顺序 | u64 的 actor 超出 JS 能精确表示的 2^53 |
| NodeId | 32 位十六进制 | 同上，各端一致 |
| 枚举 | `kind` 等在线上用字符串标签（`"todo"`），不用数据库里的 u8 | 加新值、调整顺序时不会读错 |
| E2EE 预留 | 信封里预留 `enc: {alg, key_id, nonce} \| null`；blob 的远端名字由引擎生成 | 以后加密不用改协议，也避免明文哈希暴露图片 |
| 测试向量 | `flowie-sync/testdata/*.json` 放黄金向量，native 和 wasm 都要跑过 | 保证各端编解码一致 |

## 5. L3：后端 driver

### 5.1 自建（先做）

`crates/flowie-server`：axum + SQLite，单个二进制。Docker 镜像和对外部署文档放到同步正式版之后（P5）。

- 表：`records(zone, id, etag, seq, payload, deleted)`，`seq` 全局自增，用作游标；`blobs(name, size)` 存在磁盘上。
- API：
  - `POST /v1/zones/{zone}/modify`：条件写，etag 不匹配时返回当前记录
  - `GET  /v1/zones/{zone}/changes?since={seq}&limit=&wait=30`：增量拉取；带 `wait` 时是长轮询，有新 seq 立即返回
  - `HEAD|PUT|GET /v1/blobs/{name}`（PUT 时服务端校验哈希）
  - v1 不做 WebSocket，以后真有需要再加。
- 认证：v1 用管理员 CLI 签发的设备 token（Bearer），不做用户体系；TLS 交给反向代理。一个 zone 对应一个大纲，以后做共享子树时，也可以给共享子树单独开一个 zone。
- 客户端：
  - 桌面：`flowie-sync` 的 `http` feature（ureq，同步 IO，和现在 writer 线程的模型一致，不引入 tokio）。
  - iOS：同一份 HTTP driver 经 UniFFI 使用，只在前台拉取，后台靠 BGAppRefresh，标 beta。
  - 浏览器：fetch driver，引擎和协议不变。

### 5.2 CloudKit 原生（macOS 14+ / iOS 17+）

- 私有数据库，自定义 zone `Outline`，记录类型 **`Record`**（2026-11-27 定下，原写 `Node`）：每条 Flowie 记录一个 CKRecord，节点的 record name 是节点 ID 的 hex，同步偏好是 `prefs`。只用一个记录类型，因为记录的种类（`Node`、`Prefs`，以后的 `Blob` 元数据、`Meta`）已经写在信封的 `kind` 里，加种类不用动 CloudKit 的 schema。唯一的字段 `envelope` 是加密字符串（`encryptedValues`），放整个信封的 JSON；不需要索引（CKSyncEngine 按 zone 变更拉取，不查询；加密字段也不能建索引）。完整 schema 见仓库的 `docs/sync.md`「CloudKit schema」，部署 Production 前照它核对。
- 图片文件暂不走 iCloud：以后加一个记录类型 `Blob`（`CKAsset`），作为一次只增的 schema 部署。
- 用 **CKSyncEngine**：change token、批量、重试、推送订阅、账号切换都由它处理。
- **Swift 包 `FlowieCloudKit`**（SwiftPM），macOS 和 iOS 共用，只做两件事：
  - CKRecord 和 `Envelope` 字节互转；
  - 把 CKSyncEngine 的委托回调转给 UniFFI 生成的 `SyncEngine` 对象：`nextRecordZoneChangeBatch` 调 `next_saves`，拉取事件调 `on_fetched`，`serverRecordChanged` 调 `on_saved(Conflict)`。
- **iOS**：Xcode 工程直接依赖这个包和 `flowie-ffi` 的 XCFramework。
- **macOS**：crate `flowie-cloudkit`（2026-11-27 已做，和原计划有两处不同）。
  - build.rs 直接用 `swiftc` 把 `FlowieCloudKit` 的源文件和一个小的 C 桥（`swift/Bridge.swift`）编成静态库，不用 `swift build`：包里的 FFI 绑定是生成的、不进仓库，`swift build` 在干净的检出上解析不了整个包。只要 Command Line Tools。
  - 不放在默认关闭的 feature 后面：macOS 上默认编进去（CI 的 macOS 机器本来就有 Swift），Windows / Linux 上 build.rs 直接跳过，crate 编成不带 Swift 的空壳；`FLOWIE_CLOUDKIT=0` 可以在 macOS 上也跳过。这样平时的 clippy / test 就覆盖了链接。
  - 桥是 JSON 消息：CKSyncEngine 的回调在它自己的线程上，把问题（`unsent`、`next_saves`、`saved`、`fetched`、`resend_all`）连同回复令牌放进队列，叫醒 GPUI 主线程；`CloudDriver::pump` 用 `flowie-doc` 的 `NativeSync` 回答。iOS 走 flowie-ffi，回答的是同一个 `NativeSync`。
  - 没签 iCloud entitlement 的构建（源码、Homebrew、GitHub 版）先用 SecTask 检查，直接显示「此版本无法使用 iCloud」，不碰 CKContainer（否则进程会被结束）。
- `objc2-cloud-kit` 直接调用的方案不再考虑。
- **技术验证**（2–3 天，1.0 开发期并行，通过标准见[排期 §4](Release-Plan)）：重点是 Swift 调用的 UniFFI 符号链进 Rust 二进制后不被裁掉、回调线程，以及 Developer ID 签名的构建能否通过 provisioning profile 拿到 CloudKit。
- 签名与 entitlements：
  - 需要 `com.apple.developer.icloud-container-identifiers`、`com.apple.developer.icloud-services = CloudKit`、`com.apple.developer.aps-environment`，同时需要 provisioning profile。
  - 改动点在 `appstore/macos/Flowie.entitlements` 和 `scripts/package-appstore.sh`。
  - Homebrew 和 GitHub 版（Developer ID 签名）如果拿不到带 iCloud 能力的 profile，就只能用自建。
- 上线前要在 CloudKit Dashboard 把 schema 部署到 Production，之后字段只能加、不能删。所以 payload 打包成一个字段是对的：以后 schema 怎么变都不碰 CloudKit 的 schema。

### 5.3 CloudKit Web Services（不做）

可以让 Windows 和 Linux 通过 REST 和用户在浏览器里登录 Apple ID 共用 iCloud 数据，但体验差，这些平台用自建即可。留个记录，不排期。

### 5.4 MemoryServer

进程内用 `HashMap` 加 seq，实现和自建服务器相同的语义，可以注入延迟、乱序、重复投递、条件写失败。所有收敛测试都基于它；自建服务器另有 CI 集成测试。

## 6. L2 / L4：Workspace 与 App 集成

- **调度**：
  - 桌面 HTTP driver 是一个独立线程，和 `flowie-store` 线程平级，自己安排推送和拉取。
  - CloudKit 下，driver 只负责把回调转给引擎。
  - 拉取结果交给 UI 线程。
- **远端变更怎么进 UI**：`Workspace::apply_remote(records) -> ChangeSet`，底层调 `Tree` 上的同名方法。
  - 它更新索引和 revision，但**不进 journal、不进 undo、不写 outbox**，只标记 dirty 等待落盘。
  - `ChangeSet` 和本地 Op 的 `Outcome` 是同一个类型 `{changed_ids, structure_changed, focus}`（见 [iOS 原生版与跨平台解耦](iOS-Cross-Platform) §3.2），GPUI 和 iOS 的 diffable data source 都只走这一条按节点刷新的路径。
  - 一批记录先全部写进记录层，最后只重新推导一次视图（首次同步时会连续来很多批）。
- **正在编辑的那一行被远端改了**：
  - 编辑器里的缓冲以本地为准，失焦时再按字段合并（复用 `7091bf6` 里保留待提交编辑的逻辑）。
  - 输入法组字期间（marked text）绝不改动焦点行。
  - 这条规则写在 `flowie-doc` 里（`begin_edit(id)` / `end_edit(id, text)`），GPUI 和 Swift 都只上报焦点状态，自己不做判断。
- **其他进程**：iOS v1 不做多进程写库。App Intent 跑在主 App 进程里直接写；分享扩展（iOS 1.1）写一个 inbox 文件，由主 App 在回到前台或后台刷新时导入。`local_seq` 留给以后小组件这类场景：主 App 用 `WHERE local_seq > 上次看到的值` 读出别的进程写进来的行，走 `apply_remote` 的同一条路径。
- **iOS 生命周期**：进入后台前先调 `end_edit` 再 `flush`（outbox 一起落盘），结束写事务、释放数据库锁，否则会被系统以 `0xdead10cc` 杀掉。推送和拉取只在主 App 里做。
- **首次同步**：
  - 同步前先自动快照，导出 `.flowie` 到备份目录。
  - 云端为空：全量上传。
  - 本地为空，或者只有一份没改过的教程（§1 #4）：丢掉本地，全量下载。
  - 两边都有数据：给出两个选项，「合并」（默认，ID 全局唯一，结果是并集）或「用云端替换本机」。
- **设置页**（`settings/` 新增 Sync 页）：后端选择（iCloud / 自建 URL + token / 关闭）、立即同步、上次同步时间、错误信息、冲突副本列表。
- **状态**：标题栏或底部一个小图标，显示「已同步 / 同步中 / 离线 / 出错」，和现在 `Writer::last_error` 的提示整合在一起。
- **MCP**：agent 写入的内容自然会进入同步，不用特殊处理。
- **教程**：同步功能在教程里加一课（CLAUDE.md 的要求）。

## 7. 实施阶段

| 阶段 | 版本 | 内容 | 产出 / 验收 |
|---|---|---|---|
| **P0-a 格式准备** | 1.0 | P0.1 → R1 → P0.2 → P0.3 → P0.4a → P0.5 → 迁移框架，见 §7.1 | 不联网也能上线；现有测试全部通过；1.0 之后的格式变化都能自动升级 |
| **P0-b** | 1.1 | P0.4b、P0.6、P0.7，走迁移 | 现有测试通过；rc 和 1.0 用户的库自动升级 |
| **P1 引擎** | 1.1 | `flowie-sync`：`NodeRecord`、合并、状态机、`RecordStore`、`wire`（含黄金向量）、`MemoryServer` | **收敛性质测试**：N 个副本随机编辑、移动、删除、恢复，以随机顺序、随机重复交换；断言最终状态相同、树无环、没有丢失任何未删除内容 |
| **P2 自建** | 1.1 | `flowie-server` + HTTP driver + 长轮询 | 两个 Flowie 实例连同一台服务器端到端同步；CI 里起服务器跑集成测试 |
| **P3 App 集成** | 1.1 | driver 线程、`apply_remote`、设置页、状态、首次同步向导（含快照）、冲突副本、i18n、教程 | 手工测试矩阵：离线编辑后上线；同一行并发编辑；删除和新增子节点并发；大图片 |
| **P4 CloudKit 原生** | 1.1 或 1.2 | `FlowieCloudKit` + `flowie-cloudkit` → 最低系统升到 macOS 14 → entitlements 和打包 → Dashboard 部署 schema | App Store 构建里两台 Mac 通过 iCloud 同步。技术验证顺利就和 P2 同一版发布 |
| **P5 增强（可选）** | — | 三方文本合并、E2EE（自建）、Docker 与对外发布、服务端 blob GC、分享包状态同步、共享子树（zone）、文件夹 driver | 按需 |

### 7.1 P0 的 commit 拆分

| # | 版本 | 内容 | 规模 | 改格式 | 依赖 |
|---|---|---|---|---|---|
| P0.1 | 1.0 | 确定性 ID：日记根、日记页、日记页空行。日记全部按 ID 查找，删掉 meta `journal`。`journal_root` / `ensure_day` / `day_id(date)` 从 `outline/journal.rs` 搬进 `flowie-core`，不依赖 GPUI（iOS 的 App Intent 要用）。教程改成本机 meta 记根 ID（§1 #3 #4 #9 #10） | 小 | 否 | — |
| R1 | 1.0 | 新建 crate `flowie-doc`，抽出 `Workspace`：`main.rs` 的打开流程（`store::open`、load、`Writer::spawn`）加 `outline/history.rs` 的提交路径（`commit_with_imports_and_trash`：History、`take_dirty`、Writer、trash）。`Outline` 改为持有 `ws`，行为不变，限时 3 天。同时做：`deny.toml` 的 wrappers、core 拆 `store` / `writer-thread` 两个 feature、时间注入、wasm CI 检查（见 [iOS 原生版与跨平台解耦](iOS-Cross-Platform) §3） | 小 | 否 | P0.1 |
| P0.2 | 1.0 | meta 拆成本机和同步两类；星标改成节点字段 `star`（§1 #7 #8） | 小到中 | 是 | — |
| P0.3 | 1.0 | rank 改成字符串分数索引，删掉 `renumber`。改 `tree/`、`structure.rs`、`package/import`/`merge`（分享包导入时 rank 是重新算的，包格式不受影响）。字母表按 ASCII 顺序（`0-9A-Za-z`），保证 SQLite 默认的 BINARY 排序和 Rust 的字节序一致（§1 #1） | 中 | 是 | — |
| P0.4a | 1.0 | 视图层：`Tree` 分成「记录」和「推导出的索引」两层，先只做可达性推导（§3.4） | 中 | 否 | — |
| P0.5 | 1.0 | 软删除：加 `deleted_at`，去掉 `trash` 表和 `Writer::trash/untrash`；回收站改成查询被删除的子树根；搜索、链接、MCP 跳过不可达节点（§1 #2） | 大 | 是 | R1、P0.4a |
| 迁移框架 | 1.0 | 在 `store::open` 里按 `PRAGMA user_version` 逐步迁移，迁移前把库复制成备份；取代「旧库改名放到一边」。从这里起格式冻结 | 小 | — | — |
| P0.4b | 1.1 | 推导层确定性地解环、处理孤儿、把缺父节点的放进「同步中」容器，都不写回；`break_cycles` 不再写 dirty（§1 #5，§3.4）。**已完成（`cb1539a`）**，现状见表下说明 | 中 | 否 | P0.4a |
| P0.6 | 1.1 | `Change { id, before: Option<Node>, after: Option<Node> }` 改成按字段的补丁（`{ id, field, before, after }`，建行和删行单独表示）。撤销按字段应用，字段已被远端改过就跳过。outbox 的 `dirty_mask` 和按节点刷新界面也用这份补丁（§1 #6）。**已完成（`db9ed26`）**：补丁在 `tree/change.rs`（`Change { id, edit: Create \| Remove \| Set { before, after } }`），星标不再进日志 | 中 | 否 | R1 |
| P0.7 | 1.1 | HLC（按进程分 actor）；`clocks`（含 `created` 的 HLC）/ `moved_from` / `sync_base` / `extra` / `local_seq` 列；`purged` 表；`nodes(parent)` 和 `nodes(local_seq)` 索引；`outbox` / `sync_state` 表；writer 在同一事务里写 outbox（§3.1 §3.2）。迁移时用 `ALTER TABLE` 加列，已有节点的时钟从 `modified` 推出。**已完成**：`d48cdcb`（HLC、字段时钟、format 6）、`97f77d9`（outbox、墓碑、写入顺序）、`72b5d09` 与 `cecde15`（解环和复活改用时钟） | 中 | 是（迁移） | R1 |

**P0.4b 的现状与留给 P0.7 的事**（2026-11-26）：

- `Tree` 的推导层（`index.moved`、`index.revived`）在加载和每次可能影响全局的修改后重新推导，记录本身一律不写回；`Tree::parent` 返回节点在视图里的位置。普通的移动和编辑仍是增量更新，删除、恢复、成环、动到隐藏区域时才全量重推导（`needs_reindex`）。
- 加载时不再把父节点缺失的记录挂到 ROOT，而是和运行时一样等父节点到来（隐藏）。单机上只有坏数据会出现这种记录；P3 的「同步中」容器会把它们显示出来。
- 解环时选「最新那次移动」暂时用节点 ID（记录还没有 position 的时钟），撤销后挂到 ROOT。**P0.7** 要把 `Tree::move_order` 换成 position 的 HLC，撤销后改挂 `moved_from`。
- 「新增优先」暂时比较毫秒级的 `created` 和 `deleted_at`。系统时钟往回调过之后再删除，子树里较新的节点会让这次删除不生效。**P0.7** 换成 HLC 后，时钟单调，这个问题随之消失。

**P0.7 落地时定下的细节**（2026-11-26）：

- **墓碑带时钟，不是只增不减**：`purged(id, at)` 记下每次真正删除（回收站清除、合并行时删掉的行、撤销新建）的时钟。之后有任何字段的写入晚于这个时钟，记录就继续存在。撤销删除会重新写入所有字段，所以撤销合并之后其他设备不会把这一行丢掉。离线设备在删除之后又编辑过这条记录，也会把它带回来，和「新增优先」一样，宁可多留内容。P1 的合并规则按这一条实现，模型（`tests/sync_model.rs`）也要随之改成同样的语义。
- 父节点在墓碑里的记录，视图里显示在顶层；同时修掉了「删掉环里的一半，另一半跟着消失」的问题。
- outbox 的 `dirty_mask` 用 `hlc::Reg` 的位，`hlc::REMOVED`（第 15 位）表示整条记录已删除；同一批写入共用一个 `local_seq`。
- 进程的 actor ID 存在本机 meta 的 `actor.app`；0 留给从旧数据推出来的时钟。
- 解环：先比较 position 的时钟，时钟相同时再比较节点 ID；撤销那次移动后，节点挂回 `moved_from`。复活判断比较的是删除时钟和创建时钟。

**P1 落地时定下的细节**（2026-11-26）：

- 后端只存储、不合并，保存时会整条替换记录。所以引擎发出的不是本地版本，而是「本地 ⊔ base」：base 是这台设备最后看到的后端版本，条件写会校验它仍是最新。合并只增不减，所以一次保存永远不会丢掉后端已有的写入。没有这一条时，删掉记录的设备会用一条光秃秃的墓碑覆盖它看过的写入，收敛测试和 `tests/no_overwrite.rs` 复现过这个问题。
- 确认送达时，若「本地已包含于发出的记录」，就把它从 outbox 移除；否则留着下次再发。
- base 存在独立的 `bases(id, etag, record)` 表里，已经删除的记录也能保留，取代了原先 `nodes.sync_base` 那一列（format 6 尚未发布，直接改）。
- 收敛测试：3 台设备、真实 `Tree`，随机编辑、移动、回收站、硬删除，夹杂部分推送、部分拉取和丢失的回应。断言各端记录、墓碑、视图完全一致；视图无环；每台设备的视图都等于从头推导的结果。

**格式升级**：

- **1.0 之前**：开发时每个 commit 都可以改 FORMAT，但 P0-a 全部完成前不发新的 rc，让 rc 用户只升级一次。旧库会被改名成 `.old-<毫秒>` 放到一边，App 里没有提示，所以这一版的 release notes 和 TestFlight 说明要写明「升级前先导出 `.flowie`」。
- **1.0 起**：格式变化都要写迁移。CLAUDE.md 里「不写迁移」的规则，在发布 1.0 的那个 commit 里改掉。

## 8. 已决定

1. `collapsed` 不同步，每台设备各自记录（二次修订；原决定是默认同步）。在手机上随手折叠，不应该打乱 Mac 上的视图。
2. 软删除的保留期沿用现在回收站的保留期；跨设备时以服务器时间为准。
3. 自建的认证 v1 只用管理员签发的设备 token，不做多用户。
4. 最低系统版本从 macOS 13.0 升到 14.0，原生 CloudKit 直接用 CKSyncEngine，不自己维护 change token。
5. CloudKit Web 不做。
6. 后端顺序（二次修订）：自建先开发，是第一个给用户用的后端；CloudKit 技术验证从 1.0 开发期并行做，顺利就和自建同一版发布，否则自建先发、iCloud 下一版。iOS 首发以 iCloud 为主，自建标 beta。
7. 星标改成节点字段 `star`；`saved_searches` 作为同步偏好记录，整份 LWW（§1 #8）。
8. 教程不用确定性 ID，首次同步时丢掉本机未改动的教程；iOS 不插入教程（§1 #4）。
9. 时钟按进程分 actor，不按设备（§3.1）。引擎不做 IO；没有统一的 `Remote` trait，每个平台一个 driver（§4，二次修订）。
10. 线上协议：payload 用 JSON，加上 `extra` 列、`min_writer_version`、十六进制 HLC、字符串枚举，并预留 E2EE（§4.1）。
11. CloudKit 走 Swift 包 `FlowieCloudKit`，macOS 和 iOS 共用；放弃 objc2 方案（§5.2）。
12. 1.0 包含 P0.1、R1、P0.2、P0.3、P0.4a、P0.5 和迁移框架；其余的放进 1.1，走迁移（§7.1）。
13. 浏览器也用 SQLite（sqlite-wasm + OPFS，跑在 Worker 里），schema 只有一份，不另做 IndexedDB 存储。
14. 文件夹后端（把每个 actor 的追加日志放进 iCloud Drive 或 Syncthing）不能替代自建和 CloudKit：iOS 后台读不到，iOS 上也没有 Syncthing。以后可以作为第三个 driver（P5）。
15. 自建 v1 用长轮询，不做 WebSocket。

## 9. 与 iOS 原生版 / 跨平台的对齐（二次修订）

对照 [iOS 原生版与跨平台解耦](iOS-Cross-Platform)：iOS 用 SwiftUI + UIKit 原生界面，经 UniFFI 调 `flowie-doc`；浏览器是 TS 界面加 wasm 核心。

| 设想 | 对同步的要求 | 落到哪里 |
|---|---|---|
| iOS 原生界面，Swift 只做投影 | 合并、树推导、提交全在 Rust | `flowie-ffi` 暴露 Workspace / Op / Outcome / SyncEngine；Swift 不碰 SQLite |
| App Intent「记到今天日记」 | 不读整棵树就能找到今天的日记页并追加 | 日记逻辑在 core（P0.1）；确定性 ID；`nodes(parent)` 索引；rank 能直接用 SQL 比较（P0.3） |
| 分享扩展（iOS 1.1） | 不做多进程写库 | 用 inbox 文件，由主 App 导入（§6） |
| iOS 进程随时被挂起或杀掉 | 推送和拉取能随时中断、随时恢复 | 引擎不做 IO（§4）；CKSyncEngine 管后台时机；进后台前 `end_edit` + `flush` 并释放锁（§6） |
| iOS 过审滞后，版本混用 | 旧客户端不能抹掉新字段 | `extra` 列和 `min_writer_version`（§4.1）；iOS 遇到更高版本就进入只读，并提示更新 |
| 光标与输入法组字 | 远端改动不能打断组字，也不能弄乱光标 | `begin_edit` / `end_edit` 在 `flowie-doc`；FFI 边界统一用 UTF-16 偏移 |
| `Op → Outcome`，按节点刷新界面 | 远端变更和本地 Op 用同一种变更描述 | `ChangeSet` 就是 `Outcome`（§6）；P0.6 的按字段补丁 |
| macOS 和 iOS 都用 CloudKit | 一份适配器两端共用 | §5.2 的 Swift 包 |
| 数据目录由宿主传入（iOS App Group） | 引擎和图片下载不自己计算路径 | `Workspace::open(db, images_dir, actor_role)` |
| 教程按平台不同 | 新设备加入同步时，不产生第二份或混在一起的教程 | §1 #4；iOS 不插入教程 |
| 浏览器版（自建后端） | 引擎和协议能编到 wasm；schema 只有一份 | §4 的 wasm 检查；§8 第 13 条 |
| 以后要加的同步内容 | 加类型不改协议、不动 CloudKit schema | `Envelope` 带 `kind`（§3.2） |

**先后**：P0.1 同时完成 iOS 需要的「日记抽出」；R1 是 `flowie-doc` 的第一步；iOS v1 依赖本条目的 P0 到 P4。
