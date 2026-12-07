> [!IMPORTANT]
>
> 2019年5月16日，[美国政府将华为列入实体清单](https://www.federalregister.gov/documents/2019/05/21/2019-10616/addition-of-entities-to-the-entity-list)。清单上的企业购买或获取美国技术需要获得许可。[谷歌称其遵守这一命令](https://www.cnbc.com/2019/05/19/google-suspends-some-business-with-huawei-after-trump-blacklist.html)，此后华为新机型无法预装 Google Mobile Services (GMS)。
>
> 华为 Mate 30 系列、P40 系列是首批受影响的机型。

### 打开“Google设置”（小米、荣耀国行手机可能有麻烦）

adb命令行

```
adb shell am start -n com.google.android.gms/com.google.android.gms.app.settings.GoogleSettingsIALink
```

Package Name：`com.google.android.gms`

Activity：`com.google.android.gms.app.settings.GoogleSettingsIALink`

Activity启动器推荐：
<https://github.com/sdex/ActivityManager>

### CN-GMS 标签手机（Google Play无法自更新）更新 Google Play 入口

[APKMirror](https://www.apkmirror.com/apk/google-inc/google-play-store/)

[APKPure](https://apkpure.com/google-play-store-app/com.android.vending/amp)

### root 条件下去除 CN-GMS 标签

Magisk 模块推荐：[Unlock CN GMS](https://github.com/fei-ke/unlock-cn-gms)
