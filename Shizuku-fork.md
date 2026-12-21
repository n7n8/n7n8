## 🛑🛑🛑Shizuku 迁移指南🛑🛑🛑

[RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)已经停更，且[在Android 17+出现兼容问题](https://github.com/bugragungoz/shizuqu/blob/main/docs/ANDROID17.md)！！！

建议使用以下分支项目↓

- [rushiranpise/Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next)
- [thejaustin/ShizukuPlus](https://github.com/thejaustin/ShizukuPlus)
- [roro2239/Stellar](https://github.com/roro2239/Stellar)

可以在[awesome-shizuku](https://github.com/timschneeb/awesome-shizuku/blob/master/README_cn.md)获取更多信息

## adb 通用操作步骤

### 什么是 `adb`？

Android 调试桥 (`adb`) 是一个通用命令行工具，其允许您与模拟器实例或连接的 Android 设备进行通信。它可为各种设备操作提供便利，如安装和调试应用，并提供对 Unix shell（可用来在模拟器或连接的设备上运行各种命令）的访问。

更多信息请查看 Android Developer（[全球站](https://developer.android.com/studio/command-line/adb) [CN站](https://developer.android.google.cn/studio/command-line/adb)）。

### 安装 `adb`

> Windows 终端中使用 `adb` 连接 Android 10 及以下设备时，通常需要手动安装 ADB 驱动。[（以前的）通用驱动下载网址](https://adb.clockworkmod.com/)

1. 下载由 Google 提供的“SDK 平台工具”并解压至任意文件夹

   * [Windows](https://dl.google.com/android/repository/platform-tools-latest-windows.zip)
   * [Linux](https://dl.google.com/android/repository/platform-tools-latest-linux.zip)
   * [Mac](https://dl.google.com/android/repository/platform-tools-latest-darwin.zip)
  
2. 打开文件夹，右键选择

   * Windows 11：在终端中打开（**无需按住 Shift 键即可显示**）
   * Windows 10：在此处打开 PowerShell 窗口（**需要按住 Shift 才会显示该选项**）
   * Windows 7：在此处打开命令行窗口（**需要按住 Shift 才会显示该选项**）
   * Mac 或 Linux：打开 Terminal（终端）

3. 输入 `adb` 如果可以看到一长串内容而不是提示找不到 adb 则表示成功

> [!NOTE]
> 1. 请不要关闭该窗口，后面提到的“终端”都是指此窗口（如果关闭请重新进行第 2 步）。
> 2. 如果使用 PowerShell 或是 Linux 及 Mac，所有 `adb` 都要替换成 `./adb`。

### 设置 `adb`

要使用 `adb`，你首先需要在 Android 设备上打开 USB 调试功能，通常需要经过以下步骤：

1. 打开系统设置，进入“关于”
2. 连续 7 次点击 "Build number" 后看到类似 "You are a developer" 的提示
3. 此时你应该可以在设置中找到“开发者选项”，进入后开启“USB 调试”
4. 连接设备到电脑，在终端中输入 `adb devices`
5. 此时设备上会出现“是否允许调试”的对话框，勾选“总是允许”后确认
6. 再次在终端中输入 `adb devices`，如无问题将会看到类似如下内容
   ```
   List of devices attached
   XXX      device
   ```

> [!NOTE]
> 不同设备开启“开发者选项”的步骤可能有所不同，请自己搜索。

## 开启“无线调试”操作步骤

> 以“本地回环调试、首次启动服务”为例

> [!NOTE]
> 通过无线调试启动适用于 Android 11 或以上版本。这种启动方式无需连接电脑。由于系统限制，每次重新启动后都需要再次进行启动步骤。
> 
> 需要开启 WLAN；对于需要调试权限的 App，建议开启通知权限

1. 打开系统设置，进入“关于”
2. 连续 7 次点击 "Build number" 后看到类似 "You are a developer" 的提示
3. 此时你应该可以在设置中找到“开发者选项”，进入后开启“USB 调试”、“无线调试”
4. 打开需要调试权限的 App，点击“搜索配对服务”
5. 在“开发者选项”-“无线调试”页面点击“使用配对码配对设备”，记下屏幕上显示的配对码和端口
6. 在需要调试权限的 App 的通知或小窗界面中，输入配对码完成配对
7. 返回需要调试权限的 App，启动服务

> [!NOTE]
> 首次配对成功后，因为某种原因（重启手机或手动停止服务），后续出现服务停止，只需确保已开启“无线调试”（对于部分 App 还需开启 WLAN），直接在 App 内点击“启动”即可。

教程来源：[Shizuku 用户手册](https://shizuku.rikka.app/zh-hans/guide/setup)

## Shizuku/adb 额外操作步骤

### 所有设备

#### 一直显示“正在搜索配对服务”

保证 Shizuku 可以在后台运行。

#### Shizuku 随机停止

不要关闭“USB 调试”及“开发者选项”。

在“开发者选项”中将 USB 使用模式改为“仅充电”。

在 Android 8 上的选项是“选择 USB 配置”-“仅充电”。

在 Android 9 及以上版本上选项是“默认 USB 配置”-“不进行数据传输”。

（Android 11+）启用“停用 adb 授权超时功能”选项。

### MIUI 8-14、HyperOS

#### adb 权限受限

<details>
  <summary>📱 点击查看 MIUI USB 设置截图（英文 / 中文）</summary>
  <br>
  <img src="Media/MIUI.jpg" alt="USB" width="350" />
  <img src="Media/MIUI-zh.jpg" alt="USB" width="350" />
</details>

在“开发者选项”中开启「USB调试（安全设置）」与「USB安装」。

> [!NOTE]
> 系统强制要求[设备联网并登录小米账号](https://web.vip.miui.com/page/info/mio/mio/detail?postId=11861586)（国行后续版本中增加了需插入 SIM 卡的校验机制）

#### “输入配对码”后没有输入框或立刻提示失败

在系统设置的“通知管理”-“通知显示设置”将通知样式切换为「原生样式」。

### ColorOS 15-

#### adb 权限受限

在“开发者选项”中关闭「权限监控」。

### ColorOS 16+

#### adb 权限受限

> [!IMPORTANT]
> OPPO 把开发者选项里的[“禁止权限监控”改名并隐藏了](https://bbs.oneplus.com/thread/2146095767897505795)，现在叫“禁用系统优化”（Disable system optimization），中文界面下不显示。

具体步骤：

<details>
  <summary>📱 点击查看 ColorOS adb 设置截图</summary>
  <br>
  <img src="Media/ColorOS 16 Language.jpg" alt="Language" width="360" />
  <img src="Media/ColorOS 16.jpg" alt="Disable system optimization" width="360" />
</details>

1. 切换系统语言为English；
2. 在“Developer options”中开启“Disable system optimization“（开启后部分系统界面会回退到原生安卓样式）。

### EMUI、HarmonyOS 2-4

> [!IMPORTANT]
> HarmonyOS 2-4 无法使用无线调试功能，只能通过电脑 adb 启动 Shizuku

在“开发者选项”中开启「“仅充电”模式下允许 ADB 调试选项」。
