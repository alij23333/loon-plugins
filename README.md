# Loon 去广告插件

基于实测抓包整理的 Loon 插件，纯本地规则，不依赖远程脚本。每条规则都在真机流量上回放验证过。

## 插件列表

| App | 插件 | 适合 | 导入链接 |
| --- | --- | --- | --- |
| 网易云音乐 | **纯听歌版** `NeteaseMusicPure.plugin` | 只用来听歌，其他功能都不要 | `https://raw.githubusercontent.com/alij23333/loon-plugins/main/NeteaseMusicPure.plugin` |
| 网易云音乐 | 去广告版 `NeteaseMusicAdBlock.plugin` | 只去广告和推广位，保留云贝、动态等功能 | `https://raw.githubusercontent.com/alij23333/loon-plugins/main/NeteaseMusicAdBlock.plugin` |
| 知乎 | `ZhihuAdBlock.plugin` | 去广告并精简界面 | `https://raw.githubusercontent.com/alij23333/loon-plugins/main/ZhihuAdBlock.plugin` |
| 随手记 | `SuishoujiAdBlock.plugin` | 去广告和首页推广 | `https://raw.githubusercontent.com/alij23333/loon-plugins/main/SuishoujiAdBlock.plugin` |
| 哔哩哔哩 | `BilibiliAdBlock.plugin` | 去广告（含播放页 protobuf）、课堂、竖屏视频和播放页推荐 | `https://raw.githubusercontent.com/alij23333/loon-plugins/main/BilibiliAdBlock.plugin` |
| 闲鱼 | `XianyuAdBlock.plugin` | 去开屏和首页广告 | `https://raw.githubusercontent.com/alij23333/loon-plugins/main/XianyuAdBlock.plugin` |
| 米家 | `MijiaAdBlock.plugin` | 去开屏和商城 | `https://raw.githubusercontent.com/alij23333/loon-plugins/main/MijiaAdBlock.plugin` |

网易云的两个插件选一个启用即可，不要同时开。

## 导入方法

1. 打开 Loon，进入「配置」→「插件」，点「+」，粘贴上面的导入链接。
2. 在「配置」→「MITM」里开启 MITM，生成并安装证书。
3. 到 iPhone 的「设置」→「通用」→「关于本机」→「证书信任设置」，打开 Loon 证书的完全信任开关。

## 网易云音乐

基于网易云音乐 9.6.05（2026-10-19）抓包。

**纯听歌版**拦截：开屏（实时 + 预下载）与信息流广告、推广位与弹窗、云贝 / 积分 / 商城 / 打榜、动态 / 笔记 / 直播 / 演出、播客 / 听书（页面置空，顶部的「播客」「听书」标签是 App 内置的，去不掉）、会员营销页面、搜索热词、数据上报。保留播放、歌单、搜索、每日推荐、歌词、评论和收藏，会员身份与音质不受影响。

**去广告版**只拦广告接口和推广位，刻意不拦 `ad/listening`（云贝中心）和 `ad/power`（打榜助力）。

注意：
- 新版大量接口迁到了 `/xeapi/`，规则同时覆盖 `/eapi`、`/xeapi`、`/weapi`、`/api`。
- 第三方开屏素材改由阿里 CDN 和普通封面 CDN 下发，只靠域名屏蔽拦不住，必须拦接口。
- `/eapi/batch` 把多个接口打包在加密请求体里，Loon 无法按内容区分，这部分推广拦不掉。

## 知乎

基于知乎 11.10.0（2026-10-19）抓包。

拦截内容：
- 开屏（预下载 `launch_v2`、实时 `real_time_launch_v2`，以及兜底的穿山甲、优量汇 SDK）
- 首页顶部横幅、浮层视频、话题推广气泡、回答 / 文章底部广告、广告上报
- 点开回答后下滑出现的回答流（整体去掉）
- 关注动态、搜索「猜你想搜」、搜索框轮播词里的商业条目（只删广告条目）
- 首页顶部标签只留关注 / 推荐 / 热榜；搜索去掉小说、论文、知识标签
- 回答页悬浮搜索词、相关搜索、圈子卡片（保留热评预览）；评论区「大家在讨论」
- 我的页面盐选续费卡和会员入口；直答「看山」推荐气泡

## 随手记

基于随手记 13.2.56（2026-10-19）抓包。

拦截内容：
- 随手记自家广告引擎（`tg.feidee.com`）和第三方旺脉广告 SDK（`adwangmai.com`、`66mobi.com`）
- 运营位：首页角标、公告、推荐、活动提示
- 首页「记账攻略」里的会员特惠、福利推广和广告位（保留攻略文章）
- 行为日志上报

注意：
- 抓包用的是免广告会员账号，服务器本来就不下发自家广告，所以广告接口只验证到「被拦截」，没见过非会员的广告长什么样。非会员如果还看到广告，欢迎提 Issue。
- 随手记大部分请求不走系统代理，抓包需要用 VPN（WireGuard）方式。

## 哔哩哔哩

去广告部分基于 [kokoryh/Sparkle](https://github.com/kokoryh/Sparkle) 的「哔哩哔哩增强」（GPL-3.0），protobuf 脚本直接引用上游，随上游更新；在此基础上叠加本仓库原有的功能。接口已对照 9.22.0 安装包核验。

拦截内容：
- 上游：开屏、首页/直播/搜索/动态里的广告，**播放器下方的广告卡**（解 gRPC protobuf 处理），暂停广告面板、播放结束页、青少年模式弹窗、会员推广、置顶评论广告，以及空降助手、CDN 优化等可选功能（在 Loon 插件参数里开关）
- 本仓库叠加：首页推荐删除课堂课程和竖屏视频；竖屏流（`/x/v2/feed/index/story`）整条拦掉；播放页相关推荐（`View/AIRelateAsync`、`View/RelatesFeed`）整体置空；新增 `receive-activity` 活动横幅
- 强制 `bilibili.com`、`biliapi.net`、`biliapi.com` 不走 QUIC：9.22.0 的播放页 gRPC 走 `grpc.biliapi.net`，以前只挡了 `bilibili.com`，导致 gRPC 规则在新版里静默失效

注意：
- 不要和 kokoryh 的原插件同时启用，会重复处理。
- 播放页推荐列表开头几条随播放页数据一起下发，上游脚本只删其中的广告，正常推荐可能还会剩几条。
- 竖屏视频是直接删除，不是改成普通播放页打开（改写会闪退）。
- 上游插件会把「我的」页显示改成大会员，本插件没有合并这一条。

## 闲鱼

基于闲鱼 7.28.50（2026-10-20）抓包。

拦截内容：
- 开屏广告：实时接口 `splash.ads` 和预下载素材接口 `splash.async.ads`
- 首页信息流里的效果广告卡（`fish_home_advertise_card_d4`），只删广告，商品卡不动
- 广告曝光与归因上报、阿里妈妈广告监测（`tanx.com`）
- 阿里调度服务器 amdc：拦掉后 App 只能走普通 HTTPS，防止请求绕过 MITM 导致开屏照出

注意：
- 只删广告，不碰首页商品、搜索、同城、商品详情页等正常内容。商品详情页的「为你推荐」在抓包里没有广告，所以没有处理。
- 装插件前已缓存的开屏素材还会出现几天，想立刻清掉就删除重装闲鱼（重装后先确认插件已开启再打开）。
- 抓包时闲鱼处于未登录状态，登录后如果出现新的广告位，欢迎提 Issue。

## 米家

基于米家 11.8.705（2026-10-20）抓包。

拦截内容：
- 开屏：拦截活动配置接口 `getactivityconfig`（开屏 / 活动弹窗素材来源），并把运营总开关里的启动页开关（`screenLoadSwitch`、`startSwitch`）改成 0
- 首页轮播运营位
- 商城：清空商城页内容，以及首页悬浮挂件、底部浮层等商城推广位
- 有品统计上报

注意：
- 底部的「商城」tab 是 App 内置的，去不掉，点进去是空白页。
- 米家的开屏本身按闲置时长控制，时有时无。实测重开几次都没出现，但隔一段时间再打开才能完全确认。
- 设备控制、场景、摄像头等功能不受影响。

## 通用注意事项

- **QUIC 必须拦**：所有插件已内置。QUIC 流量无法被 MITM，不拦的话路径规则会全部失效。
- **开屏广告会预下载**：App 会在 WiFi 下提前缓存好几天的开屏广告，开启插件后已缓存的可能还会出现几天。想立刻清空就删除 App 重装，重装后先确认 Loon 插件已开启再打开 App。
- 规则来自安卓端抓包，iOS 端接口大体一致；遇到页面异常可以提 Issue。

## 致谢

部分规则参考了 [Thelongdarkorg/loon-plugins](https://github.com/Thelongdarkorg/loon-plugins)。
