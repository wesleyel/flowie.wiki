# 截图脚本提速

状态：执行中（2026-11-28）。只做时间优化，不做无头截图（离屏渲染原型仍会弹出窗口，见 §4）。任务见 [TODO-release](TODO-release)。

## 1. 现状实测（2026-11-28）

| 流程 | 截法 | 实测 | 大头 |
|---|---|---|---|
| macOS `scripts/screenshots.py` | agent socket 的 `shot.*` 摆好状态，`screencapture -x -o -l <窗口号>` | en-US 浅色 9 张 20.8 s；单次截图约 150 ms | 固定 sleep 共 18.6 s（每张前 `SETTLE` 1.6 s、建数据后 1.5 s、两张图中途各 1.2 s） |
| iOS `scripts/ios-screenshots.py` | 每张重启 app + launch 参数，`xcrun simctl io screenshot` 每 0.5 s 一帧，PIL 比较到连续 6 帧稳定，再补 8 帧挑光标 | iPhone en-US 5 张 208 s；每张 17–32 s、14–17 帧；单帧 0.45–0.9 s，偶有 3 s | 帧数（至少 14 帧）、切换语言重启 24 s、`prepare` 48 s |
| `scripts/appstore-screenshots.py` | PIL 加框 | 20 张 4.7 s | — |

画面实际稳定时间：大多数 0.3 s 内；06-focus 约 1.3 s（滚动条停留 0.9 s 再淡出 0.3 s）。

## 2. 计划

### 2.1 macOS：按动画结束截图，去掉固定等待

1. app（仅 `screenshots` 构建）新增 `shot.idle`：自上次 `shot.*` 调用后已至少画过一帧，且最近 100 ms 内没有请求动画帧（大纲动画、提示条、滚动条淡出都经 `request_animation_frame`），即为空闲。
2. 脚本把 `SETTLE`、建数据后的 1.5 s、两张图中途的 1.2 s 全部换成「轮询 `shot.idle`，带超时」。
3. 预期：每轮 9 张从 20.8 s 降到约 6 s。

不做多窗口并行：同一时间只有一个窗口是 key window，其余窗口标题栏变灰、不画光标，截图不一致。

### 2.2 iOS：少截帧、少重装

1. 稳定判定从 6 帧降到 3 帧，帧间隔 0.5 s → 0.2 s，启动后先等 2 s → 1 s。
2. 稳定的几帧完全一样（没有光标在闪）时，跳过补拍的 8 帧；只有带光标的画面（05-capture）补拍。
3. 模拟器上装的 app 与本地构建相同（可执行文件哈希一致）时不再重装。
4. 预期：每张从约 22 s 降到约 5 s，带光标的约 11 s。

### 2.3 iOS：每个设备 × 语言一台模拟器，并行截

1. 模拟器按「设备 + 语言」各建一台（`Flowie Screenshots iPhone en-US` 等），语言只在创建时设一次，不再每次切换语言后重启。
2. 各组合并行（`--jobs`，默认全部并行），输出加组合前缀。
3. 预期：全量（2 设备 × 2 语言）从约 12–15 分钟降到约最慢一组的时间（3–4 分钟）。

### 2.4 收尾

只做必要测试：macOS、iOS 各全量跑一次确认；`cargo fmt`/`clippy`；更新 `docs/building.md` 中模拟器名称的描述。

## 3. 结果

（执行后填写）

## 4. 不做：无头截图

GPUI 的 `Window::render_to_image()`（`test-support` feature）能离屏渲染最近一帧：单次约 30 ms，与 `screencapture` 除标题栏外逐像素一致。但它仍要一个真实窗口在屏幕上（被完全遮住时 GPUI 停止出帧），不能真正无头，且缺原生标题栏。iOS 的状态栏与键盘是系统 UI，app 内渲染拿不到。
