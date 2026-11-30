# 测试日志

## 2026-11-29：本地启动与模拟器排查

### 测试目的与环境

协助项目作者测试 App 的界面和基本效果。

- Xcode：16.2（Build 16C5032a，通过本机命令确认）。
- 组件页面显示 iOS 18.3.1 Simulator；设备管理窗口中存在 iPhone 16，用户也能单独打开 iPhone SE 模拟器。各设备的运行时版本未逐一确认。
- 项目最低 iOS 版本：26.5。

### 问题一：开发者签名错误

首次尝试运行时，Xcode 显示：

```text
No Accounts: Add a new account in Accounts settings.
No signing certificate "Mac Development" found
```

报错指定 Team ID 为 `883WYB5Y97`。检查项目配置，确认项目预设了该开发团队，而本机 Xcode 未配置对应账号、签名证书和私钥。

讨论了使用自己的开发团队进行本地签名，以及改用 iPhone 模拟器测试的方式。本次未修改签名配置，也未验证签名问题已解决。

### 问题二：无法选择具体的 iPhone 模拟器

切换运行设备时，菜单只有通用的 `Any iOS Simulator Device (arm64, x86_64)`，没有可选的具体 iPhone。在设备管理窗口双击 iPhone 16 只会进入重命名；单独打开 Simulator 后也看不到此 App。

检查 `BDReminder.xcodeproj/project.pbxproj` 发现，App、单元测试和 UI 测试 Target 的 Debug / Release 配置，共六处均设置为：

```text
IPHONEOS_DEPLOYMENT_TARGET = 26.5;
```

App 的 Debug 配置位于该文件第 411 行（行号可能随后续修改变化）。也可在 Xcode 的 **TARGETS → BDReminder → Build Settings → iOS Deployment Target** 中查看。

项目最低版本高于截图所示的 iOS 18.3.1 模拟器版本，该模拟器不满足运行要求。`Any iOS Simulator Device` 是通用编译目标，不能用于启动 App；单独打开 Simulator 也不会自动编译或安装项目。

### 当前结果与后续事项

**尚未成功编译、安装或启动 App，未进行功能测试。**

后续可使用支持项目要求的 Xcode 和 iOS 26.5 或更高版本的模拟器，选择具体设备后按 **⌘R** 运行。若需适配 iOS 18，必须检查代码使用的系统 API，并完成兼容性修改与验证；仅降低最低版本不保证能编译或正常运行。

本次仅记录排查结果，未修改最低系统版本、业务代码或签名配置。
