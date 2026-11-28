# 按节点同步 TODO

## 进行中 · Now

- [ ] 打包上线带 iCloud 的 Mac App Store 版 @high #cloudkit #manual
  使用新的带 `iCloud.flowie.spokey.cn` 容器的 Mac App Store profile 打包上架，满足 iOS v1 发布门槛（见 [iOS §8](iOS-Cross-Platform)）。
  2026-11-28 决定：不撤回审核中的 Mac App Store 1.0.0（不带 iCloud），等它过审上架后，再把带 iCloud 的版本作为 **1.1.0** 单独送审。理由：iCloud 尚未真机验证（iPad 收不到图片 Blob 正在排查），撤回会重新排队，首审塞进 iCloud 权限、同步与数据库迁移风险更高；1.0.0 → 1.1.0 升级时迁移会自动备份。顺序：1.0.0 过审 → 修好 iPad 图片同步并完成 sync:4 真机实测 → 版本号改 1.1.0、整理 CHANGELOG、`scripts/package-appstore.sh` 送审 → 1.1.0 上线后 iOS 送审。
  2026-11-28 Mac 1.1.0 (279) 已传 Mac TestFlight（VALID，Internal 组可装），连 CloudKit Production，用于和 iOS TestFlight 版做 Mac↔iPhone 实测。首次上传被 App Store Connect 以 90046 拒收：发行 profile 的 `icloud-container-environment` 允许 Production 与 Development，签名里不写这个键会被当成空值；`cf37347` 让 `package-appstore.sh` 在 App Store 构建里显式写 `Production`。
  2026-11-28：Mac App Store 1.0.0 撤回，带 iCloud 的 1.1.0 (301) 已提交审核（WAITING_FOR_REVIEW，过审自动发布）。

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
