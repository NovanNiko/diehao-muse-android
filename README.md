# Muse++

在同一个窗口里切换不同的 AI 账号，和多个助手一起讨论，再把有用的回答存进笔记。

![Muse++ 的 Windows 对话窗口与 Android 首页，使用示例数据](MusePlusPlus-Preview.png)

## 下载 v0.1

[打开 Muse++ 发布页](https://github.com/NovanNiko/diehao-muse-android/releases/latest)

| 平台 | 选择哪个文件 | 如何使用 |
| --- | --- | --- |
| Windows 10 / 11 x64 | [Windows-x64-Setup.exe](https://github.com/NovanNiko/diehao-muse-android/releases/download/v0.1/MusePlusPlus-v0.1-Windows-x64-Setup.exe) | 运行安装程序，从开始菜单打开 Muse++ |
| Windows 便携版 | [Windows-x64.zip](https://github.com/NovanNiko/diehao-muse-android/releases/download/v0.1/MusePlusPlus-v0.1-Windows-x64.zip) | 完整解压，保留同目录的 DLL，再运行 Muse++.exe |
| Android 7.0 及以上 ARM64 | [Android-arm64.apk](https://github.com/NovanNiko/diehao-muse-android/releases/download/v0.1/MusePlusPlus-v0.1-Android-arm64.apk) | 在手机上安装 APK，也可用 [备用 ZIP](https://github.com/NovanNiko/diehao-muse-android/releases/download/v0.1/MusePlusPlus-v0.1-Android-arm64.zip) 解压安装 |

## 第一次使用

1. 选择 **添加 Muse 账号**，或用 **＋** 选择其他平台。只需登录对应平台，无需注册叠号账号。
2. 为账号设置备注和头像，例如「学习助手」和「写作助手」。已添加的平台会出现在列表里。
3. 打开对话即可选择轻量或网页模式。安卓网页顶栏可以切换手机和桌面布局，每个账号分别记忆。Windows 按 **Ctrl + K** 搜索，点消息下方的 **存笔记** 保存回答。

Windows 需要 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。安装程序未做 Windows 代码签名。安卓包使用项目独立签名。请先备份已有数据，勿为处理签名冲突直接卸载旧版。

## 关于本项目

Muse++ 是基于 [Multi-Agent Account Manager 社区版](https://github.com/ldjx7/multi-agent-account-manager/tree/58ac3cf892e4cd50cbb59d258458f449fdb88c24) 的独立定制版本。保留上游 Apache-2.0 许可，重新设计两端界面、应用图标、账号分组和安卓网页工具栏。截图使用示例会话。

双端工程请下载发布附件中的 [MusePlusPlus-v0.1-Source.zip](https://github.com/NovanNiko/diehao-muse-android/releases/download/v0.1/MusePlusPlus-v0.1-Source.zip)。仓库根目录的 app 和 GitHub 自动生成的源码归档保留了早期 Android 工程。
