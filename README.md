# RemoteApp

RemoteApp 提供 Windows 双向远控、双栏文件管理，以及基于 Moonlight 的 macOS、Android、iOS 和 TV 原生串流客户端。本仓库公开提供安装包和更新资产，源码及第三方许可随对应交付包提供。

## 下载与部署

进入 Releases，Windows 选择最新正式版本。同页 `SHA256SUMS.txt` 覆盖该页安装 ZIP 与 APK。Android / Android TV 使用 `v0.7.45` 发布页，Apple 和 macOS 原生客户端使用 `v0.7.41` 发布页。

| 使用场景 | 下载文件 |
|---|---|
| Windows 首次部署 | `RemoteApp-<版本>-win-x64-full.zip` |
| Windows 已有安装 | 软件内检查更新，或下载 `win-x64-update.zip` |
| 匹配旧版增量升级 | `win-x64-delta-from-<旧版本>.zip` |
| Android 手机、平板与 Android TV | `RemoteApp-<版本>-Android-TV.zip` |
| iPhone、iPad | `RemoteApp-<版本>-iOS-iPadOS.zip` |
| Apple TV | `RemoteApp-<版本>-Apple-TV.zip` |
| macOS | `RemoteApp-<版本>-macOS.zip` |

Windows 完整包附带运行组件、安装器、源码和部署说明。首次部署解压后阅读 `B_CODEX_PROMPT.md` 与 `DEPLOYMENT_GUIDE.md`，完成 Foundation、VPN、所需驱动和首次配对。APP 自带 .NET 运行时。

原生平台 ZIP 含安装文件、完整修改源码、许可、部署说明和校验值。Android 使用固定签名，支持后续覆盖升级。iOS 和 Apple TV 的 IPA 需要自己的 Mac、Xcode 与 Apple 开发团队签名。macOS 为 arm64 与 x86_64 通用包，当前采用临时签名并需按系统提示批准首次打开。

## 功能与要求

- Windows 提供内嵌串流、控制中心、全屏快捷键、画质与声音规则、HDR、自适应码率和屏幕参数恢复。设备延迟跟随所选线路，串流统计显示 Tailscale 直连 / DERP / 对等中继，Radmin 连接类型当前标记未知。
- Windows 提供双栏文件管理、双向传输、进度、速率及剩余时间。文件数据跟随选择的 Tailscale / Radmin 线路，自动身份验证使用同账号 Tailscale。启用 Radmin 文件传输时双方更新至 0.7.42，并在文件页配置传输防火墙。
- 支持屏幕选择、临时协助、隐私与失联保护、跨线路恢复、PowerShell 命令会话、TCP 映射和共享批注。详细条件与限制见包内 `FEATURE_GAPS.md`。
- Windows 0.7.46 可手动启用停止服务和 APP 退出后的后台恢复，并记录默认串流接口响应耗时、连续失败与健康记录过期状态。已有计划任务在更新后重新启用自动恢复以应用新检查脚本。
- 原生跨平台客户端提供配对、串流与输入。Android 0.7.45 增加 GitHub 自动检查更新、下载校验与系统安装入口，支持隐私黑屏及虚拟屏主屏 / 副屏 / 独占布局，显示设置下次连接生效。电脑端需兼容 Foundation、Zako 驱动和同账号 Tailscale 管理通道。
- 软件内匿名检查、下载更新，支持完整更新与匹配版本的增量更新，无需 GitHub 登录或仓库邀请。

多个物理屏幕独立游戏级同时串流仍需被控端采集后端支持。移动端文件管理、终端、映射、共享批注、临时协助和悬浮控制中心界面，以及无线副屏自动旋转、触控笔压力和多个移动副屏仍待后续开发。Apple 签名要求、硬件条件、支持范围与完整安装步骤以对应发布页和包内文档为准。
