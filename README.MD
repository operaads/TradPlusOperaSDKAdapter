# TradPlusOperaSDKAdapter

Opera Ads SDK 的 TradPlus 聚合平台自定义适配器。

[![CocoaPods Compatible](https://img.shields.io/cocoapods/v/TradPlusOperaSDKAdapter.svg)](https://cocoapods.org/pods/TradPlusOperaSDKAdapter)
[![Platform](https://img.shields.io/cocoapods/p/TradPlusOperaSDKAdapter.svg?style=flat)](https://cocoapods.org/pods/TradPlusOperaSDKAdapter)
[![License](https://img.shields.io/cocoapods/l/TradPlusOperaSDKAdapter.svg?style=flat)](https://github.com/operaads/TradPlusOperaSDKAdapter/blob/main/LICENSE)

[English](README_EN.MD) | 简体中文

## ⚠️ 重要通知：CocoaPods 集成方式变更（自 2.16.1.0 起）

### 发生了什么

CocoaPods 官方公共仓库 **Trunk 已于 2026-12-02 起永久转为只读**，不再接受任何新 pod 或已有 pod 的新版本（详见 [CocoaPods 官方公告](https://blog.cocoapods.org/CocoaPods-Specs-Repo/)）。因此：

- **TradPlusOperaSDKAdapter 在 Trunk 上的最后一个版本为 `2.16.0.0`**，其依赖的 **OpAdxSdk 最后一个版本为 `2.16.0`**。从 `2.16.1.0` 起，二者都无法再通过 `pod 'xxx', '版本号'` 的方式直接安装。
- 已发布到 Trunk 的历史版本**不受影响**，仍可照常安装。
- CocoaPods 工具本身并未被禁用，`pod install` 依然可用；TradPlus 等聚合平台 SDK 仍按原方式安装，只有 Opera Ads 的两个 pod 需要改为 **git 引用**。

### CocoaPods 用户：如何使用 2.16.1.0 及以后版本

在 `Podfile` 中将 `OpAdxSdk` 和本适配器都改为 git 地址 + tag：

```ruby
# 改动前（从 Trunk 获取）：
# pod 'OpAdxSdk', '2.16.0'
# pod 'TradPlusOperaSDKAdapter', '2.16.0.0'

# 改动后（从 GitHub 获取）：
pod 'OpAdxSdk', :git => 'https://github.com/operaads/iOS-sdk.git', :tag => '2.16.1'
pod 'TradPlusOperaSDKAdapter', :git => 'https://github.com/operaads/TradPlusOperaSDKAdapter.git', :tag => '2.16.1.0'
```

然后执行 `pod install`（如果之前安装过，可执行 `pod update OpAdxSdk TradPlusOperaSDKAdapter`）。

注意事项：

- **`OpAdxSdk` 必须在 Podfile 中显式以 git 方式声明**。适配器的 podspec 依赖 `OpAdxSdk 2.16.1`，而该版本不在 Trunk 上；如果只写适配器一行，`pod install` 会报 `None of your spec sources contain a spec satisfying the dependency: OpAdxSdk (= 2.16.1)`。
- 两个 tag 需要配套：适配器 `2.16.1.0` 对应 OpAdxSdk `2.16.1`（适配器版本号的前三位即为所需的 OpAdxSdk 版本）。
- git 引用**不支持 `~>` 等版本范围**，每次升级需手动修改两处 `:tag`。

### 未来方向：转向 Swift Package Manager

由于 CocoaPods 生态已停止更新，Opera Ads iOS SDK 整体将逐步转向 **Swift Package Manager**。**自 `2.16.1.0` 起，本适配器已支持 SPM**（SPM 版本号为 `2.16.100`，对应规则见下方[安装 > Swift Package Manager](#swift-package-manager推荐)）。推荐新接入以及有条件迁移的项目直接使用 SPM；CocoaPods git 引用方式在过渡期内继续维护。


## 概述

TradPlusOperaSDKAdapter 是一个自定义聚合适配器，使 Opera Advertising SDK (OpAdxSdk) 能够与 TradPlus 聚合平台无缝集成。该适配器将 Opera Ads SDK 的回调桥接到 TradPlus 的聚合回调，实现通过 TradPlus 平台进行广告投放。

## 支持的广告格式

- ✅ Banner 广告（标准、MREC）
- ✅ 插屏广告（Interstitial）
- ✅ 激励广告（Rewarded）
- ✅ 原生广告（Native）
- ✅ 开屏广告（Splash/App Open）

## 版本要求

- iOS 13.0+
- TradPlus SDK 15.1.1+
- OpAdxSdk 2.16.1
- Xcode 16.0+

## 安装

### Swift Package Manager（推荐）

自 `2.16.1.0` 起支持 Swift Package Manager。

#### 版本号对应关系

SPM 只支持三段式语义化版本（`x.y.z`），而适配器沿用四段式版本号 `A.B.C.D`（前三段即所依赖的 OpAdxSdk 版本，第四段为适配器自身的修订号）。参照 Google Mobile Ads 官方适配器的做法，SPM 版本号按 **`A.B.(C×100+D)`** 映射：

| 适配器版本（CocoaPods tag） | SPM 版本（SPM tag） | 依赖的 OpAdxSdk |
|---|---|---|
| `2.16.1.0` | `2.16.100` | `2.16.1` |
| `2.16.1.1`（示例） | `2.16.101` | `2.16.1` |
| `2.17.0.0`（示例） | `2.17.0` | `2.17.0` |

两种 tag 指向同一份 xcframework，只是写法不同；SPM 会自动忽略四段式 tag。

#### 在 Xcode 中添加

1. 选择 **File > Add Package Dependencies...**
2. 输入仓库地址：
   ```
   https://github.com/operaads/TradPlusOperaSDKAdapter
   ```
3. Dependency Rule 选择 **Exact Version**，填入 `2.16.100`
4. 将 `TradPlusOperaSDKAdapter` 添加到 App target。`OpAdxSdk`（精确为 `2.16.1`）和 TradPlus SDK（`TradPlusAdSDK`）会作为依赖自动引入，**无需单独添加**
5. 在 App target 的 **Build Settings > Other Linker Flags** 中添加 **`-ObjC`**（必需）

#### 在 Package.swift 中添加

```swift
dependencies: [
    .package(url: "https://github.com/operaads/TradPlusOperaSDKAdapter", exact: "2.16.100")
],
targets: [
    .target(
        name: "YourApp",
        dependencies: [
            .product(name: "TradPlusOperaSDKAdapter", package: "TradPlusOperaSDKAdapter")
        ]
    )
]
```

#### 注意事项

- **必须添加 `-ObjC`**：适配器是静态库，由 TradPlus 在运行时按类名加载，代码中不会直接引用。不加 `-ObjC` 时链接器会把适配器的类裁掉，运行时 TradPlus 找不到 Opera 适配器，表现为广告无法填充。
- **TradPlus SDK 版本范围**：SPM 方式会从 [TradPlusAdSDK-SPM](https://github.com/tradplus/TradPlusAdSDK-SPM) 拉取 `TradPlusAdSDK`，允许的版本范围为 `15.7.0 ..< 16.0.0`。如果你的工程已经通过 SPM 引入了 TradPlus SDK，版本需落在该范围内。
- **不要混用 CocoaPods 和 SPM**：同一个 SDK（OpAdxSdk、TradPlus SDK、本适配器）只能选一种方式集成，否则会出现重复符号。
- **从 CocoaPods 迁移**：从 `Podfile` 删除 `OpAdxSdk` 和 `TradPlusOperaSDKAdapter`（如果 TradPlus SDK 也改用 SPM，一并删除）并执行 `pod install`，再按上面的步骤添加 SPM 依赖。注意 `-ObjC` 原本可能是由 CocoaPods 的 xcconfig 自动带上的，迁移后需要在 App target 中手动添加。

> TradPlus 官方 SPM 包最早只提供 15.7.0，因此 SPM 方式要求 TradPlusAdSDK ≥ 15.7.0（CocoaPods 方式仍支持 15.1.1+）。


### CocoaPods

在您的 `Podfile` 中添加：

```ruby
# TradPlus SDK
pod 'TradPlusAdSDK', '>= 15.1.1'

# Opera Ads SDK
pod 'OpAdxSdk', :git => 'https://github.com/operaads/iOS-sdk.git', :tag => '2.16.1'

# Opera Ads TradPlus 适配器
pod 'TradPlusOperaSDKAdapter', :git => 'https://github.com/operaads/TradPlusOperaSDKAdapter.git', :tag => '2.16.1.0'
```

然后运行：

```bash
pod install
```

#### 安装失败：CDN HTTP/2 错误

若 `pod install` 报如下错误：

```
[!] CDN: trunk URL couldn't be downloaded: https://cdn.cocoapods.org/Specs/.../xxx.podspec.json
Response: Error in the HTTP2 framing layer
```

这是 CocoaPods CDN 的 HTTP/2 传输层问题，与 Podspec 本身无关（直接用 `curl` 访问该 URL 通常可正常返回 200）。禁用 HTTP/2 后重试即可：

```bash
COCOAPODS_DISABLE_HTTP2=1 pod install
```

## 快速开始

### 1. 初始化 TradPlus SDK

```objective-c
#import <TradPlusAds/TradPlus.h>

// 在 AppDelegate 中初始化
- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {

    // 初始化 TradPlus SDK
    [TradPlus initSDK:@"your_tradplus_app_id" completionBlock:^(NSError *error) {
        if (error) {
            NSLog(@"TradPlus 初始化失败: %@", error);
        } else {
            NSLog(@"TradPlus SDK 初始化成功");
        }
    }];

    // Opera Ads SDK 会通过适配器自动初始化

    return YES;
}
```

### 2. 配置自定义广告网络

在 TradPlus 后台配置：

1. 进入 **高级设置** → **自定义广告平台**
2. 点击 **添加广告平台**
3. 填写广告平台名称，并为每种广告格式配置对应的适配器类名

**各广告格式的适配器类名（iOS Adapter Class Name）**：

| 广告格式 | 适配器类名 |
|:---------|:----------|
| Banner | `OpAdxTradPlusBannerAdapter` |
| Interstitial | `OpAdxTradPlusInterstitialAdapter` |
| Rewarded | `OpAdxTradPlusRewardedAdapter` |
| Native | `OpAdxTradPlusNativeAdapter` |
| Splash (App Open) | `OpAdxTradPlusSplashAdapter` |

### 3. 关联广告位

添加自定义广告平台后，将其关联到广告位：

1. 进入 **应用管理** → **应用与广告位**
2. 选择应用和目标广告位
3. 点击 **添加广告源**
4. 选择 Opera Ads 自定义广告平台，填写自定义参数

**自定义参数（Custom Parameters）** - JSON格式：
```json
{
  "appId": "your_opera_app_id",
  "placementId": "your_opera_placement_id",
  "bundleId": "your_bundle_id"
}
```

| 参数 | 必填 | 说明 |
|-----|------|-----|
| `appId` | 是 | Opera Ads 应用 ID（格式：`pub{}/ep{}/app{}`） |
| `placementId` | 是 | Opera Ads 广告位 ID（格式：`s{}`） |
| `bundleId` | 是 | App 在苹果商店的数字 ID |

### 4. Banner 尺寸配置

为 Banner 广告位添加广告源时，在 TradPlus 后台设置正确的尺寸：

- **BANNER**：`320x50`
- **MREC**：`300x250`

### 5. 加载和展示广告

使用 TradPlus 标准 API 加载和展示广告：

#### Banner 广告

```objective-c
#import <TradPlusAds/TradPlus.h>

@interface BannerViewController () <TradPlusADBannerDelegate>
@property (nonatomic, strong) TradPlusAdBanner *banner;
@end

@implementation BannerViewController

- (void)loadBanner {
    self.banner = [[TradPlusAdBanner alloc] init];
    self.banner.delegate = self;
    [self.banner setAdUnitID:@"your_tradplus_ad_unit_id"];
    [self.banner loadAdWithSceneId:nil];
}

#pragma mark - TradPlusADBannerDelegate

- (void)tpBannerAdLoaded:(NSDictionary *)adInfo {
    NSLog(@"Banner 加载成功");
}

- (void)tpBannerAdLoadFailWithError:(NSDictionary *)error {
    NSLog(@"Banner 加载失败: %@", error);
}

- (void)tpBannerAdImpression:(NSDictionary *)adInfo {
    NSLog(@"Banner 展示");
}

- (void)tpBannerAdClicked:(NSDictionary *)adInfo {
    NSLog(@"Banner 点击");
}

@end
```

#### 插屏广告

```objective-c
#import <TradPlusAds/TradPlus.h>

@interface InterstitialViewController () <TradPlusADInterstitialDelegate>
@property (nonatomic, strong) TradPlusAdInterstitial *interstitial;
@end

@implementation InterstitialViewController

- (void)loadInterstitial {
    self.interstitial = [[TradPlusAdInterstitial alloc] init];
    self.interstitial.delegate = self;
    [self.interstitial setAdUnitID:@"your_tradplus_ad_unit_id"];
    [self.interstitial loadAd];
}

- (void)showInterstitial {
    if ([self.interstitial isAdReady]) {
        [self.interstitial showAdFromRootViewController:self];
    }
}

#pragma mark - TradPlusADInterstitialDelegate

- (void)tpInterstitialAdLoaded:(NSDictionary *)adInfo {
    NSLog(@"插屏广告加载成功");
}

- (void)tpInterstitialAdLoadFailWithError:(NSDictionary *)error {
    NSLog(@"插屏广告加载失败: %@", error);
}

- (void)tpInterstitialAdImpression:(NSDictionary *)adInfo {
    NSLog(@"插屏广告展示");
}

- (void)tpInterstitialAdClicked:(NSDictionary *)adInfo {
    NSLog(@"插屏广告点击");
}

- (void)tpInterstitialAdDismissed:(NSDictionary *)adInfo {
    NSLog(@"插屏广告关闭");
}

@end
```

#### 激励广告

```objective-c
#import <TradPlusAds/TradPlus.h>

@interface RewardedViewController () <TradPlusADRewardedDelegate>
@property (nonatomic, strong) TradPlusAdRewarded *rewarded;
@end

@implementation RewardedViewController

- (void)loadRewarded {
    self.rewarded = [[TradPlusAdRewarded alloc] init];
    self.rewarded.delegate = self;
    [self.rewarded setAdUnitID:@"your_tradplus_ad_unit_id"];
    [self.rewarded loadAd];
}

- (void)showRewarded {
    if ([self.rewarded isAdReady]) {
        [self.rewarded showAdFromRootViewController:self];
    }
}

#pragma mark - TradPlusADRewardedDelegate

- (void)tpRewardedAdLoaded:(NSDictionary *)adInfo {
    NSLog(@"激励广告加载成功");
}

- (void)tpRewardedAdLoadFailWithError:(NSDictionary *)error {
    NSLog(@"激励广告加载失败: %@", error);
}

- (void)tpRewardedAdImpression:(NSDictionary *)adInfo {
    NSLog(@"激励广告展示");
}

- (void)tpRewardedAdClicked:(NSDictionary *)adInfo {
    NSLog(@"激励广告点击");
}

- (void)tpRewardedAdDismissed:(NSDictionary *)adInfo {
    NSLog(@"激励广告关闭");
}

- (void)tpRewardedAdReward:(NSDictionary *)adInfo {
    NSLog(@"用户获得奖励");
}

@end
```

#### 原生广告

```objective-c
#import <TradPlusAds/TradPlus.h>

@interface NativeViewController () <TradPlusADNativeDelegate>
@property (nonatomic, strong) TradPlusAdNative *nativeAd;
@end

@implementation NativeViewController

- (void)loadNative {
    self.nativeAd = [[TradPlusAdNative alloc] init];
    self.nativeAd.delegate = self;
    [self.nativeAd setAdUnitID:@"your_tradplus_ad_unit_id"];
    [self.nativeAd loadAd];
}

#pragma mark - TradPlusADNativeDelegate

- (void)tpNativeAdLoaded:(NSDictionary *)adInfo {
    NSLog(@"原生广告加载成功");
}

- (void)tpNativeAdLoadFailWithError:(NSDictionary *)error {
    NSLog(@"原生广告加载失败: %@", error);
}

- (void)tpNativeAdImpression:(NSDictionary *)adInfo {
    NSLog(@"原生广告展示");
}

- (void)tpNativeAdClicked:(NSDictionary *)adInfo {
    NSLog(@"原生广告点击");
}

@end
```

## C2S（Header Bidding）配置

Opera Ads 支持通过 TradPlus 进行 C2S（Client-to-Server）竞价：

1. 在 TradPlus 后台，进入广告位设置
2. 将 Opera Ads 添加到 **Header Bidding** 分组

适配器会自动处理竞价胜负通知，无需额外代码。

## 版本历史

### 2.16.1.0 (2026-12-14)
- 升级依赖 OpAdxSdk 至 2.16.1
- CocoaPods Trunk 已只读，CocoaPods 集成改为 git 引用方式（见文档顶部“重要通知”）
- 新增 Swift Package Manager 支持，SPM 版本号为 `2.16.100`

### 2.16.0.0 (2026-11-26)
- 升级依赖 OpAdxSdk 至 2.16.0

### 2.15.0.0 (2026-10-10)
- 升级依赖 OpAdxSdk 至 2.15.0

### 2.14.0.0 (2026-09-01)
- 升级依赖 OpAdxSdk 至 2.14.0

### 2.12.1.0 (2026-08-13)
- 升级依赖 OpAdxSdk 至 2.12.1

### 2.12.0.0 (2026-07-31)
- 升级依赖 OpAdxSdk 至 2.12.0

### 2.11.2.1 (2026-07-01)
- 更新 OpAdxAdapterTradPlus.xcframework

### 2.11.2.0 (2026-06-30)
- 初始版本
- 支持 Banner、Interstitial、Rewarded、Native、Splash 广告格式
- 支持 C2S（Header Bidding）
- 依赖 OpAdxSdk 2.11.2

## 注意事项

### 1. 初始化顺序
Opera Ads SDK 会通过适配器自动初始化，无需手动初始化。

### 2. 适配器类名
TradPlus 要求每种广告格式使用不同的适配器类名，请根据广告格式正确配置。

### 3. 错误处理
所有错误都会通过 TradPlus 的标准错误回调返回，包含详细的错误信息。

### 常见问题

**Q: 广告无法加载？**
A: 检查以下项：
1. TradPlus 后台自定义广告平台配置是否正确
2. 适配器类名是否正确设置
3. 自定义参数（appId、placementId、bundleId）是否正确
4. 查看日志中的详细错误信息

**Q: 适配器类名找不到？**
A: 确保：
1. `TradPlusOperaSDKAdapter` Pod 已正确安装
2. 使用正确的类名（参见上方适配器类名表）
3. 清理并重新构建项目

**Q: Banner 尺寸不正确？**
A: 确保在 TradPlus 后台为 Banner 广告位配置了正确的尺寸（320x50 或 300x250）。

## 示例项目

完整的示例项目请参考：
- [OpAdxSDK Demo - TradPlus Adapter](https://github.com/operaads/iOS-sdk/tree/main/Demo/TradPlusAdapter)

## 技术支持

- 📧 Email: chenl@opera.com
- 📖 文档: [Opera Ads iOS SDK 文档](https://doc.oa.opera.com/publisher/app/sdk/ios/)
- 🐛 问题反馈: [GitHub Issues](https://github.com/operaads/TradPlusOperaSDKAdapter/issues)

## 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

## 相关链接

- [Opera Ads SDK](https://github.com/operaads/iOS-sdk)
- [TradPlus 文档](https://docs.tradplusad.com/)
- [CocoaPods](https://cocoapods.org/pods/TradPlusOperaSDKAdapter)
