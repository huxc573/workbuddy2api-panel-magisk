**本模块 26.12.16_1**　发布于 20:42 UTC+8

**上游 2026.12.16.1225 的改动**

* feat(panel): 记录真实限流事件并区分上游/本地来源
* feat(panel): 配置页补齐额度扫描控件，修正热生效与重启提示
* feat(panel): 账号备注存服务端，全站账号名优先显示备注
* fix(panel): 没写备注的账号回落到服务端昵称，不再各页面各拼 uid8
* autobot: 给每个账号加了一道「两次出站之间的最小间隔 + 随机抖动」，默认关闭，不配就跟现在完全一样。
* autobot: 这个 PR 加了 models.routes：一张按顺序命中的路由表，把客户端发的裸模型名钉到 cn / global 指定的域，或者改名叫另一个模型；带 override_catalog 的规则连目录里已有的同名模型也照
* autobot: 这 PR 给「保留积分」加了一档按账号的阈值，另外给 MCP 加了两个只读预检工具（查积分余额、查模型额度余量）。
* autobot: 这个 PR 把 Codex 指令的首句整句换成中性句，并给面板加了一个只解冷却、可以按模型解的入口。
* autobot: 上游在 usage 里给 "cached_tokens": null 时，本仓把这个 null 原样塞回 response.completed，Codex 按 i64 反序列化直接报 invalid type: null,
* autobot: 这个 PR 让客户端可以用 X-BuddyHub-Session-ID 这个请求头告诉我们「这是同一个会话」，压缩上下文后会话键不再漂移；同时全池某模型被额度挡住且 10 分钟内等不到恢复时，429 响应体里多带 retr
* autobot: 这 PR 让网关在被上游 11-128「请求被拦截，请重新发送」拦下时，先用同一个账号、同一份 body 自己重发两次（间隔 400ms、800ms），还不成就直接把这个上游原文回 400，不再把健康号丢进 600 秒软冷
* autobot: 这个 PR 加了伪流式：流式请求先把上游整段回答收完，成功再一次性合成 SSE 发出去，断流和空完成就都发生在客户端零内容阶段，可以换号重试。
* autobot: 这个 PR 让 billing 请求在主域回 401 时换到同族另一个域再试一次，只认「401 + 判 session 失效」这一种形态，其它错误照旧立刻返回。
* autobot: 这个 PR 做两件事：给本机页面放开跨域读取，让 Anthropic 的 models.list() 能解析 /v1/models。
* autobot: 给网关补上「单账号每日积分预算」：pool.daily_credit_limit 默认 0（关），某个号当天烧到上限就不再给它派单，次日 0 点（北京时间）自动回池，/panel/api/overview 和 /statu
* autobot: 三件事：非流式把「HTTP 200 + 流里夹错误帧」从 200 空成功改成罚号换号；流式把换号窗口从第一个 data 帧延到第一段正文（role 帧先攒着不写）；余额刷新按活跃/空闲分档，同一 realm 连续 429
* autobot: 给 /v1/responses 补上有状态：带 store=true 的请求会留一份档案，带 previous_response_id 的请求会把上一轮 input/output 拼回本轮，另外开了 GET、DELETE、
* autobot: 这个 PR 让面板能回答「这一次对话花了多少」：网关把请求里已经算好的会话键写进归档，再按会话键把同一次对话的请求、token 和积分加总，用新接口 GET /panel/api/usage/conversations 给
* autobot: 面板上的「测试」以前只要模型开口说话就算过，现在要求它真的按 WorkBuddy 的干活方式调一次 Read 工具，干不了就判不可用。
* autobot: 面板加了一个「客户端接入」页：选客户端，生成它该改的文件路径和可以直接粘贴的配置片段。
* autobot: CN 签到在活动明确结束后不再空发写请求；账号导入能直接吃单键 token（静态 API Key），导出的备注也能跟着搬回来。
* autobot: 这个 PR 给账号导入导出补了 ZIP 打包、逐条勾选、按号子集导出，导入前还会在 auth_dir 同级留一份批次备份，导错了能按 backup_id 整批回滚。
* feat(panel): 记住账号池的鉴权状态筛选（首访仍为全部）
* feat(panel): 到期提醒单列禁用/暂停账号，不再计入合计
* fix(panel): 分组筛选加空池守卫，一次空快照不再清掉选中值
* feat(panel): 状态筛选新增「已暂停选号」，禁用号统一归「其它禁用」
* feat(panel): 到期提醒分三档（可用 / 已暂停 / 已禁用），暂停号仍计入合计
* feat(panel): 账号池多选 + 批量暂停 / 恢复选号 + 「只留已选，其余暂停」
* fix(server): record explicit SSE abort as a stream failure
* fix(upstream): 余额聚合只统计积分包，不计入资源点包

详情点击打开后，查看更新记录。
