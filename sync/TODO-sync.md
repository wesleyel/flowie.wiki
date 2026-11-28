# 按节点同步 TODO

## 进行中 · Now

- [x] Mac + iPhone 真机 Development 环境 CloudKit 联调 @high #cloudkit #manual
  前提：完成 Apple 开发者后台 App Group / 扩展 App ID 配置（见 [TODO-ios](TODO-ios)）；Mac 端已支持 `scripts/package-appstore.sh --dev`（`3c8f02e`）打开发签名包对接 CloudKit Development。
  验收矩阵：首次同步、两边同时编辑、离线后合并、同一天日记只有一页、换账户重发；验证 Mac 端静默推送与每分钟轮询兜底。
  2026-11-27 用户在 Mac（`package-appstore.sh --dev`）与 iPad（Xcode 开发签名）上实测双向同步通过。
- [x] 在 CloudKit Dashboard 核对 schema 并部署到 Production @high #cloudkit #manual
  核对 Development 自动生成的 schema（自定义 zone `Outline`、记录类型 `Record`、加密字段 `envelope`，完整定义见仓库 `docs/sync.md`），确认无误后部署到 Production（部署后不可删字段）。
  2026-11-27 已从 Development 删掉排查 HTTP 500 时留下的测试类型 `Probe`；Development 对 Production 的差异只剩 `Record`（`envelope ENCRYPTED STRING`），核对无误，待打磨完成后由维护者部署。
  2026-11-28 维护者确认 `Record` 已部署到 Production（`Blob` 同日部署，见下）。
- [ ] 打包上线带 iCloud 的 Mac App Store 版 @high #cloudkit #manual
  使用新的带 `iCloud.flowie.spokey.cn` 容器的 Mac App Store profile 打包上架，满足 iOS v1 发布门槛（见 [iOS §8](iOS-Cross-Platform)）。
  2026-11-28 决定：不撤回审核中的 Mac App Store 1.0.0（不带 iCloud），等它过审上架后，再把带 iCloud 的版本作为 **1.1.0** 单独送审。理由：iCloud 尚未真机验证（iPad 收不到图片 Blob 正在排查），撤回会重新排队，首审塞进 iCloud 权限、同步与数据库迁移风险更高；1.0.0 → 1.1.0 升级时迁移会自动备份。顺序：1.0.0 过审 → 修好 iPad 图片同步并完成 sync:4 真机实测 → 版本号改 1.1.0、整理 CHANGELOG、`scripts/package-appstore.sh` 送审 → 1.1.0 上线后 iOS 送审。
  2026-11-28 Mac 1.1.0 (279) 已传 Mac TestFlight（VALID，Internal 组可装），连 CloudKit Production，用于和 iOS TestFlight 版做 Mac↔iPhone 实测。首次上传被 App Store Connect 以 90046 拒收：发行 profile 的 `icloud-container-environment` 允许 Production 与 Development，签名里不写这个键会被当成空值；`cf37347` 让 `package-appstore.sh` 在 App Store 构建里显式写 `Production`。

## 长期 · Later

- [ ] iCloud 图片文件同步（新增 `Blob` CKRecord，目标 iOS 1.0.1 / 2027-01-15，Mac 与 iOS 同时发） @medium #cloudkit #p5
  当前 iCloud 仅同步文本与元数据，另一端图片显示占位图；后续新增只增的 `Blob`（`CKAsset`）记录类型部署到 CloudKit。Production schema 只能增加不能删除，字段要一次定好；`CKAsset` 不能放进 `encryptedValues`；blob 先于节点上传由引擎 `next_saves` 保证；iOS 只需要下载端（不能插入图片）。约 4–5 天。
  2026-11-28 代码已完成（main 71de3c5、21e0704），等待手动步骤后才能勾选：① 用开发签名的 build 在 Development 环境保存一次 Blob，生成 schema；② 在 CloudKit Dashboard 把以下内容部署到 Production：记录类型 `Blob`（recordName = `flowie_sync::blob_name`，即 `<sha256>.<ext>`），字段 `file` Asset、`width` Int(64)、`height` Int(64)、`mime` String，均为普通字段、无需索引（见 docs/sync.md「CloudKit schema」）；③ Mac→iPhone 真机测试：图片先于条目上传、iPhone 上占位图换成图片且页面不跳。注意：本版之前已经同步过的图片条目不会补传文件，只有条目再次发送（编辑、重新登录、换账户、首次启用 iCloud）时才上传。Blob 删除照旧忽略，不做 GC。
  2026-11-28 ①② 已完成：Mac 开发签名版（`8923852`）在 Development 上传图片生成 `Blob`，已部署到 Production（`file` ASSET，`width`/`height` INT64，`mime` STRING；Dashboard 自动加的 QUERYABLE/SORTABLE/SEARCHABLE 索引无害）。只剩 ③ Mac→iPhone 真机测试。
  2026-11-28 iPad 收不到 Blob 已修（main fe4de43）：iPad 增量 fetch 拿到了「带」条目但文件没留下，根因未能复现确认（当时没有日志；iPad 上的 build 已含 Blob 代码，全量 fetch 和新装 iPhone 都正常，怀疑 CKSyncEngine 增量/后台 fetch 交来的 `Blob` 没带下载文件，被静默丢弃，change token 越过后不会再来）。修法：每次 fetch 结束后向 iCloud 按名补取「条目引用、本机却没有」的图片（`NativeSync::missing_files` → `CKDatabase.records(for:)`），Mac 同样生效；每个收发的 `Blob` 都写 os_log（subsystem `flowie.spokey.cn`，category `icloud`），Debug 版另写 App Group 里的 `sync-debug.log`（256 KB 轮转）。iPad 真机已验证：图片落到 `flowie.sqlite.images/77/…jpg`，`blobs` 有 258×258 一行，按名补取路径也在真机上走通。下次再丢文件，看日志里的 `fetched Blob …:` 一行即可定位。
  2026-11-28 iPhone Air 全新安装首次同步：Mac 上加的图片（「带」）正常下载并显示 ✅。iPad（加图前已在同步、增量收到该条）却没有存下文件，排查中。
- [ ] 同步 P5 增强项（按需排期） @low #p5
  候选项：以 `sync_base` 为共同祖先的三方文本合并（diff3）、自建端到端加密（E2EE，信封已预留 `enc` 字段）、Docker 镜像与对外自建部署文档、服务端 blob GC、分享包导入状态（`imports`）同步、共享子树（独立 zone）、文件夹 driver。

## 已完成 · Done

- [x] M1 树语义收敛模型与推导层 P0.4b（2026-11-26） #m1
  独立收敛模型（`708bdf6`，`crates/flowie-core/tests/sync_model.rs`）修正了三处核心设计：`position` 带 `from` 供解环、清除使用墓碑集合、`新增优先` 仅看未删除子节点 `created`。
  P0.4b（`f96b7ea`）在 `Tree` 推导层（`index.moved`、`index.revived`）完成解环、复活与缺父节点等待，一律不写回；随后合并评审修复（`a0652ef`）。
- [x] P0.6 按字段补丁与撤销/内存优化（2026-11-26–27） #m1
  `tree/change.rs` 改为按字段补丁（`d10f83f`），撤销仅在字段仍等于 `after` 时写回，星标不进撤销日志。
  rebase 到 1.0.1 后补三项性能/内存优化：撤销步骤按字段合并且新建只记父节点（`92b3d2c`，五本小说导入撤销步骤降到 0.7 MB）；删除不再全量重推导（`0a28e3d`，移到废纸篓回到 2.3 ms）；未单改字段前节点共用时钟（`7e3e698`，树内存从 15.9 MB 降到 12.8 MB）。
- [x] P0.7 HLC、format 6 迁移、outbox 与带时钟墓碑（2026-11-26） #m1
  落地 HLC 与字段时钟、format 6 迁移（`85e7981`）、outbox 与 `purged(id, at)` 墓碑（`c917899`）、解环与复活改用 HLC（`4b4f49d`、`d1d3774`）。
  关键定案：墓碑带时钟（晚于清除时钟的写入可复活，保撤销合并与离线编辑）；`dirty_mask` 用 `hlc::Reg` 位（第 15 位 `REMOVED`）；进程 actor 存 `actor.app`（0 留给旧数据推导）。
- [x] P1 同步引擎与三设备真实 Tree 收敛测试（2026-11-26） #m1
  完成 `flowie-sync` 线上格式与合并（`b948ea6`）、引擎与 `MemoryServer` 三设备真实 `Tree` 收敛测试（`f2d4ed2`）、`Workspace` 作为 `RecordStore` 落盘（`70e74b7`）。
  关键定案：发送「本地 ⊔ base」防覆盖（`tests/no_overwrite.rs`）；`bases(id, etag, record)` 独立建表以保留已删除记录；仅当本地包含于已发送记录时才清 outbox。
- [x] P2 自建同步服务器与 HTTP driver（2026-11-26） #m1
  实现 `crates/flowie-server`、桌面 HTTP driver（`ureq`，信任系统证书）、长轮询，以及双数据库 `Workspace` 经服务器跨重启同步的端到端测试（`22d8e7c`）。
- [x] P3 桌面同步 UI、冲突副本与端到端实测（2026-11-27） #m1
  完成编辑中行暂存远端修改与崩溃基线补回（`9cfb865`）、双线程 `SyncDriver`（`39f6ffe`）、设置 → 同步与顶栏图标、首次同步 `VACUUM INTO` 快照、丢弃未动教程、App Store `network.client` 权限、隐私政策与 `docs/sync.md`（`d61693a`）、图片同步（`3cd3055`）、冲突副本记录（`1fd6b5d`）与找回界面（`fe4195a`）、beta 标注（`b0d6430`）、`Prefs` 偏好同步 `saved_searches`（`a8f6dc5`）、「从服务器重新开始」（`343c2a2`）及令牌输入框折行修复（`1c1d415`）。
  两台真实实例连本地服务器验证通过：仅留一份教程，MCP 写入数秒同步到另一端。
- [x] P4 CloudKit 账号侧与双端代码落地（2026-11-27） #m2 #cloudkit
  账号侧：已建容器 `iCloud.flowie.spokey.cn`，App ID `flowie.spokey.cn` 已开 iCloud（CloudKit）与推送，Mac App Store profile 已重签带容器。
  代码侧：换后端时整份入 outbox 重发 + `flowie-doc::NativeSync` + 假 CloudKit 后端测试（`af38e25`）；iOS `FlowieCloudKit` 解耦为 `CloudSyncHost` 协议、`CloudController` 与静默推送（`ebe3df7`）；Mac `crates/flowie-cloudkit` + 设置页三段切换 + `package-appstore.sh` 权限注入 + x86_64 Swift 链接通过（`867d4be`）。
  已知限制：无真机与带 CloudKit 开发签名，尚未与真实 iCloud 通信；单条超 1 MB 存不上；图片暂不同步。
- [x] Mac 开发签名包与 App Store 打包修复（2026-11-27） #m2 #cloudkit
  `appstore/macos/about.toml` 接受 `CDLA-Permissive-2.0` 修复 `ThirdPartyNotices.txt` 生成中断（`703c15c`）；`scripts/package-appstore.sh --dev` 支持 Apple Development 自动签名并指向 CloudKit Development 环境，供 Mac + iPhone 联调（`3c8f02e`）。
