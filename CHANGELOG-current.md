**本模块 26.12.26_1**　发布于 04:43 UTC+8

**上游 2026.12.25.2259 的改动**

* docs: 合作伙伴节增加爱发电赞助入口 + GitHub FUNDING 文件
* chore(autobot): 移除 404 的 changexbc/workbuddy-switch，补录 17 个活跃相关仓
* fix(upstream): messages[].content null/缺失/[] 归一为空串；模型目录探测首号失败顺延下一号
* feat(proxypool): 代理池支持 Cloudflare WARP 节点（warp://，进程内 wireguard-go 隧道）
* fix(upstream): 跟版 CN 5.13.2 / GL 5.13.4 与 5.13.x 真机头集（X-Auth-Method/X-Userinfo/X-Agent-Core/X-Feature-Module、8 段 baggage、RPC 全链路 X-Device-Token）；chat UA 两版统一两段驼峰；夹具换 2026-12-25 双版本真机抓包
* fix(upstream): 出站 chat body 补齐客户端形态字段 cache_retention / reasoning_summary / extra_vars（依据 5.13.x 双版本真机抓包与 cli 包静态实现）

详情点击打开后，查看更新记录。
