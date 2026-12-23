**本模块 26.12.24_1**　发布于 02:01 UTC+8

**上游 2026.12.23.2316 的改动**

* fix(responses): add message phase, unique item IDs, and empty id/call_id fallbacks
* fix(models): deduplicate paid variants already present in main catalog
* feat(panel): 积分到期分布改为账号 × 剩余天数矩阵
* feat(pool): 到期积分优先清仓硬路由支持 1~7 日窗口
* fix(panel): 补齐清仓窗口 4/5/6 下拉选项
* feat(server): 根路径重定向到面板页
* feat(panel): 模型与档位页每行模型 ID 后新增复制图标按钮
* fix(panel): 顶部积分汇总排除已禁用账号的冻结到期桶
* feat(panel): 错误汇总按时间窗口聚合与归因，确认状态改服务端存储
* feat(panel): 代理池支持出口信息、地区分组与固定地区绑定
* feat(cachestat): 按模型统计缓存有效期并智能设定会话粘性 TTL

详情点击打开后，查看更新记录。
