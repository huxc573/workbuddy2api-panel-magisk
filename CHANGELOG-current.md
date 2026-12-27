**本模块 26.12.28_1**　发布于 02:59 UTC+8

**上游 2026.12.27.2326 的改动**

* fix(server): 流尾校验工具调用参数完整性，半截 JSON 记 interrupted 并单列归类
* fix(panel): 覆盖导入时保留本地备注，本地为空才采用备份值
* fix(server): 非流式/伪流式聚合也认异常 finish_reason，不再一律记 success
* fix(server): 合并同一账号并发的网关 401，窗口内只求证一次、只计一次
* fix(panel): 归档记逻辑状态、事件结果按 outcome 判成功（SSE 已提交 200 后失败不再算成功）
* fix(upstream,panel): 设备令牌文件优先且 1 分钟缓存；登录 auth/token 带 X-Device-Token 并入盘
* fix(upstream,panel): 设备令牌上限 1KB→4KB（真机 v3 约 1.2KB）并校验仅可见 ASCII
* feat(upstream,panel): X-Device-Token 社区方案全量：内存推送 API、按号目录、intl 开关、配置热生效与供给脚本
* feat(upstream): 内置可选设备令牌供给器（本机官方 turing-sdk，默认关）与 SDK native-only 回落

详情点击打开后，查看更新记录。
