## .apk 及 .apks 安装

apk 安装工具（需要授权方式）：[InstallerX Revived](https://github.com/wxxsfxyzm/InstallerX-Revived)

## Android 应用商店

[Google Play Store](https://play.google.com/)

[Aurora Store](https://f-droid.org/en/packages/com.aurora.store/)

[F-Droid](https://f-droid.org/)

[联想应用商店](https://3g.lenovomm.com/)

[Obtainium](https://github.com/ImranR98/Obtainium)

## Android 应用卸载

卸载 app 的 adb 命令：

（针对默认主用户(`User 0`)卸载，适用于部分系统app）
```
adb shell pm uninstall --user 0 <应用包名>
```

（针对所有用户卸载）
```
adb shell pm uninstall --user all <应用包名>
```
