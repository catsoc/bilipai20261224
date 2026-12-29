# feat(cast): Google Cast 投屏带上 AI 字幕、分P自动接续，并修复投屏连接不稳定

## 为什么

投屏到 Chromecast 时，手机上开着的 B 站 AI 字幕不会出现在电视上；多 P 视频播完一P后电视停住，不会接着播下一P。另外，在设备列表里点选设备后，偶尔会提示「未找到 Google Cast 设备」或没有反应。

## 改了什么

**字幕**
- 本地代理新增 `/subtitle/<key>.vtt`：把手机已下载的字幕（B 站 AI 字幕、用户导入的字幕）转成 WebVTT，带 CORS 头提供给接收端。只提供 App 登记过的字幕，不代下载任意地址。
- 有字幕时直接发送 `RemoteMediaClient.load(MediaLoadRequestData)`：媒体带文本轨、`STREAM_TYPE_BUFFERED`、字幕样式，要显示的那条放在请求本身的 `activeTrackIds`。默认接收端会忽略队列项里的 `activeTrackIds`，而 `RemoteCastPlayer` 只用队列方式载入，所以不经过它。
- 带字幕时接收端要求媒体流也有 CORS 头，B 站 CDN 直链改走本地代理。
- 电视字幕跟随手机 CC 开关与语言切换（`setActiveMediaTracks`）。
- `CastPluginApi` 新增 `subtitles`、`activeSubtitleId`、`supportsSubtitles`、`selectSubtitle()`，只有 Google Cast 插件声明支持；DLNA 行为不变。

**分P自动接续**
- `CastEndDetector`：接收端回报 `IDLE/FINISHED`，或清空媒体状态时上次进度已到片尾，即判定播完，并保持到下一次投送（播完的状态往往只回报一次）。`CastPluginPlaybackState` 新增 `isEnded`。
- `CastPartAutoNext`：播完后在页面之外直接投下一P，沿用电视上的字幕语言；手机锁屏时页面不会重组，所以不能放在页面里。播放页可见时只跟随电视切换分P，不会重复投送。遵循「播完暂停」「单个循环」设置。
- `CastKeepAliveService`：投屏期间以 `mediaPlayback` 前台服务保持进程、CPU 与 Wi-Fi，因为电视经由手机的本地代理取流；没有投屏后自行停止。

**连接稳定性**
- 设备列表关闭时会停止搜索并清空设备缓存，而连接要等取完播放地址才开始，此时设备可能已从 MediaRouter 移除，`select()` 被忽略。连接前改为重新搜索并等待设备出现（最多 8 秒），不再清空缓存。
- 「刷新」按钮重新登记回调：mediarouter 只做 30 秒主动扫描（`MediaRouterActiveScanThrottlingHelper.MAX_ACTIVE_SCAN_DURATION_MS`），原来的刷新只重读列表。
- 等待 Cast 会话的时间由 10 秒放宽到 20 秒。

## 测试

- 新增 `CastSubtitleTest`（7 项）与 `CastAutoNextPolicyTest`（6 项），全部通过。
- `GoogleCastPlaybackControllerTest`（6 项）与 `VideoPlayerOverlayDexContractTest.backdropSlot_capturesOnlyStateAndActions` 在未修改的 main 上同样失败，与本 PR 无关。
- 真机：Chromecast 第三代 ○○（待填写实测结果）。

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01R6s7L4FKyx9tq16ZDhZsHK
