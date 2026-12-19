**本模块 26.12.19_1**　发布于 10:25 UTC+8

**上游 2026.12.19.1002 的改动**

* autobot: 这 PR 只干一件事：每次余额刷新结束后，把 3 天内要过期的积分批次汇总成一条消息推出去，别再让积分到期当天悄悄作废。
* fix(server): add toolonly_enabled switch and exempt SendToUser delivery-tool agents from synthetic nudges
* fix(panel): 补回 tokenUnitStyle 与 zhTokenUnits 声明并修复顶层 smoke 测试
* feat(panel): 桌面侧栏可收起为 64px 图标栏
* feat(pool): 新增今日到期积分优先清仓硬路由开关

详情点击打开后，查看更新记录。
