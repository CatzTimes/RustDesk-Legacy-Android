# RustDesk — Android 5.1 / 6.0 Shizuku 操控支持版

> 独立维护分支 · Independently maintained fork, based on [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) `1.5.4` (AGPL-3.0)

[中文](#中文说明) · [English](#english)

---

## 中文说明

### 这是什么

官方 RustDesk 最低支持 **Android 7**。在 Android 5.1 / 6.0（API 22/23）上，被控端只能共享屏幕、无法被远程操控——官方实现依赖的无障碍手势 API（`dispatchGesture`）在这些系统上不存在，且上游不愿为 Android < 7 承担风险与评审成本——本分支作者的 [PR #16391](https://github.com/rustdesk/rustdesk/pull/16391) 已于 2026-09-29 被关闭、未合并。

本仓库基于官方 `1.5.4` 源码，为 **Android 5.1 / 6.0** 补齐了被控端操控：通过 [Shizuku](https://github.com/RikkaApps/Shizuku)（免 root，adb 激活）以 shell 权限注入远程指针与按键事件。

> ⚠️ 本仓库为独立维护分支，**不向上游提交 PR**，也**不跟随官方 nightly/每日构建**；仅当官方发布正式版本时，从对应 release tag 合并更新（见[更新策略](#更新策略)）。

### 功能

- **远程指针**：点击、拖动、右键（长按）、滚轮、中键（单击 = HOME、按住 = 最近任务）、BACK
- **远程按键**：Backspace、方向键、Enter、F 键等（经 Shizuku 注入，**不依赖无障碍**）
- **远程打字**（字母/中文）：走系统无障碍——Android 的限制：免 root 下无障碍是唯一能提交任意文本的通道（中文没有键码）
- 屏幕采集、剪贴板同步与官方版本一致

### 设备要求与 Shizuku 下载

| 系统 | Shizuku 版本 | 下载 |
|---|---|---|
| Android 5.1（API 22） | **v3.6.1** | [shizuku-3.6.1.apk（3.05 MB）](https://github.com/RikkaApps/Shizuku/releases/download/v3.6.1/shizuku-3.6.1.r341.009208f-release.apk) |
| Android 6.0（API 23） | **v13.2.1**（v3.6.1 与 v4~v12 亦可） | [shizuku-v13.2.1.apk（3.4 MB）](https://github.com/RikkaApps/Shizuku/releases/download/v13.2.1/shizuku-v13.2.1.r958.5f9516b-release.apk) |

本分支的客户端与上表全部版本（v3.6.1 → v13.2.1）的 Shizuku 服务端兼容（已逐一核对服务端源码）。

### 快速上手

1. 安装对应版本的 Shizuku，电脑连接手机后执行激活：

   ```bash
   adb shell sh /sdcard/Android/data/moe.shizuku.privileged.api/files/start.sh
   ```

2. 安装本仓库 [Releases](https://github.com/CatzTimes/RustDesk-Legacy-Android/releases) 中的 APK：`armv7` 对应 32 位手机，`arm64` 对应 64 位手机。
3. 打开 RustDesk → 首次使用会弹出 Shizuku 授权框 → **允许**。
4. 系统设置中开启 RustDesk 无障碍服务（**只影响打字**；指针与按键不依赖它）。
5. 从任意设备连接即可操控。

### APK 获取

- [Releases](https://github.com/CatzTimes/RustDesk-Legacy-Android/releases)：随官方正式版本更新。当前发布 `v1.5.4-shizuku.1`，基于官方 `1.5.4`（历史发布：`v1.5.0-shizuku.1`、`v1.5.1-shizuku.1`、`v1.5.3-shizuku.1`）。
- [Actions](https://github.com/CatzTimes/RustDesk-Legacy-Android/actions/workflows/build-android-apk.yml)：可手动触发构建（armv7 + arm64）。
- 签名：本仓库 APK 使用固定的发布密钥签名，与官方版签名不同——从官方版切换仍需**卸载重装**（会清除应用内配置）。
- 覆盖升级：已发布的四个版本（`v1.5.0` / `v1.5.1` / `v1.5.3` / `v1.5.4-shizuku.1`）已于 2026-12-09 统一用该密钥重新签名（只换签名，APK 内容不变），各版本与各架构（armv7 / arm64）签名一致，可直接**覆盖安装**升级并保留应用内配置；此后发布的新版本沿用同一密钥。
- 例外：2026-12-09 之前下载安装的旧包仍是 CI 临时 debug 签名（各版本、各架构互不相同），升级到重新签名后的包需**卸载一次**（会清除应用内配置）。

### 更新策略

- **不**跟随官方 nightly / 每日构建。
- 官方发布正式版本（如 `1.5.4`、未来的 `1.5.x`）时，从对应 release tag 合并到本分支并发布新包。

### 已知限制

- 中文 / IME 组合输入无法从电脑端直接发送：rustdesk 桌面控制端只转发原始按键，属上游行为（所有受控平台如此）。替代方案：复制文字后在远程会话中 **Ctrl+V**（需开启剪贴板同步）。
- 不开启无障碍时，打字不可用（指针与按键不受影响）。
- Shizuku v11 及以上：在 Shizuku manager 里给 RustDesk 打勾**不会**授权本分支——manager 的授权只对已 attach 的客户端生效，而本分支客户端从不 attach。请走第 3 步的**系统运行时权限弹窗**（Android 6）或旧版授权页（Android 5.1）。
- Android 5.1：Shizuku 服务端重启导致 token 失效时会自动重新弹授权框；没有弹出时重新打开 RustDesk 即可。
- 官方 1.5.4 起，Shizuku 已授权期间本应用会把「键盘/鼠标权限」报告为开启（应用内开关显示为开启）；关闭该开关只会暂时关闭远程输入——开关仍显示为开启，且 Shizuku 下一次授权状态变化或服务重启时会自动写回开启。

---

## English

### What this is

Official RustDesk supports Android 7+. On Android 5.1/6.0 (API 22/23) a controlled device can share its screen but cannot be remote-controlled: the only injection path upstream implements (`AccessibilityService#dispatchGesture`) does not exist on those versions, and upstream declined to take on the risk and review cost of Android < 7 support — this fork's own [PR #16391](https://github.com/rustdesk/rustdesk/pull/16391) was closed unmerged on 2026-09-29.

This fork adds the missing control on top of the official `1.5.4` source: remote pointer and key-code events are injected as the shell user through [Shizuku](https://github.com/RikkaApps/Shizuku) (no root, adb-activated). Keyboard *text* still goes through the accessibility text path — the only non-root way to commit arbitrary text (CJK has no key codes).

> This fork does **not** submit PRs upstream and does **not** track nightly builds; it is only updated by merging official **release tags**.

### Requirements & Shizuku downloads

| Android | Shizuku | Download |
|---|---|---|
| 5.1 (API 22) | **v3.6.1** | [shizuku-3.6.1.apk (3.05 MB)](https://github.com/RikkaApps/Shizuku/releases/download/v3.6.1/shizuku-3.6.1.r341.009208f-release.apk) |
| 6.0 (API 23) | **v13.2.1** (v3.6.1 and v4~v12 also work) | [shizuku-v13.2.1.apk (3.4 MB)](https://github.com/RikkaApps/Shizuku/releases/download/v13.2.1/shizuku-v13.2.1.r958.5f9516b-release.apk) |

The client in this fork is wire-compatible with every server version above (verified against the server sources).

### Quick start

1. Install the matching Shizuku APK and activate it:

   ```bash
   adb shell sh /sdcard/Android/data/moe.shizuku.privileged.api/files/start.sh
   ```

2. Install an APK from [Releases](https://github.com/CatzTimes/RustDesk-Legacy-Android/releases): `armv7` for 32-bit phones, `arm64` for 64-bit phones.
3. Open RustDesk → allow the Shizuku authorization prompt.
4. Enable the RustDesk accessibility service (only needed for typing).
5. Connect from any client.

### Known limitations

- IME-composed text (e.g. Chinese) is not transmitted by the desktop controller (raw keys only) — upstream behavior on all platforms. Workaround: copy the text and **Ctrl+V** in the remote session.
- Typing requires the accessibility toggle; pointer and control keys work without it.
- Shizuku v11+: toggling RustDesk inside the Shizuku manager does **not** authorize this fork — the manager's grant only applies to attached clients and this client never attaches. Use the system runtime-permission prompt (Android 6) or the legacy authorization activity (Android 5.1) from step 3.
- Android 5.1: a stale token after a Shizuku server restart re-prompts automatically; if no prompt appears, reopen RustDesk.
- Since official 1.5.4, while the Shizuku backend is authorized the app reports keyboard/mouse permission as enabled (the in-app toggle shows on); turning that toggle off only disables remote input until the next Shizuku authorization change or service restart, which writes it back on, and the toggle keeps showing on.

### APK & signing

- APKs are signed with a fixed release key, different from the official RustDesk signature — switching from the official app still requires an **uninstall + reinstall** (in-app config is lost).
- All four published releases (`v1.5.0` / `v1.5.1` / `v1.5.3` / `v1.5.4-shizuku.1`) were re-signed with that key on 2026-12-09 (signature only — the APK content is unchanged), so every version and both architectures (`armv7` / `arm64`) share one signature and you can **upgrade in place**, keeping the in-app config; later releases use the same key.
- Exception: a build downloaded before 2026-12-09 still carries an ephemeral CI debug signature (different for every build and architecture), so moving to a re-signed package needs **one uninstall** (in-app config is lost).

### Credits

Based on [RustDesk](https://github.com/rustdesk/rustdesk) (AGPL-3.0). Injection backend built on [Shizuku](https://github.com/RikkaApps/Shizuku) by RikkaApps.
