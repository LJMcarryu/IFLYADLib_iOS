# 更新日志

<!-- ifly-formal-metadata:start -->
当前版本：`6.6.2-beta.2`。发布状态与验证范围以 `release-state.json` 和本版发布记录为准。

<!-- ifly-release-status: {"version":"6.6.2-beta.2","status":"FORMAL","distribution":"tos","releaseUrl":"https://download-adsdk.voiceads.cn/ios_sdk/6.6.2-beta.2/general/release-record.json"} -->
<!-- ifly-formal-metadata:end -->

## [6.6.2-beta.2] - 发布说明

修复插屏视频广告跳转其他 App 或切到后台后返回可能停播的问题。

开屏广告增加响应缓存兜底，无填充时优先复用未展示库存；优化广告加载与视频首帧表现。

摇一摇广告触发灵敏度微调。接入方式与公开 API 不变，无需迁移。

## [6.6.2-beta.1] - 发布说明

SDK 自动生成的请求 ID 已改为 `AD_<UUID>`。如需获取请求时间，请读取时间字段。自行传入请求 ID 的接入方无需调整。

## [6.6.0] - 发布说明



开屏图片按展示区域适配。留白较大时完整显示图片，并用同图模糊背景填充留白。

激励视频支持边播边缓存，短暂断网后可恢复加载。媒体继续在收到 `rewardVideoAdDidReady:` 后展示。

更新激励广告的提前领取、退出挽留和领奖提示，修复从弹窗或落地页返回后视频可能停播的问题。

## [6.5.10] - 发布说明



修复信息流视频返回后可能停播的问题，优化激励视频点击体验。

CocoaPods 用户请改用同版 Podspec。手动集成请同步替换 SDK 和资源。详见[安装指南](docs/接入指南/安装与分包.md#cocoapods)

## [6.5.5] - 发布说明

更新 CocoaPods、SwiftPM 和手动接入示例。

## [6.5.4] - 发布说明

修复信息流广告打开竖屏落地页时可能反复旋转的问题。

## [6.5.3] - 发布说明

<a id="653-变更"></a>

优化开屏返回和广告加载。

移除 `IFLYNativeFeedAdData` 的 `marketURL` 和 `downloadURL`。升级时请删除相关调用并重新编译，广告跳转交由 SDK 处理。

更新 SwiftPM 示例的签名配置，真机运行前请设置自己的 Team 和 Bundle Identifier。

## [6.5.3-beta.1] - 预发布候选

此预发布版仅供接入测试。优化开屏返回和广告加载。

移除 `IFLYNativeFeedAdData` 的 `marketURL` 和 `downloadURL`。升级时请删除相关调用并重新编译，广告跳转交由 SDK 处理。

## [6.5.2] - 发布说明

优化广告展示和交互体验。

## [6.5.1] - 发布说明

完善资源配置，更新 CocoaPods、SwiftPM 和手动接入示例。

## [6.5.0] - 更新说明

该版安装步骤见[同版接入说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/6.5.0/README.md)。

## [6.4.6] - TOS 分发

调整 SDK 下载分发，安装入口保持不变。

下载文件与校验值见[版本下载记录](https://download-adsdk.voiceads.cn/ios_sdk/6.4.6/general/release-record.json)。

## [6.4.5] - 模块化静态框架

<a id="变更范围"></a>
<a id="验证边界"></a>

完善七模块静态 framework 的 Swift 接入。

Swift 使用 `import IFLYAdCore` 和所选格式模块；Objective-C 须将 `<IFLYADLib/...>` 改为对应模块头路径，见[迁移指南](docs/接入指南/Swift模块接入与头路径迁移.md)。

## [6.4.4] - 发布说明

<a id="644---发布工程优化"></a>

<a id="变更"></a>

优化 SDK 分发。公开 API、广告形式和最低系统要求保持不变。

## [6.4.3] - 发布说明

<a id="643---冻结与发布记录"></a>

<a id="变更-1"></a>
<a id="变更-2"></a>

优化日志处理。公开 API 和广告形式保持不变。

## [6.4.2] - 发布说明

<a id="642---冻结与发布记录"></a>

更新 SDK 分发。

## [6.4.1] - 发布说明

<a id="641---发布工程优化"></a>

<a id="变更-3"></a>

优化 SDK 分发。

## [6.4.0] - 发布说明

<a id="640---冻结与发布记录"></a>

<a id="变更-4"></a>

优化多窗口场景下的广告展示与页面返回。

开屏 `customWindow` 须与宿主页面处于同一 Scene，并保持可见、尺寸有效。

## [6.3.5] - 发布说明

<a id="635---冻结与发布记录"></a>

<a id="变更-5"></a>

优化广告加载、展示及视频播放。

## [6.3.1] - 2026-09-01

<a id="变更-6"></a>

优化广告加载与诊断信息。

## [6.3.0] - 2026-08-25

<a id="变更-7"></a>

优化 NativeFeed 视图绑定、点击交互与页面跳转。

## [6.2.4] - 2026-08-17

<a id="修复"></a>

优化 NativeFeed 视图绑定与点击处理。

## [6.2.3] - 2026-08-16

<a id="新增"></a>

NativeFeed 新增 `allowsExternalClickViews`，默认 `NO`；需要外部点击视图时显式开启。

新增 `detachFromCurrentContainer` 便利方法。

## [6.2.2] - 2026-08-10

<a id="新增-1"></a>
<a id="新增-2"></a>
<a id="变更-8"></a>
<a id="移除"></a>

NativeFeed 改用 Ad 级 `attachWithViewBinder:error:` 挂载、容器级 `detachAdFromContainerView:` 解绑；数据层持有 Ad，Cell 离屏或复用时解绑。

移除 `IFLYNativeFeedDisplaySession`、`IFLYNativeFeedAdBinding`、`beginDisplaySessionWithError:`、`bindAdWithViewBinder:error:`、`unbindAd` 和 `endDisplaySession`。从旧版升级须替换相关调用并重新编译。

## [6.2.1] - 2026-08-07

<a id="新增-3"></a>
<a id="变更-9"></a>

NativeFeed 新增 `IFLYNativeFeedDisplaySession`、`IFLYNativeFeedAdBinding` 及列表展示接口，支持 Cell 复用。

旧的 `bindAdWithViewBinder:error:` / `unbindAd` 用于固定卡片，两种接入方式不能在同一广告实例混用。

## [6.2.0] - 2026-08-06

<a id="新增-4"></a>
<a id="变更-10"></a>

优化请求与跳转处理。

`jumpDirectly` 保留兼容，设置该属性不再影响跳转行为。

iOS 14 及以上传入 IDFA 前须取得 ATT 授权；授权后需要显式传入 IDFA 时，请重新读取并设置。

## [6.1.0] - 2026-07-31

<a id="新增-5"></a>
<a id="变更-11"></a>
<a id="移除-1"></a>
<a id="移除-2"></a>

NativeFeed 新增 `appName`，完善单图、视频、多图示例及 SwiftPM 资源集成。

竞价信息改用 `bidInfo.price` / `bidInfo.dealId`；NativeFeed 按新版 `materialType`、`interactionType` 和 `ctaText` 接入。

移除 `ecpm`、`actionText`、`rawAdData`、`sponsored`、`ThreeImages` 和 `winNoticeAvailable` 等旧公开 API。升级须修改相关调用并重新编译，见 [6.1.0 接入说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/6.1.0/README.md)。

## [6.0.14] - 2026-07-20

<a id="新增-6"></a>
<a id="变更-12"></a>

最低支持系统调整为 iOS 11.0。

完善视频完播页，优化广告请求。

## [6.0.13] - 2026-07-09

<a id="新增-7"></a>

优化 NativeFeed 展示与素材处理。

## [6.0.12] - 2026-07-08

<a id="说明"></a>

更新版本分发，公开 API 与广告能力保持不变。

## [6.0.11] - 2026-07-08

<a id="修复-1"></a>
<a id="修复-2"></a>
<a id="说明-1"></a>
<a id="说明-2"></a>

优化广告跳转。

## [6.0.10] - 2026-07-01

<a id="新增-8"></a>
<a id="说明-3"></a>

NativeFeed 新增可选回调 `nativeFeedAdWillDismissLandingPage:`，用于在落地页开始关闭前处理宿主页面；原有关闭完成回调保留。

## [6.0.9] - 2026-06-30

<a id="变更-13"></a>
<a id="说明-4"></a>

优化 NativeFeed 素材兼容性与竞价处理。

## [6.0.8] - 2026-06-22

<a id="变更-14"></a>
<a id="说明-5"></a>

优化日志处理。

## [6.0.7] - 2026-06-18

<a id="变更-15"></a>
<a id="说明-6"></a>

优化服务端竞价接入。

## [6.0.6] - 2026-06-17

<a id="变更-16"></a>
<a id="说明-7"></a>

优化日志处理。

## [6.0.5] - 2026-06-17

<a id="修复-3"></a>
<a id="变更-17"></a>

优化资源加载。

## [6.0.4] - 2026-06-16

<a id="变更-18"></a>
<a id="说明-8"></a>

调整日志输出。

## [6.0.3] - 2026-06-15

<a id="修复-4"></a>
<a id="说明-9"></a>

优化按广告形式安装时的头文件兼容性。

## [6.0.2] - 2026-06-15

<a id="修复-5"></a>
<a id="说明-10"></a>

完善隐私清单与资源交付。SwiftPM 接入须按该版本指南添加隐私清单。

## [6.0.1] - 2026-06-15

<a id="新增-9"></a>
<a id="说明-11"></a>

新增 CocoaPods 按广告形式安装与 SwiftPM 接入，提供真机和模拟器切片。

SwiftPM 接入须在 App target 添加 `-ObjC`，并按该版本指南加入资源。

## [6.0.0] - 2026-06-12

<a id="变更-19"></a>

升级广告 API，提供开屏、Banner、插屏、信息流与激励视频接口。

统一请求与展示配置，更新接入示例；该版本为真机 arm64 framework。

## [5.5.1] - 2026-04-14

<a id="修复-6"></a>

优化请求处理。

## [5.5.0]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.5.0)

## [5.4.8]

修复部分场景下无法获取自定义窗口的问题。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.4.7]

修复部分场景下无法获取自定义窗口的问题。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/c2f1c1b4d1a65ccf1fbbc2bead21615a6d02a351/README.md)

## [5.4.6]

修复部分场景下无法获取窗口的问题。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.4.5]

调整广告点击提示，完善回调说明。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.4.4]

调整广告点击提示，完善回调说明。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/a7721b22371cd41d3e32c09655cab23d3e1d4595/README.md)

## [5.4.3]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.4.3)

## [5.4.2]

调整广告点击提示，完善回调说明。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/c66d6c2507e6b37593e9dc740440d3ee31759cf6/README.md)

## [5.4.1]

调整广告点击提示，完善回调说明。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/ec1564728c56b18856967142e5a737b229e1b54b/README.md)

## [5.3.1]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.3.1)

## [5.3.0]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.3.0)

## [5.2.11]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.2.11)

## [5.2.10]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.2.10)

## [5.2.7]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.2.7)

## [5.2.6]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.2.6)

## [5.2.5]

新增免除广告按钮，提供模拟器调试库。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.2.4]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.2.4)

## [5.2.3]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.2.3)

## [5.2.2]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.2.2)

## [5.2.1]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.2.1)

## [5.2.0]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.2.0)

## [5.1.3]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.1.3)

## [5.1.2]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.1.2)

## [5.1.1]

新增开屏广告定制素材回调。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.1.0]

开屏广告新增广告方标识。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.0.9]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.0.9)

## [5.0.8]

SDK 改为静态库。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.0.7]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.0.7)

## [5.0.6]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/5.0.6)

## [5.0.5]

进一步减小 SDK 包体积。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.0.4]

减小 SDK 包体积。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.0.3]

优化摇一摇交互。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.0.2]

原生广告新增可选参数 `jumperViewController`。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/5.5.0/README.md#sdk版本发布记录)

## [5.0.1]

提供 SDK 接入示例。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/9ed638c61534aac5c9a23cce631450ee5f093128/README.md)

## [5.0.0]

开始支持 CocoaPods 接入。 [历史说明](https://github.com/LJMcarryu/IFLYADLib_iOS/blob/f46fc77d9201f5b81fa0b2b2c9a693cad2a91de6/README.md)

## [4.5.3]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/4.5.3)

## [4.5.2]

[查看版本标签](https://github.com/LJMcarryu/IFLYADLib_iOS/tree/4.5.2)

<a id="更早版本"></a>

[6.2.3]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.2.3
[6.2.2]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.2.2
[6.2.1]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.2.1
[6.2.0]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.2.0
[6.1.0]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.1.0
[6.0.14]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.14
[6.0.13]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.13
[6.0.12]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.12
[6.0.11]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.11
[6.0.10]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.10
[6.0.9]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.9
[6.0.8]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.8
[6.0.7]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.7
[6.0.6]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.6
[6.0.5]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.5
[6.0.4]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.4
[6.0.3]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.3
[6.0.2]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.2
[6.0.1]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.1
[6.0.0]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.0.0
[5.5.1]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/5.5.1
[6.3.5]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.3.5
[6.3.1]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.3.1
[6.3.0]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.3.0
[6.2.4]: https://github.com/LJMcarryu/IFLYADLib_iOS/releases/tag/6.2.4
