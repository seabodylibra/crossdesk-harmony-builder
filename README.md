# CrossDesk HarmonyOS Mobile Auto-Builder

自动追踪上游 [`kunkundi/crossdesk`](https://github.com/kunkundi/crossdesk) 的最新 Release，自动在 GitHub Actions 中构建鸿蒙手机/平板控制端（`--mobile --release`，`arm64-v8a`，兼容 API 20+）的未签名 HAP，并发布到本仓库的 [Releases](../../releases)。

- **自动触发**：每 6 小时自动检查上游最新 Release，有新版本时自动编译并发布。
- **手动触发**：可在 Actions 页面手动运行 `Auto Build CrossDesk HarmonyOS Mobile`，默认拉取最新正式 Release，也可填入 `dev` 编译最新开发分支。
- **产物说明**：产出为 `entry-default-unsigned.hap`（未签名安装包），需在鸿蒙设备本机签名或使用 DevEco Studio 签名后安装。
