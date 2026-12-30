# Muse++

在一个窗口里切换 ChatGPT、Gemini 和 Muse 等 AI 账号。你可以让多个助手一起讨论，再把有用的回答存进笔记。

![Muse++ 的 Windows 对话窗口与 Android 首页，使用示例数据](MusePlusPlus-Preview.png)

## 下载 v0.2

[打开 Muse++ 发布页](https://github.com/NovanNiko/diehao-muse-android/releases/latest)

| 平台 | 选择哪个文件 | 如何使用 |
| --- | --- | --- |
| Windows 10 / 11 x64 | [Windows-x64-Setup.exe](https://github.com/NovanNiko/diehao-muse-android/releases/download/v0.2/MusePlusPlus-v0.2-Windows-x64-Setup.exe) | 运行安装程序，从开始菜单打开 Muse++ |
| Windows 便携版 | [Windows-x64.zip](https://github.com/NovanNiko/diehao-muse-android/releases/download/v0.2/MusePlusPlus-v0.2-Windows-x64.zip) | 完整解压，保留同目录的 DLL，再运行 Muse++.exe |
| Android 7.0 及以上 ARM64 | [Android-arm64.apk](https://github.com/NovanNiko/diehao-muse-android/releases/download/v0.2/MusePlusPlus-v0.2-Android-arm64.apk) | 在手机上安装 APK，也可用 [备用 ZIP](https://github.com/NovanNiko/diehao-muse-android/releases/download/v0.2/MusePlusPlus-v0.2-Android-arm64.zip) 解压安装 |

## Windows 多屏工作台

点顶栏的 **多屏工作台**，选择 **2、3、4 或 6 屏**，在同一个窗口并排使用多个网页账号。轻量账号可通过 **转为网页模式** 加入工作台。

- 每格可单独刷新和缩放。选中其他格子正在使用的账号，两格会互换位置。退出后再次打开会恢复布局。
- 登录 Muse 后，顶栏和对应分屏显示剩余额度。窗口可见时约每分钟更新一次，也可点击额度主动刷新。刷新失败时会保留上次读数。
- 需要 AI 操作电脑时，在 **设置 → 电脑控制** 开启功能，再为支持工具调用的 API 成员勾选 **启用控制电脑**。默认关闭，建议保留逐步审批。可在操作中点停止，或在设置中点 **立即停止控制**。

## 修改账号头像

电脑和手机都能点会话列表里的头像，选图后拖动调整位置、缩放预览，再点保存。每个账号独立保存，也可以恢复默认头像。头像只在本机生效，不修改平台官网资料。

![安卓端头像裁剪与预览](MusePlusPlus-v0.2-Avatar.png)

## 用 ChatGPT 和 Gemini 建群

点击 **＋**，选择 **ChatGPT** 或 **Gemini**，填好备注后点 **创建并打开**，在官网登录。网页单聊无需 API Key。

![Windows 建群示例，已选择 ChatGPT 和 Gemini](MusePlusPlus-v0.2-Group.png)

- **Windows** 可以直接勾选已登录的网页账号。网页自动收发仍在试验中，登录或页面适配受限时可以改用 API。
- **安卓** 的网页账号用于单聊。建群时点 **ChatGPT ＋ API** 或 **Gemini ＋ API**，填入对应服务的 API Key，再拉取或填写模型名称。点 **保存并选中** 会返回原群聊，保留群名和已选成员。Windows 也支持这种方式。

API 调用可能单独计费，网页订阅不能代替 API Key。请勿把密钥发到聊天或 GitHub。

## 第一次使用

1. 选择 **添加 Muse 账号**，或用 **＋** 选择其他平台。只需登录对应平台，无需注册叠号账号。
2. 为账号设置备注和头像，例如「学习助手」和「写作助手」。已添加的平台会出现在列表里。
3. 打开对话即可选择轻量或网页模式。安卓网页顶栏可以切换手机和桌面布局，每个账号分别记忆。Windows 按 **Ctrl + K** 搜索，点消息下方的 **存笔记** 保存回答。

Windows 需要 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。安装程序未做 Windows 代码签名，本版未附带代理内核。安卓包使用项目独立签名。请先备份已有数据，勿为处理签名冲突直接卸载旧版。

## 关于本项目

Muse++ 是基于 [Multi-Agent Account Manager 社区版](https://github.com/ldjx7/multi-agent-account-manager/tree/58ac3cf892e4cd50cbb59d258458f449fdb88c24) 的独立定制版本。保留上游 Apache-2.0 许可，重新设计两端界面、应用图标、账号分组和安卓网页工具栏。截图使用示例会话。

双端工程请下载发布附件中的 [MusePlusPlus-v0.2-Source.zip](https://github.com/NovanNiko/diehao-muse-android/releases/download/v0.2/MusePlusPlus-v0.2-Source.zip)。仓库根目录的 app 和 GitHub 自动生成的源码归档保留了早期 Android 工程。
