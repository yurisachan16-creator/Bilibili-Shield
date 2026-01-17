# Bilibili-Shield 故障排查（画质解锁/卡顿）

## 1. 先判断是不是“服务端限制”而不是脚本问题

在未登录的视频页打开 Console，执行：

```js
window.player?.getQuality?.()
```

```js
window.player?.getSupportedQualityList?.()
```

- 如果支持列表里本来就没有 64/80 等更高 qn，只剩很低的 qn，那么结论通常是：当前账号/环境被服务端限制，脚本无法凭空拿到更高画质。

## 1.1 移动端页面（m.bilibili.com）特别说明

- 移动端页面经常不暴露桌面端的 `window.player` 对象，因此脚本可能显示 `no-player` 或 `mobile-no-player`。
- 如果你之前“未登录可 1080P”是在桌面端实现的，请优先用：
  - `https://www.bilibili.com/video/BV...`
  进行验证与排查（把 `m.` 改成 `www.` 即可）。

## 1.2 “显示 1080P 但写着 登录即享”说明

- 播放器菜单里如果出现类似“1080P 高清（登录即享）”，通常表示：服务端只给未登录用户下发 360P/480P 之类的清晰度，1080P 需要登录后才能真正切换。
- 这种情况下可能出现：播放器 `supported` 列表里仍包含 80/64 等 qn，但 `playurl.quality` 一直是 16/32，脚本无法让服务端下发更高画质流。
## 2. “播 1 秒停 1 秒 / 频繁暂停”的常见原因

### 2.1 播放流请求被拦截/改写

典型表现：
- Network 面板里视频流（dash/m4s/playurl）出现 403/412/跳转到错误页
- Console 出现大量红色报错
- 视频 `readyState` 正常但频繁 `waiting/stalled/pause`

处理建议：
- 临时禁用所有与 B 站相关的扩展/脚本（例如“镜像/加速/解锁/去广告/播放器增强”类），只保留一个脚本测试。
- 关闭代理/抓包/重写 Host 的工具后再试。

### 2.2 脚本内“防音画不同步”导致额外 pause/play 干扰

处理建议：
- 在脚本面板关闭“防音画不同步”后刷新页面。

## 3. 在脚本面板自检画质状态

打开“解锁”页签，查看“画质状态”：
- 当前Qn：播放器当前质量 qn
- 支持列表：播放器报告的可选质量列表（原始输出会被截断）
- 偏好Qn/请求Qn/结果Qn：脚本本次尝试的目标与结果
- 状态：`applied` / `not-applied` / `unstable-playback` 等
- playurl：最近一次 playurl 请求的状态码、`quality` 与 `accept_quality`

如果状态经常变成 `unstable-playback`，建议先按 2.1 排查冲突与拦截。

## 4. 采集信息给开发者（最有用）

复制以下结果即可：

```js
copy({
  href: location.href,
  q: window.player?.getQuality?.(),
  supported: window.player?.getSupportedQualityList?.(),
  mediaInfo: window.player?.getMediaInfo?.(),
  shieldDiag: window._biliShieldQualityDiag,
})
```
