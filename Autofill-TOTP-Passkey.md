# 中国大陆 Android 用户的常态（对 GitHub 尤为明显）

很多用户从没用过正经密码管理器（Bitwarden、1Password、KeePass 等），账号密码全靠脑子记或手机备忘录。

Passkey（通行密钥）几乎没人主动推广，知道的人不多。

恢复码（recovery codes）往往随手截图或直接丢掉，出事时才发现救不回来。

TOTP 找不到好用的（找到能云同步或能本地导出的更难），一换手机就丢。

2FA（两步验证）配置全靠自己摸索，很多人只会用短信，或者根本懒得开。

# 中国大陆 Android 的 TOTP/Passkey 落后表现

> 真正需要跨平台协作的高阶用户（如 GitHub 开发者、出海从业者、极客），发现中国大陆 Android 基本没有一个能打的 TOTP/Passkey “本土替代品”。

1. 海外 Android 的密码管理器、凭据管理器，默认是 Google Password Manager。
2. 海外 Android 的 TOTP 管理器多数是 Google Authenticator。
3. 中国大陆 Android 仅有的获取门槛低、能跨品牌手机、实现手机 <-> PC同步的密码自动填充 app 是 Edge。
4. 中国大陆 Android 仅有的能低操作门槛使用的 TOTP 管理器 App 是 Microsoft Authenticator。但[在 2027 年 1 月后云同步为 Google One](https://support.microsoft.com/en-us/authenticator/back-up-your-accounts-in-microsoft-authenticator)，且不支持以通用明文格式直接导入或导出双重认证（2FA/TOTP）账户，意味着很大概率换机即丢。Aegis Authenticator 成本过高（Aegis 官方分发渠道：Google Play、F-Droid、GitHub Release）。
5. 中国大陆 Android 能跨品牌手机、实现手机 <-> PC同步的 Passkey 管理器也只有 Edge（Microsoft 密码管理器）。

而与此同时，中国大陆 iOS 用户能用系统自带的「密码」app，Autofill、TOTP、Passkey 全覆盖。

# 配置「身份验证与恢复凭据」服务

> 推荐 Google Play 环境

## 软件推荐

> 如果无法直接访问 F-Droid：[清华源](https://mirrors.tuna.tsinghua.edu.cn/fdroid/repo/?fingerprint=43238D512C1E5EB2D6569F4A3AFBF5523418B82E0A3ED1552770ABB9A9C9CCAB) [CERNET 联合镜像](https://mirrors.cernet.edu.cn/fdroid/repo/?fingerprint=43238D512C1E5EB2D6569F4A3AFBF5523418B82E0A3ED1552770ABB9A9C9CCAB)
>
> 中国移动云盘需登录且开启“电脑模式”

### TOTP 软件

- <img src="https://github.com/beemdevelopment/Aegis/blob/master/metadata/en-US/images/icon.png" alt="Aegis" width="16"/> Aegis Authenticator - 无云同步；支持自动本地备份、从多款主流验证器导入、以`.json`形式导出
   - [Google Play](https://play.google.com/store/apps/details?id=com.beemdevelopment.aegis)
   - [GitHub](https://github.com/beemdevelopment/Aegis/releases)
   - [F-Droid](https://f-droid.org/packages/com.beemdevelopment.aegis/)
- <img src="/Media/2fas-auth.svg" alt="2FAS Auth" height="16"/> 2FAS Auth - 通过 iCloud / Google Drive 云端备份与同步；支持从多款主流验证器导入、以`.2fas`形式导出
   - [Google Play](https://play.google.com/store/apps/details?id=com.twofasapp)
   - [GitHub](https://github.com/twofas/2fas-android/releases)
- <img src="/Media/Google_Authenticator.svg" alt="Google Authenticator" width="16"/> Google Authenticator - 可通过 Google 账号同步；仅支持二维码格式导出
   - [Google Play](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2)
   - 下载 [出境易](https://www.chujingapp.com/) 搜索“Google Authenticator”

#### 微信小程序

> 微信小程序只能算是勉强可行选择

1. “二次验证码Free2FA”：清除小程序数据后仍能自动同步，可以导出核心密钥
2. “数盾OTP”：清除小程序数据后仍能自动同步，但无法导出核心密钥

### 密码/凭据管理器

- <img alt="Bitwarden" src="/Media/bitwarden.svg" width="16"> Bitwarden - 支持全平台云端同步；内置 TOTP 功能需要收费（不过，[Bitwarden Authenticator](https://play.google.com/store/apps/details?id=com.bitwarden.authenticator) 是免费的；[自建 Vaultwarden](https://github.com/isleven/vaultwarden-deployment) 可解锁大多数高级版功能）
   - [Google Play](https://play.google.com/store/apps/details?id=com.x8bit.bitwarden)
   - [GitHub](https://github.com/bitwarden/android)
   - [F-Droid 第三方仓库](https://mobileapp.bitwarden.com/fdroid/repo?fingerprint=BC54EA6FD1CD5175BCCCC47C561C5726E1C3ED7E686B6DB4B18BAC843A3EFE6C)
   - [当快软件园](https://m.downkuai.com/android/176680.html)
- <img alt="KeePassDX" src="https://raw.githubusercontent.com/Kunzisoft/KeePassDX/master/art/icon.png" width="16"> KeePassDX - 不内置云同步，数据保存在本地的`.kdbx`文件；集成 HOTP/TOTP 动态验证码
   - [Google Play](https://play.google.com/store/apps/details?id=com.kunzisoft.keepass.free)
   - [GitHub](https://github.com/Kunzisoft/KeePassDX/releases)
   - [F-Droid](https://f-droid.org/packages/com.kunzisoft.keepass.libre/)
- <img src="https://github.com/n7n8/ah-browser-fragmentation/blob/main/Media/Microsoft-Edge.svg" alt="Microsoft Edge" width="16"> Edge (Microsoft 密码管理器) - 在中国大陆网络环境较为友好；可通过 Microsoft 账号同步密码、Passkey
   - [Google Play](https://play.google.com/store/apps/details?id=com.microsoft.emmx)
   - [微软中国 Azure 直链](https://edgemobiledownload.chinacloudsites.cn/EdgeDownloader)
   - [应用宝](https://a.app.qq.com/o/simple.jsp?pkgname=com.microsoft.emmx)
   - [小米应用商店](https://m.app.mi.com/details?id=com.microsoft.emmx)
   - [联想应用商店](https://3g.lenovomm.com/redsea/com.microsoft.emmx)
- <img src="/Media/google-password-manager.svg" alt="Google Password Manager" width="16"/> Google Password Manager - 预装 [Google Play services](https://support.google.com/android/answer/10546414?hl=zh-Hans) 的 Android 设备支持；可通过 Google 账号同步密码、Passkey
   - [Google Play（快捷方式）](https://play.google.com/store/apps/details?id=com.google.android.apps.credentialmanager)

### 硬件密钥软件

#### 管理硬件密钥
- <img src="/Media/Yubico Authenticator.png" alt="Yubico Authenticator" width="16"/> [Yubico Authenticator](https://www.yubico.com/products/yubico-authenticator/) - 由 [Yubico](https://github.com/Yubico) 开发的双重身份验证与 [YubiKey](https://www.yubico.com/products/) 硬件密钥管理应用
   - [Google Play](https://play.google.com/store/apps/details?id=com.yubico.yubioath)
   - [GitHub](https://github.com/Yubico/yubioath-flutter/releases)
   - [F-Droid](https://f-droid.org/packages/com.yubico.yubioath/)
- <img src="https://github.com/token2/librekeycompanion/blob/main/logo.svg" alt="Libre Key Companion" width="16"/> Libre Key Companion - 开源的跨品牌硬件密钥管理工具，支持管理来自不同厂商的硬件密钥
   - [Google Play](https://play.google.com/store/apps/details?id=com.token2.lkcompanion)
   - [GitHub](https://github.com/token2/librekeycompanion/releases)
- <img src="/Media/com.token2.companion.png" alt="Token2 Companion" width="16"/> [Token2 Companion](https://www.token2.com/pages/token2-companion-app-user-guide) - Token2 推出的自家硬件密钥管理工具
   - [Google Play](https://play.google.com/store/apps/details?id=com.token2.companion)
   - [官网 APK 直链](https://www.token2.com/soft/T2Companion%202.3.apk)
      - 版本号：2.3 (46)

#### 硬件密钥 Passkey 桥接
- <img src="/Media/YubiKey Passkey Enabler.png" alt="YubiKey Passkey Enabler" width="16"/> YubiKey Passkey Enabler - 由 [Yubico](https://github.com/Yubico) 开发的 Passkey 应用，可让您在 Android 上使用 [YubiKey](https://www.yubico.com/products/) 进行通行密钥身份验证
   - [Google Play](https://play.google.com/store/apps/details?id=com.yubico.fido.provider)
   - [官网 APK 直链](https://downloads.yubico.com/products/yubikey-passkey-enabler/latest/YubiKey-Passkey-Enabler-latest.apk)
- <img src="/Media/Authnkey.png" alt="Authnkey" width="16"/> Authnkey - 可让您在 Android 上使用 FIDO2 安全密钥（如 YubiKey，SoloKey，Nitrokey 或 Token2）进行通行密钥身份验证（包括 HyperOS）
   - [F-Droid](https://f-droid.org/packages/pl.lebihan.authnkey/)
   - [GitHub源码](https://github.com/mimi89999/Authnkey)
   - [中国移动云盘](https://yun.139.com/shareweb/#/w/i/2zZhrkbHnJzl4)
      - 版本号：1.3.0 (14)
   - [Google Play（Token2 的 Fork 版本）](https://play.google.com/store/apps/details?id=com.token2.fidobridge)

## Android 设置界面的 Autofill & Passkey 导航

建议寻找以下选项：`密码、通行密钥和自动填充`、`密码与账号`、`隐私与安全`、`语言与输入法`、`辅助与关怀`>`自动填充服务`

## 通过 adb 设置 `密码、通行密钥和自动填充`

### 密码与自动填充

> [!NOTE]
> Android 8.0 及以上版本内置 Autofill Framework；Android 2.3-7.1 仅支持 Google Play services（Google 密码管理器）作为系统级密码填充，第三方密码管理器在 Android 4.3-7.1 只能通过“无障碍服务”变通实现

> 前置条件：开发者设置中打开 `USB 调试`；如果是 HyperOS，需要打开 `USB 调试（安全设置）`

1. 扫描此设备所有支持Autofill Service的app及其完整组件名

```
adb shell cmd package query-services --brief -a android.service.autofill.AutofillService
```

2. 查看当前Autofill Service状态

```
adb shell settings get secure autofill_service
```

3. 启用 Google 自动填充

```
adb shell settings put secure autofill_service com.google.android.gms/.autofill.service.AutofillService
```

#### 一些已知的自动填充服务名

<details><summary>💡点击展开/折叠</summary>

- Google Play services（Google 密码管理器）
  ```
  com.google.android.gms/.autofill.service.AutofillService
  ```
- Android Credential Manager
  ```
  com.android.credentialmanager/.autofill.CredentialAutofillService
  ```
- Bitwarden
  ```
  com.x8bit.bitwarden/.Autofill.AutofillService
  ```
- Microsoft Edge（Microsoft 密码管理器）
  ```
  com.microsoft.emmx/org.chromium.chrome.browser.edge_autofill.EdgeAutofillService
  ```
- Firefox
  ```
  org.mozilla.firefox/org.mozilla.fenix.autofill.AutofillService
  ```
- Brave
  ```
  com.brave.browser/org.chromium.chrome.browser.autofill.BraveAutofillService
  ```
- Opera
  ```
  com.opera.browser/com.opera.android.autofill.OperaAutofillService
  ```
- Yandex
  ```
  com.yandex.browser/.autofill.service.ExternalAutofillService
  ```
- KeePassDX Free
  ```
  com.kunzisoft.keepass.free/com.kunzisoft.keepass.credentialprovider.autofill.KeeAutofillService
  ```
- 1Password
  ```
  com.onepassword.android/.autofill.services.AutofillService
  ```
- Dashlane
  ```
  com.dashlane/.autofillapi.AutoFillAPIService
  ```
- Monica
  ```
  takagi.ru.monica/.autofill_ng.MonicaAutofillServiceNg
  ```
- 小米密码管理（HyperOS 3/4 新版）
  ```
  com.miui.passwords/.newautofill.MiuiAutofillService
  ```

</details>

### 通行密钥与凭据服务（小米HyperOS通用）

> [!NOTE]
> Android 14 及以上版本内置 Credential Manager 接口；Android 9-13 仅支持 Google Play services（Google 密码管理器）作为 Credential Provider（Passkey 提供者）

> 部分第三方凭证提供商（如 Bitwarden）在密码库锁定时会通过 Android Credential Manager API 返回一个 “需要认证”（Authentication Action）的信号。
>
> 国际 Android 能处理这个信号，并弹出 Bitwarden 的解锁界面。但部分中国大陆 Android（如 HyperOS）的凭证管理器被魔改，忽略了这个信号，导致 Bitwarden 无法展示解锁 UI。
>
> 因此在部分中国大陆 Android 系统，使用支持密码库锁定（如 Bitwarden）的第三方凭证提供商时，需要手动在对应 App 界面解锁密码库。

> 前置条件：开发者设置中打开 `USB调试`；如果是 HyperOS，需要打开 `USB 调试（安全设置）`

1. 扫描此设备所有支持Credential Service的app及其完整组件名

```
adb shell cmd package query-services --brief -a android.service.credentials.CredentialProviderService
```

2. 查看当前Credential Service启用列表及首选

> [!NOTE]
> `credential_service`为已开启服务列表（可以设置多个）；`credential_service_primary`为首选服务（建议只设置一个）。Android 14+支持多个凭据共存，如果启用了多个，它们会以冒号 `:` 分隔。

```
adb shell settings get secure credential_service
```
```
adb shell settings get secure credential_service_primary
```

3. 更改当前 Credential Service 启用列表及首选（以 Google密码管理器、Bitwarden 为例）

> [!TIP]
> 在 `adb shell settings put secure credential_service` 之后添加所有你需要开启的凭据服务（多个凭据服务名以冒号 `:` 分隔）；在 `adb shell settings put secure credential_service_primary` 之后只设置一个你优先选择的凭据服务。

```
adb shell settings put secure credential_service com.google.android.gms/com.google.android.gms.auth.api.credentials.credman.service.PasswordAndPasskeyService:com.x8bit.bitwarden/com.x8bit.bitwarden.Autofill.CredentialProviderService
```
```
adb shell settings put secure credential_service_primary com.google.android.gms/com.google.android.gms.auth.api.credentials.credman.service.PasswordAndPasskeyService
```

#### 一些已知的凭据服务名

- Google Play services（Google 密码管理器）
  ```
  com.google.android.gms/com.google.android.gms.auth.api.credentials.credman.service.PasswordAndPasskeyService
  ```
- Bitwarden
  ```
  com.x8bit.bitwarden/com.x8bit.bitwarden.Autofill.CredentialProviderService
  ```
- Microsoft Authenticator
  ```
  com.azure.authenticator/com.microsoft.authenticator.passkeys.businessLogic.AuthenticatorCredentialService
  ```
- Microsoft Edge（Microsoft 密码管理器）
  ```
  com.microsoft.emmx/org.chromium.chrome.browser.webauthn.edge.PasskeyCredentialProviderService
  ```
- KeePassDX Free
  ```
  com.kunzisoft.keepass.free/com.kunzisoft.keepass.credentialprovider.passkey.PasskeyProviderService
  ```
- 1Password
  ```
  com.onepassword.android/.autofill.services.CredentialManagerService
  ```
- Dashlane
  ```
  com.dashlane/.credentialmanager.DashlaneCredentialProviderService
  ```
- Monica
  ```
  takagi.ru.monica/.passkey.MonicaCredentialProviderService
  ```
- YubiKey Passkey Enabler
  ```
  com.yubico.fido.provider/com.yubico.fido.providerservice.internal.YubiKitProviderService
  ```
- Authnkey
  ```
  pl.lebihan.authnkey/.AuthnkeyCredentialService
  ```
- FIDO Bridge
  ```
  com.token2.fidobridge/.AuthnkeyCredentialService
  ```
- 小米密码管理（HyperOS 2）［不推荐］
  ```
  com.miui.contentcatcher/com.miui.credential.provider.XiaomiCredentialProviderService
  ```
- 小米密码管理（HyperOS 3/4 新版）［不推荐］
  ```
  com.miui.passwords/.credential.provider.XiaomiCredentialProviderService
  ```

## HyperOS Passkey 特殊解决方案

> [!NOTE]
> 小米国行手机在 HyperOS 2+ 的“设置”中把凭据提供程序的选择入口隐藏了。虽然有用户发现 HyperOS 2/3 可以通过“切换首选服务再切回来”的界面操作调出隐藏选项，但 HyperOS 4 之后这个方法被普遍报告已失效，ADB 被公认是有效的非 Root 绕过手段。
>
> 有消息（[手机中国](https://m.cnmo.com/news/824838.html) [IT之家](https://m.ithome.com/html/1043641.htm)）说明，HyperOS 4.0.100 终于修好通行密钥了（目前为 Beta 版）。
>
> HyperOS 4.0.100.1 Beta版 更新说明包含：「新增 支持三方密码管理器，通过身份验证后，自动填充通行密钥」

### 修复硬件密钥支持

<img src="/Media/Authnkey.png" alt="Authnkey" width="16"/> [Authnkey](https://github.com/mimi89999/Authnkey) 可以修复：
- HyperOS 手机的硬件密钥支持缺失问题
- 可能的 Firefox 通行密钥问题（与“由一个提供者变为多个提供者”有关）

### 优化“创建通行密钥”、“使用通行密钥登录”界面

HyperOS 3 及以下手机（不包括 MIUI）建议升级 Credential Manager，可以优化“创建通行密钥”、“使用通行密钥登录”的界面，但无法改变“设置”中隐藏的凭据提供程序的选择入口。

- 下载链接：[GitHub](https://github.com/n7n8/n7n8/releases/tag/Xiaomi)
- 安装教程：[(un)Install - .apk 及 .apks 安装](/(un)Install.md#apk-%E5%8F%8A-apks-%E5%AE%89%E8%A3%85)

### 卸载 HyperOS 系统自带的“密码管理”

```
adb shell pm uninstall --user 0 com.miui.passwords
```
```
adb shell pm uninstall --user 0 com.miui.password
```

### `#` root 解决方案

①安装 Xposed 模块[“修复澎湃系统通行密钥”](https://github.com/Xposed-Modules-Repo/io.github.howard20181.hyperpasskey/releases)

②卸载`com.miui.contentcatcher`：

```
adb shell pm uninstall --user 0 com.miui.contentcatcher
```

---

# 特别感谢

[通行密钥在 HyperOS 2 无法使用（已更新OS3）](https://web.vip.miui.com/page/info/mio/mio/detail?postId=47465346)

[小米澎湃OS4修改三方通行密钥App解决方案](https://www.lzskyline.com/archives/xiao-mi-peng-pai-os4xiu-gai-san-fang-tong-xing-mi-yao-appjie-jue-fang-an)

[修复小米 / HyperOS 无法弹出 Passkey 的问题](https://milu.ink/627.html)

[来自 ChaosWind - 酷安](https://www.coolapk.com/feed/70169697?s=ZGJmODk4NTMxMjNkMDJnNjk4ZGVjYmF6a1603)

[HyperOS国行调用KeePassDX Passkey失效解决方案](https://blog.moo.ac/posts/keepassdx/)

[国行 HyperOS 无法使用 Bitwarden 通行密钥：ADB 修复方法](https://www.sec314.cn/archives/900)

[Fixing third-party passkey pprooviders on Chinese HyperOS using ADB](https://www.reddit.com/r/HyperOS/comments/1w3pyhk/discussion_fixing_thirdparty_passkey_pprooviders/)

<https://github.com/Kunzisoft/KeePassDX/issues/2220>

<https://github.com/Xposed-Modules-Repo/io.github.howard20181.hyperpasskey>

<https://github.com/wych/HyperOS-CN-Passkey-Fix>

<https://github.com/cr-zhichen/password-manager-switch>
