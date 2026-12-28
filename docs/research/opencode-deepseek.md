# Taiji 通过 OpenCode Go 调用 DeepSeek

核实于 2026 年 12 月 28 日。对应 [OpenCode 能否为 Taiji 直接提供支持工具调用的 DeepSeek 模型？](https://github.com/YoukouTenhouin/Taiji/issues/5)

**个人编码场景有官方接入路径。** Taiji 可以直接向 OpenCode Go 发送模型请求，自行决定上下文、工具执行和后续请求。OpenCode 明确支持其他编码客户端，并给出接入地址和会话要求。此次仅核对公开文档、匿名模型目录和官方客户端源码，未登录模型服务、调用推理或产生消费。具体账号权益和工具往返仍待实测。[OpenCode Go 使用范围](https://opencode.ai/docs/console/go/#where-can-i-use-it) · [其他客户端接入](https://opencode.ai/docs/console/harnesses/)

## 区分三种计费路径

| 接入路径 | Chat Completions 地址 | 模型与费用 |
| --- | --- | --- |
| [OpenCode Go](https://opencode.ai/docs/console/go/) | `https://opencode.ai/inference/go/openai/v1/chat/completions` | [Go 目录](https://opencode.ai/inference/go/v1/models)列出 `deepseek-v4.1-flash`、`deepseek-v4.1-flash-fast`、`deepseek-v4-pro`。Go、Go Plus、Go Teams 均有覆盖，额度随计划与模型变化。 |
| [OpenCode Console 按量计费](https://opencode.ai/docs/console/models/) | `https://opencode.ai/inference/openai/v1/chat/completions` | [按量目录](https://opencode.ai/inference/v1/models)还列出 `deepseek-v4.1-flash-ultra-fast`。付费请求使用工作区余额。免费聊天模型如 `deepseek-v4.1-flash-free` [限 OpenCode 客户端，第三方会收到 403](https://opencode.ai/docs/console/api/inference/#authentication)。 |
| [DeepSeek 直连](https://api-docs.deepseek.com/) | `https://api.deepseek.com/chat/completions` | DeepSeek 自己的 API 密钥和余额。当前模型为 `deepseek-flash` 和 `deepseek-v4-pro`，[按其独立价目计费](https://api-docs.deepseek.com/quick_start/pricing/)。 |

旧路径 `/zen` 和 `/zen/go` 分别兼容按量和订阅接入。新配置使用 [OpenCode 推荐的 `/inference` 路径](https://opencode.ai/docs/console/gateways/)。即使模型名相同，切换路径也可能改变费用或数据接收方。

## 会话与账户边界

- 使用订阅所在工作区签发的 [个人 API 密钥](https://opencode.ai/docs/console/api/#personal-api-keys)，以 `Authorization: Bearer <key>` 发送。模型请求可使用 Models only 权限。Go、Go Plus 覆盖订阅者的个人密钥及工作区服务账号密钥，Go Teams 覆盖成员个人密钥，未覆盖服务账号。[Go 用量接口](https://opencode.ai/docs/console/go/#usage)
- [Go 客户端要求](https://opencode.ai/docs/console/go/#where-can-i-use-it)包括典型编码请求、能识别 Taiji 的 User-Agent 和每个对话独立且稳定的 [`x-opencode-session`](https://opencode.ai/docs/console/gateways/#sessions)。若 A、B 都用 Go，应各自保持一个标识。B 换界面或回传工具结果时仍属于同一对话。这个请求头用于路由与缓存，不能替代 Taiji 的会话历史。
- [工作区隐私设置](https://opencode.ai/docs/console/go/#enable-restricted-models)须允许 Global 才可用这组 DeepSeek 模型。OpenCode 标出的 [DeepSeek 零留存协议](https://opencode.ai/docs/console/go/#privacy)按月续签，此次查到的有效期至 2026 年 12 月 31 日，之后须重查。
- [服务条款](https://opencode.ai/legal/terms-of-service)限自身内部使用，限制向第三方提供服务或密钥、自动提取数据及未登录时运行的进程等。[API 文档](https://opencode.ai/docs/console/harnesses/)支持个人编码客户端，未明确说明任意脚本无人值守触发推理的边界。应分别讨论本机消息投递、继续用户发起的任务、后台主动发起新推理。关闭一个窗口本身无法判断服务登录状态。

## 流式工具往返的证据

1. **接入路径。** 三项 [Go 目录记录](https://opencode.ai/inference/go/v1/models)均声明支持工具，推荐 Chat Completions，推理字段为 `reasoning_content`。每项的上下文上限为 1,000,000 token，输出上限为 384,000 token。两个上限不能相加。可按 [目录字段说明](https://opencode.ai/docs/console/api/models/)匿名复核。

   ```sh
   curl -qsSf --max-time 20 https://opencode.ai/inference/go/v1/models |
     jq -r '.data[] | select(.id | startswith("deepseek-")) |
       [.id, .capabilities.tools.supported, .recommended_api, .limit.context,
        .limit.output, .api["chat-completions"].compatibility.reasoning_field] | @tsv'
   ```

2. **流式接收。** [OpenCode 官方客户端](https://github.com/anomalyco/opencode/blob/a8fe768419b218adf18861efc1f11dd5c4de6dad/packages/ai/src/protocols/openai-chat.ts#L1240-L1390)按调用索引和 ID 归并 `delta.tool_calls`，拼接参数片段。[DeepSeek 协议](https://api-docs.deepseek.com/api/create-chat-completion/)用 `finish_reason` 区分工具请求、截断和中断。对 Taiji 可验证的安全条件是只对正常收齐且参数校验与授权均通过的请求执行工具，截断和断流均不得把半截参数当成命令。
3. **结果回传。** [DeepSeek 工具文档](https://api-docs.deepseek.com/guides/tool_calls/)要求保留带 `tool_calls` 的 assistant 消息，紧随其后为每项调用提供一条带匹配 `tool_call_id` 的 tool 消息。若 A 在此时催问 B，这条新消息不能插入工具请求与对应结果之间。[OpenCode 序列化实现](https://github.com/anomalyco/opencode/blob/a8fe768419b218adf18861efc1f11dd5c4de6dad/packages/ai/src/protocols/openai-chat.ts#L578-L661)也保留调用及结果关联。
4. **推理历史。** [DeepSeek 思考模式](https://api-docs.deepseek.com/guides/thinking_mode/)要求携带 `tools` 时在后续请求中完整回传先前的 `reasoning_content`，包括没有调用工具的轮次，遗漏可导致 400。对 Taiji 而言这是供应商协议状态，和发给 A 的协作消息应分别处理。以上说明了上游要求及客户端处理方式，仍需实测 Go 链路的多轮往返。

## 如何验证费用与失败行为

- [Go 额度](https://opencode.ai/docs/console/go/#usage-limits)由多个付费模型共享，有五小时、每周和每月限制。超额时 [Use balance](https://opencode.ai/docs/console/go/#usage-beyond-limits) 可触发余额扣费，Go Teams 默认开启。若目标是只用订阅，试用前先确认已关闭该选项。只看请求 URL 无法证明费用来源。
- [Go 用量接口](https://opencode.ai/docs/console/go/#usage)为 `GET https://opencode.ai/inference/go/v1/usage`。区分 401 密钥无效、403 未覆盖及各用量窗口的 `rate-limited` 与 `resetsAt`。流式请求设 `stream_options.include_usage` 后核对 [最终用量块](https://opencode.ai/docs/console/api/inference/#cost)的 `usage.opencode.billing_source`、`usage.cost` 和 `usage.opencode.allowance`。流中断缺少记录时应标为费用未知。
- [DeepSeek 直连错误表](https://api-docs.deepseek.com/quick_start/error_codes/)中 429 表示限速，503 表示服务过载。Go 网关的状态码和错误体需单独核实。重试模型请求前须检查工具执行记录，以免重复修改文件。

后续若获准使用账号，最小验证可用一次只读工具查询。让 B 请求工具、切换客户端、回传工具结果并继续追问，核对调用 ID、历史、稳定会话标识和计费来源。另用本地录制的无敏感数据样例模拟断流、重复调用和额度耗尽，验证是否会重复执行或静默改用其他付费路径。
