## .apk 及 .apks 安装

apk 安装工具（需要授权方式）：[InstallerX Revived](https://github.com/wxxsfxyzm/InstallerX-Revived)

授权方式列表：

- root（[kernelSU](https://github.com/tiann/kernelSU) [APatch](https://github.com/bmax121/APatch)）
- [Dhizuku](https://github.com/iamr0s/Dhizuku)
- [Shizuku-Next](https://github.com/rushiranpise/Shizuku-Next)

## Android 应用商店

### 下载国际 Android app

[Google Play Store](https://play.google.com/)

[Aurora Store](https://f-droid.org/en/packages/com.aurora.store/) - 匿名访问 Google Play Store 的第三方客户端，适用于没有 gms 的 Android 手机

### 下载开源 app

[F-Droid](https://f-droid.org/)

另外，你也可以在 GitHub 搜索部分开源 app。

### 下载中国大陆 Android app

仅应用商店 app：[酷安](https://www.coolapk.com/)

可用网页+应用商店 app：[腾讯应用宝](https://sj.qq.com/) [联想应用商店](https://3g.lenovomm.com/)

仅网页可用：[小米应用商店](https://m.app.mi.com/)

### 从 GitHub/官网 直接跟踪更新

[Obtainium](https://github.com/ImranR98/Obtainium)

## Android 应用卸载

### 卸载 app 的 adb 命令

（针对默认主用户(`User 0`)卸载，适用于部分系统 app）
```
adb shell pm uninstall --user 0 <应用包名>
```

（针对所有用户卸载）
```
adb shell pm uninstall --user all <应用包名>
```

### app 卸载工具（需要 root/Shizuku 授权）

[Canta](https://github.com/samolego/Canta)
