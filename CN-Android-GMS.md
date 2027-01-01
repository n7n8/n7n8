> [!IMPORTANT]
>
> 2019年5月16日，[美国政府将华为列入实体清单](https://www.federalregister.gov/documents/2019/05/21/2019-10616/addition-of-entities-to-the-entity-list)。清单上的企业购买或获取美国技术需要获得许可。[谷歌称其遵守这一命令](https://www.cnbc.com/2019/05/19/google-suspends-some-business-with-huawei-after-trump-blacklist.html)，此后华为新机型无法预装 Google Mobile Services (GMS)。
>
> 华为 Mate 30 系列、P40 系列是首批受影响的机型。

> [!NOTE]
> 
> 大约在 2021 年（荣耀则是大约在 2023 年底），**除华为之外的**国行 Android 手机厂商开始预装 Google Mobile Services (GMS)，并在设置中提供“谷歌基础服务”开关，但是也伴随“谷歌安装器”在 2021 年及之后发布的手机的失效。在 2021 年及之后发布的部分低端手机既不预装 GMS，也难以通过“谷歌安装器”安装 GMS。
>
> 默认情况下，Google Play Store 在中国大陆 Android 系统上是以“空壳”占位，名为 Google Play Services Updater，手动更新后，它将出现在你的桌面上。

### 打开“Google设置”

> [!NOTE]
> 
> 小米、荣耀国行手机隐藏了“Google设置”。

adb命令行

```
adb shell am start -n com.google.android.gms/com.google.android.gms.app.settings.GoogleSettingsIALink
```

Package Name：`com.google.android.gms`

Activity：`com.google.android.gms.app.settings.GoogleSettingsIALink`

Activity启动器推荐：
<https://github.com/sdex/ActivityManager>

### CN-GMS 标签手机（Google Play无法自更新）更新 Google Play 入口

> [!NOTE]
> 
> 小米、vivo、OPPO、荣耀、联想 手机用户也可以到应用商店搜索“Google Play”，但是 OEM 应用商店渠道可能更新不及时。
>
> 中国大陆 Android 旧机首次启动 Google Play Store 时，可能需要更新 Google Play services（[APKMirror](https://www.apkmirror.com/apk/google-inc/google-play-services/) [Uptodown](https://google-play-services.en.uptodown.com/android)），否则可能导致 Google 账号无法登录。

- [APKMirror](https://www.apkmirror.com/apk/google-inc/google-play-store/)
- [Uptodown](https://google-play.en.uptodown.com/android)
- [APKPure](https://apkpure.com/google-play-store-app/com.android.vending/amp)
- [应用宝](https://a.app.qq.com/o/simple.jsp?pkgname=com.android.vending)
- [小米应用商店](https://m.app.mi.com/details?id=com.android.vending)
- [联想应用商店](https://3g.lenovomm.com/redsea/com.android.vending)

### System services 的部分 app 的更新入口

<table>
  <tr>
    <td align="center"><img src="Media/System-Services.jpg" alt="System services" width="100" /></td>
    <td align="center"><img src="Media/System-Webview.jpg" alt="Android System Webview" width="100" /></td>
  </tr>
  <tr>
    <td align="center"><sup>System services</sup></td>
    <td align="center"><sup>Google Webview</sup></td>
  </tr>
</table>

[Google Play services](https://play.google.com/store/apps/details?id=com.google.android.gms)

[Android System WebView](https://play.google.com/store/apps/details?id=com.google.android.webview)

### HyperOS 实现 FCM 推送保活

GitHub 仓库推荐：[FCMGuard-HyperOS](https://github.com/ReedGAOOO/FCMGuard-HyperOS)

### root 条件下去除 CN-GMS 标签

Magisk 模块推荐：[Unlock CN GMS](https://github.com/fei-ke/unlock-cn-gms)

### Google 锁及“恢复出厂设置”

> [!WARNING]
>
> “恢复出厂设置”前，必须退出 OEM 账号、Google 账号！

对于支持 GMS 的中国大陆 Android 手机，“恢复出厂设置”前如果没有退出 Google 账号，“恢复出厂设置”后就无法设置锁屏密码、下载不了第三方软件

如果恢复，需要：
- 想办法重新登陆原来的 Google 账号（可能需要使用 Windows/macOS/Linux 电脑作为代理热点）
- 去 OEM 手机店刷机

---

### 特别感谢

[小米打开谷歌菜单](https://web.vip.miui.com/page/info/mio/mio/detail?app_version=dev.20051&postId=37895838)

[【DP】小米 17 Ultra 国行 HyperOS 4 如何关闭 Google 自动验证电话号码（设置里找不到Google的解决办法）](https://www.uscardforum.com/t/topic/542874)
