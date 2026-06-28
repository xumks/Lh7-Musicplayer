# lh7

一个基于 Android 原生 Java 的音乐播放示例应用。应用界面提供“播放音乐”和“停止音乐”两个按钮，用于控制内置音频资源 `five.mp3` 的播放与停止。

## 截图

![应用主界面](ScreenShot_2026-06-28_115932_537.png)

## 功能特性

- 播放本地 `raw` 目录中的 MP3 音频资源。
- 通过按钮启动音乐播放。
- 通过按钮停止音乐播放，并重新准备 `MediaPlayer` 以便再次播放。
- 在页面销毁时释放播放器资源，减少资源泄漏风险。

## 技术栈

- 语言：Java
- 构建工具：Gradle / Android Gradle Plugin 8.6.0
- Android SDK：compileSdk 34，minSdk 28，targetSdk 34
- UI：Android XML Layout
- 依赖：AndroidX AppCompat、Material Components、Activity、ConstraintLayout

## 项目结构

```text
lh7/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/lh7/MainActivity.java
│       └── res/
│           ├── layout/activity_main.xml
│           ├── raw/five.mp3
│           └── values/
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew
├── gradlew.bat
└── ScreenShot_2026-06-28_115932_537.png
```

## 运行方式

1. 使用 Android Studio 打开项目根目录。
2. 等待 Gradle 同步完成。
3. 连接 Android 设备或启动模拟器。
4. 点击 Android Studio 的 Run 按钮运行 `app` 模块。

## 命令行构建

Windows：

```powershell
.\gradlew.bat assembleDebug
```

macOS / Linux：

```bash
./gradlew assembleDebug
```

构建完成后，Debug APK 通常位于：

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 核心实现

- `MainActivity.java`：创建并管理 `MediaPlayer`，绑定播放与停止按钮事件。
- `activity_main.xml`：定义垂直居中的播放和停止按钮。
- `res/raw/five.mp3`：应用内置音乐资源。
- `AndroidManifest.xml`：声明应用入口 `MainActivity`。

## 说明

该项目适合作为 Android `MediaPlayer` 本地音频播放的入门示例。
