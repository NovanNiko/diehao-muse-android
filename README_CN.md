# 叠号 · 极简定制版 (Android 工程)

这是一个已集成你刚才定制界面的 Android (Kotlin + WebView) 工程包，支持：
- 只显示已开通聊天，未开通项目收进小 `+` 号
- Muse 虚拟头像自动识别（示例）与手动更换（支持调用系统相册上传图片）
- 极简聊天界面与深浅色切换

> 注：前端页面里使用了 Tailwind CSS / Lucide 图标的 CDN，手机首次加载界面时需要联网；3 张预设虚拟头像已内联为本地 Base64。

## 方式一：GitHub 云端一键打包 APK（推荐，免装 Android Studio）

1. 解压本压缩包，新建一个 GitHub 仓库（可设为 Private），把里面的所有文件上传到仓库根目录（确保 `.github/workflows/build-apk.yml` 也上传）。
2. 进入仓库的 **Actions** 页面，等待 `Build Android APK` 自动运行完成（约 2 分钟）。
3. 在构建结果页底部的 **Artifacts** 下载 `diehao-muse-debug-apk`，解压即可得到 `app-debug.apk`，直接安装到安卓手机。

## 方式二：本地 Android Studio 编译

1. 用 Android Studio 打开本文件夹，等待 Gradle 同步完成。
2. 菜单栏选择 **Build → Build Bundle(s) / APK(s) → Build APK(s)**。
3. 完成后在 `app/build/outputs/apk/debug/app-debug.apk` 获取安装包。
