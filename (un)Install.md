> 对于「高级用户」，自由安装 `.apk` 是在中国大陆能用下去 Android 的必要条件！

## 什么是 `.apks`（及类似格式）？

Android 5.0（Lollipop，API 21，2014 年发布）开始引入 split APKs 机制。但是，这个功能在当时近乎隐形。

在 2018 年，Google 在 Google I/O 大会上正式[推出 Android App Bundle（AAB）发布格式](https://android-developers.googleblog.com/2018/05/google-io-2018-whats-new-in-android.html)，并在 2021 年强制要求[所有 Google Play Store 新上架应用采用 AAB](https://android-developers.googleblog.com/2021/06/the-future-of-android-app-bundles-is.html)。

- `.aab`：由 Android Studio 或 Gradle 构建命令直接编译生成的文件，专门用于上传到 Google Play 等支持 App Bundle 的应用商店。它本身不是安装包，不能安装到 Android 手机。
- `.apks`：通过命令行工具 `bundletool` 从 `.aab` 文件转换生成的安装包文件。可以通过特定的 apk 安装工具或用特定命令安装。（它其实是一个 ZIP 压缩包，里面包含 base.apk + 若干按 ABI、语言、屏幕密度拆分的 split APK，`.apkm`、`.xapk`同理）
- `.apkm`：[APKMirror](https://www.apkmirror.com/) 自创的安装包打包格式。可以通过特定的 apk 安装工具安装。
- `.xapk`：[APKPure](https://apkpure.com/) 自创的安装包打包格式。可以通过特定的 apk 安装工具安装。

## APKMirror 的 apk 这么多，该怎么选择？

> [!NOTE]
> 大部分情况：Android 版本要求符合 → 架构选 `arm64-v8a`（拿不准就选 `universal`）→ DPI 可以选 `nodpi`、`xxhdpi`。如果想省事，最好选`.apk`

### 文件格式

- APK - 传统的单一安装包，下载后用手机自带的文件管理直接点击就能安装
- BUNDLE (`.apkm`) - APKMirror 自创的安装包打包格式。可以通过特定的 apk 安装工具安装，但安装门槛较高。安装方法见「.apk 及 .apks 安装」一节

### CPU 架构

- universal：通用安装包，可能包含
    - `arm64-v8a`、`armeabi-v7a`、`x86_64`、`x86`
    - `arm64-v8a`、`armeabi-v7a`
    - `arm64-v8a`、`x86_64`
- `arm64-v8a` - 2016 年至今的绝大多数智能手机和平板使用
- `armeabi-v7a` - 较老的 32 位 Android 手机、部分老旧智能电视盒使用
- `x86_64` - 电脑上的部分 Android 模拟器使用
- `x86`

极为罕见或已淘汰：
- `armeabi`
- `mips64`
- `mips`

### 屏幕密度：DPI

| 密度限定符 | 屏幕密度 | 说明 |
| --- | --- | --- |
| `nodpi` | — | 包含自适应资源，匹配任何分辨率的屏幕 |
| `ldpi` | 120 dpi | 早期低端小屏手机（如 240×320） |
| `mdpi` | 160 dpi | 早期中低端手机（如 320×480） |
| `hdpi` | 240 dpi | 480P 分辨率屏幕（如 480×800） |
| `xhdpi` | 320 dpi | 720P 分辨率屏幕（如 720×1280） |
| `xxhdpi` | 480 dpi | 1080P 主流屏幕（如 1080×1920、1080×2400） |
| `xxxhdpi` | 640&nbsp;dpi | 2K / 4K 高分屏（如 1440×2560、1440×3200） |
| `tvdpi` | 213 dpi | 部分 Android 电视的屏幕密度 |

### 系统版本要求

确保表格里标注的最低 Android 版本小于或等于你手机当前的 Android 版本。

非华为手机用户可通过 “设置” > “关于手机” 或类似方法查看 Android 版本；HarmonyOS 2/3/4 用户可以通过 adb 命令`adb shell getprop ro.build.version.release`查看 Android 版本

| EMUI | Android |
| --- | --- |
| 8 | 8 |
| 9 | 9 |
| 10-11 | 10 |

| HarmonyOS | Android |
| --- | --- |
| 2.0 | 9 / 10 / 11 |
| 3.0 | 9 / 10 / 11 / 12 |
| 4.0 | 10 / 11 / 12 |
| 4.2 | 11 / 12 |
| 4.3 | 12 |

| HarmonyOS<br>（卓易通） | Android | Huawei<br>Webview |
| --- | --- | --- |
| 5 | 12 | 114 |
| 6 | 12 | 114 |
| 7 | 16 | 114-144？ |

## `.apk` 及 `.apks` 安装

> 在 HyperOS 上更新或安装系统应用时，系统[要求“安装者”必须也是系统应用](https://wxxsfxyzm.github.io/InstallerX-Revived-Website/zh/guide/quick-start.html)，导致应用包管理组件（`com.miui.packageinstaller`）不能直接更新系统应用

### apk 安装工具（需要授权方式）

<img src="https://wxxsfxyzm.github.io/InstallerX-Revived-Website/ic_launcher.svg" alt="InstallerX Revived" width="16" /> [InstallerX Revived](https://github.com/wxxsfxyzm/InstallerX-Revived)

授权方式列表：

- `#` root
  - <img src="https://kernelsu.org/logo.png" alt="kernelSU" width="16"> [kernelSU](https://github.com/tiann/kernelSU)
  - <img src="https://raw.githubusercontent.com/bmax121/APatch/main/app/src/main/ic_launcher-playstore.png" width="16" alt="APatch"> [APatch](https://github.com/bmax121/APatch)
- 设备所有者 - 仅推荐用于新手机；必须清理账户与多用户环境才能启动（包括 OEM 账号、Google 账号）
  - <img src="https://f-droid.org/repo/com.rosan.dhizuku/en-US/icon_elGvSe86v9ZNdprhDDNwsfc4Eeh2p1ZfcH1As09GGmE=.png" alt="Dhizuku" width="16" /> [Dhizuku](https://github.com/iamr0s/Dhizuku)
- `$` shell（[参见](./Shizuku-fork.md)）
  - 💻 PC adb
  - <img src="/Media/Shizuku-Next.png" alt="Shizuku-Next" width="16" /> [Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next)

> [!IMPORTANT]
>
> 🛑 [RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)已经停更，且[在Android 17+出现兼容问题](https://github.com/bugragungoz/shizuqu/blob/main/docs/ANDROID17.md)，需要及时切换至 Fork 版！！！参见 [Shizuku-Configuration](./Shizuku-fork.md)

### ColorOS 应用安装器替换为原生

Cross Profile Test App
- [欧加真ROM下载站](https://yun.daxiaamu.com/files/%E5%B8%B8%E7%94%A8APP/CrossProfileTestApp/)
- [Android 开源项目](https://source.android.com/docs/compatibility/cts/downloads)

### 安装 `.apk` 的 adb 命令

安装单个 `.apk` 文件
```
adb install 路径/应用名.apk
```

### 安装 `.apks` 的命令

`adb`，需要解压文件
```
adb install-multiple base.apk split_config.arm64_v8a.apk split_config.zh_CN.apk split_config.xxhdpi.apk ...
```

`bundletool`，需要 adb 在 PATH 中，或加 `--adb=/path/to/adb`
```
bundletool install-apks --apks=/path/to/app.apks
```

## Android 应用商店

### 下载国际 Android app

<img src="/Media/google-play.svg" alt="Google Play" width="16" /> [Google Play Store](https://play.google.com/) - 大多数 Android 设备的默认应用商店
   
   手动更新入口：
   - [APKMirror](https://www.apkmirror.com/apk/google-inc/google-play-store/)
   - [Uptodown](https://google-play.en.uptodown.com/android)
   - [APKPure](https://apkpure.com/google-play-store-app/com.android.vending/amp)<br>
   - [应用宝](https://a.app.qq.com/o/simple.jsp?pkgname=com.android.vending)
   - [小米应用商店](https://m.app.mi.com/details?id=com.android.vending)
   - [联想应用商店](https://3g.lenovomm.com/redsea/com.android.vending)

> [!NOTE]
> 在预装 gms 的中国大陆 Android 手机，Google Play Store 在系统上是以“空壳”占位，名为 Google Play Services Updater，手动更新后，它将出现在你的桌面上。
>
> 中国大陆 Android 旧机首次启动 Google Play Store 时，可能需要更新 Google Play services（[APKMirror](https://www.apkmirror.com/apk/google-inc/google-play-services/) [Uptodown](https://google-play-services.en.uptodown.com/android)），否则可能导致 Google 账号无法登录。更多内容，可参考 [CN-Android-GMS](/CN-Android-GMS.md)

#### 如果你的手机没有 Google 移动服务

- <img src="/Media/GBox.webp" alt="GBox" width="16" /> [GBox](https://gboxlab.com/) - 能让没有 gms 的 Android 手机运行 Google Play 及各类谷歌系应用的沙盒虚拟化工具。
- <img src="/Media/MicroG.png" alt="MicroG" width="16" /> [MicroG](https://github.com/microg/GmsCore) - 一个免费且开源的 Google 移动服务替代框架。可与 Aurora Store 搭配使用。
- <img src="/Media/favicon.svg" alt="Aurora Store" width="16" /> [Aurora Store](https://f-droid.org/en/packages/com.aurora.store/) - 匿名访问 Google Play Store 的第三方客户端，适用于没有 gms 的 Android 手机。

### 下载开源 app

<img src="/Media/F-Droid_Logo.svg" alt="F-Droid" width="16" /> [F-Droid](https://f-droid.org/)

另外，你也可以在 GitHub 搜索部分开源 app。

### 下载中国大陆 Android app

> 国行 Android 手机用户请忽略这一节。（本节写给 Pixel / 类原生刷机等设备）

| 渠道 | 网页 | 应用商店 App |
| --- | --- | --- |
| <img src="/Media/coolapk.png" alt="酷安" width="16" /> 酷安 | 不可用❎ | [可用✅](https://www.coolapk.com/) |
| <img src="/Media/oppo-market.png" alt="OPPO软件商店" width="16" /> OPPO软件商店 | 不可用❎ | [可用✅](https://www.oppomobile.com/m/store.html) |
| <img src="/Media/HONOR-Appmarket.png" alt="荣耀应用市场" width="16" /> 荣耀应用市场 | 不可用❎ | [可用✅](https://www.honor.com/cn/tech/honor-app-market/) |
| <img src="/Media/v-appstore.webp" alt="vivo应用商店" width="16" /> vivo应用商店 | 不可用❎ | [可用✅](https://detail-browser.vivo.com.cn/v115/index.html?appId=51699) |
| <img src="/Media/sjqq.svg" alt="腾讯应用宝" width="16" /> 腾讯应用宝 | [可用✅](https://sj.qq.com/) | 可用✅ |
| <img src="/Media/lestore.png" alt="联想应用商店" width="16" /> 联想应用商店 | [可用✅](https://3g.lenovomm.com/) | 可用✅ |
| <img src="/Media/mi-getapps.png" alt="小米应用商店" width="16" /> 小米应用商店 | [可用✅](https://m.app.mi.com/) | 不可用❎ |

### 从 GitHub/官网 直接跟踪更新

<img src="/Media/Obtainium.png" alt="Obtainium" width="16" /> [Obtainium](https://github.com/ImranR98/Obtainium) - 支持 GitHub、GitLab、F-Droid、IzzyOnDroid、APKPure 以及直接的 APK 网页链接等 40 多种来源。

## Android 应用卸载

### app 冻结/卸载工具（需要 root/Shizuku 授权）

<img src="/Media/hail.png" alt="Hail" width="16" /> [Hail 雹](https://github.com/aistra0528/Hail) - Disable / Hide / Suspend / Uninstall Android apps without root.

<img src="https://raw.githubusercontent.com/samolego/Canta/master/androidApp/src/main/res/mipmap-xxxhdpi/ic_launcher.png" alt="Canta" width="16" /> [Canta](https://github.com/samolego/Canta)

### 卸载 app 的 adb 命令

针对默认主用户(`user 0`)卸载，适用于部分系统 app
```
adb shell pm uninstall --user 0 <应用包名>
```

禁用部分系统 app（针对默认主用户(`user 0`)）
```
adb shell pm suspend --user 0 <应用包名>
```

恢复部分系统 app
```
adb shell cmd package install-existing <应用包名>
```
