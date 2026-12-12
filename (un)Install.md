## .apk 及 .apks 安装

apk 安装工具（需要授权方式）：[InstallerX Revived](https://github.com/wxxsfxyzm/InstallerX-Revived)

## Android 应用商店

### 下载国际商业 app

[Google Play Store](https://play.google.com/)

[Aurora Store](https://f-droid.org/en/packages/com.aurora.store/)

### 下载国际开源 app

[F-Droid](https://f-droid.org/)

### 下载中国大陆 Android app

[腾讯应用宝](https://sj.qq.com/) [联想应用商店](https://3g.lenovomm.com/)

### 从 GitHub/官网 直接跟踪更新

[Obtainium](https://github.com/ImranR98/Obtainium)

## Android 应用卸载

卸载 app 的 adb 命令：

（针对默认主用户(`User 0`)卸载，适用于部分系统 app）
```
adb shell pm uninstall --user 0 <应用包名>
```

（针对所有用户卸载）
```
adb shell pm uninstall --user all <应用包名>
```
