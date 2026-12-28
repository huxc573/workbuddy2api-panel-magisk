**本模块 26.12.28_2**　发布于 20:01 UTC+8

**上游 2026.12.28.1626 的改动**

* fix(upstream): 先写回再通知，避免宽限期内重复提交已轮换的刷新凭据
* fix(pool): 换凭证后重算规则快查表，global 号重启不再沿用 cn 的白名单
* fix(server): tokensPerSecond 增加生成窗口可信度守卫（fix #445）
* feat(usage): DeepSeek 官网价折算（100 积分 ≈ 官网价 / 1 亿 Token ≈ 官网价 / 按模型官网成本）+ /status 今日积分消耗 + 用量页 UI 修正
* fix(upstream,panel): 设备令牌长度上限改可配置（默认 64KiB），推送 body 上限动态跟随（fix #441）
* feat(pool): 到期积分两层选号（issue #435）

详情点击打开后，查看更新记录。
