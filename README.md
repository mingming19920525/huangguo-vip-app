# 黄果短剧 VIP

基于 Flutter 开发的短剧浏览与播放客户端，支持短剧列表筛选、分页加载、剧集详情、在线播放以及本地观看进度保存。

## 功能

- 浏览短剧列表，支持热门/最新排序
- 按已完结或连载中筛选
- 分页加载短剧
- 查看短剧封面、评分、标签、简介和剧集列表
- 在线播放指定剧集
- 快进、快退和拖动播放进度
- 自动保存每集播放进度
- 查看和清除最近观看记录
- 支持深色 Material 3 界面

## 技术栈

- Flutter 3.24.5
- Dart 3.5.4
- `http`：请求短剧接口和详情页
- `video_player`：网络视频播放
- `shared_preferences`：保存观看进度和最近观看信息

## 平台支持

仓库目前包含 Android 和 iOS 工程：

| 平台 | 状态 |
| --- | --- |
| Android | 已配置 |
| iOS | 已配置 |
| Web / macOS / Windows / Linux | 未配置 |

## 环境要求

- Flutter SDK `3.24.5`（推荐使用稳定版）
- Dart SDK `^3.5.4`
- Android：Android Studio、JDK 17 和已配置的 Android SDK
- iOS：macOS、Xcode 和 CocoaPods

## 安装与运行

克隆仓库并进入项目目录：

```bash
git clone https://github.com/wlx219/huangguo-vip-app.git
cd huangguo-vip-app
```

安装依赖：

```bash
flutter pub get
```

运行 Android 应用：

```bash
flutter run
```

运行 iOS 应用：

```bash
flutter run -d ios
```

首次运行 iOS 项目前也可以执行：

```bash
cd ios
pod install
cd ..
flutter run -d ios
```

## 构建

构建 Android APK：

```bash
flutter build apk --release
```

构建 iOS 未签名应用：

```bash
flutter build ios --release --no-codesign
```

iOS 构建产物位于 `build/ios/iphoneos/Runner.app`。安装到真机或发布到 App Store 时，需要使用有效的 Apple 开发者证书完成签名。

## 自动构建

仓库包含 `.github/workflows/build-ios.yml`，在以下情况下会在 macOS 14 上构建 iOS：

- 推送到 `main` 分支
- 在 GitHub Actions 页面手动触发

工作流使用 Flutter 3.24.5，构建未签名的 iOS IPA，并将构建产物上传为 `huangguo-vip-ipa`。

## 数据来源与网络

应用通过以下接口或站点获取短剧内容：

- `https://huangguoai.com`
- `https://ctb09.ir95e08v.cc`

短剧详情从 `https://huangguoai.com/video/{id}/` 页面的 `videoInitialData` JSON 中解析。播放地址来自接口返回的剧集数据。

Android 主 Manifest 已声明 `INTERNET` 权限；iOS 已允许任意网络传输，以适配可能使用 HTTP 或 HTTPS 的封面和播放地址。

外部接口的可用性、内容格式和播放地址均可能变化，因此应用依赖于第三方站点的稳定性。

## 本地存储

应用使用 `SharedPreferences` 保存以下数据：

- 每部短剧、每一集的播放位置
- 最近观看的短剧 ID
- 最近观看的集数
- VIP 状态标识

清除应用数据或卸载应用后，本地播放记录会被删除。

## 项目结构

```text
lib/
└── main.dart              应用入口、页面与数据加载逻辑
android/                   Android 工程配置
ios/                       iOS 工程配置
.github/workflows/         iOS 自动构建工作流
pubspec.yaml               Flutter 依赖与应用版本
analysis_options.yaml      Dart/Flutter lint 配置
```

## 开发检查

格式化代码：

```bash
dart format lib
```

运行静态分析：

```bash
flutter analyze
```

运行测试：

```bash
flutter test
```
