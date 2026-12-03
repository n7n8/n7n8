## 🛑🛑🛑Shizuku 迁移指南🛑🛑🛑

[RikkaApps/Shizuku](https://github.com/RikkaApps/Shizuku)已经停更，且[在Android 17+出现兼容问题](https://github.com/bugragungoz/shizuqu/blob/main/docs/ANDROID17.md)！！！

建议使用以下分支项目↓

- [rushiranpise/Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next)
- [thejaustin/ShizukuPlus](https://github.com/thejaustin/ShizukuPlus)
- [roro2239/Stellar](https://github.com/roro2239/Stellar)

可以在[awesome-shizuku](https://github.com/timschneeb/awesome-shizuku/blob/master/README_cn.md)获取更多信息

## Shizuku/adb 通用操作步骤

[Shizuku/adb 教程](https://shizuku.rikka.app/zh-hans/guide/setup)

## Shizuku/adb 额外操作步骤

### 所有设备

保证 Shizuku 可以在后台运行。

不要关闭“USB 调试”及“开发者选项”。

在“开发者选项”中将 USB 使用模式改为“仅充电”。

在 Android 8 上的选项是“选择 USB 配置”-“仅充电”。

在 Android 9 及以上版本上选项是“默认 USB 配置”-“不进行数据传输”。

（Android 11+）启用“停用 adb 授权超时功能”选项。

### MIUI 8-14、HyperOS

在“开发者选项”中开启「USB调试（安全设置）」与「USB安装」。

注：系统强制要求[设备联网并登录小米账号](https://web.vip.miui.com/page/info/mio/mio/detail?postId=11861586)（后续版本中增加了需插入 SIM 卡的校验机制）

在系统设置的“通知管理”-“通知显示设置”将通知样式切换为「原生样式」。

### ColorOS 15-

在“开发者选项”中关闭「权限监控」。

### ColorOS 16+

OPPO 把开发者选项里的[“禁止权限监控”改名并隐藏了](https://bbs.oneplus.com/thread/2146095767897505795)，现在叫“禁用系统优化”（Disable system optimization），中文界面下不显示。

具体步骤：

1. 切换系统语言为English；
2. 在“Developer options”中开启“Disable system optimization“（开启后部分系统界面会回退到原生安卓样式）。

### EMUI、HarmonyOS 2-4

注：HarmonyOS 2-4 无法使用无线调试功能，只能通过电脑 adb 启动 Shizuku

在“开发者选项”中开启「“仅充电”模式下允许 ADB 调试选项」。
