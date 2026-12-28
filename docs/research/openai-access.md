# OpenAI 订阅与 Taiji 的工具调用循环

2026-12-28 核实，针对[个人本机运行的 Taiji 能否自管推理和工具调用](https://github.com/YoukouTenhouin/Taiji/issues/4)。本次查阅官方文档、条款和公开源码，未登录 OpenAI 账号或发出推理请求。

**有官方直连路径。** 符合条件的 Plus 或 Pro 用户可以在 Sign in with ChatGPT（SIWC）登录时另行授权 ChatGPT plan usage。Taiji 可直接调用公开的 Responses API，自己决定上下文、工具执行和后续请求，无需启动 Codex 或配置 API 密钥。官方列明了本机个人项目和开源项目的适用范围。仅登录、未授予用量权限时不能推理，也不能读取 ChatGPT 中的历史对话。[官方 Cookbook](https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt) · [接入资格和权限](https://developers.openai.com/siwc/quickstart) · [本机接入概览](https://developers.openai.com/siwc/token-sharing-open-source)

## 三种路径的分工和用量

| 接入路径 | 谁决定下一步 | 授权与用量 |
| --- | --- | --- |
| [SIWC 直连 Responses](https://developers.openai.com/siwc/token-sharing-open-source/models-and-inference) | Taiji 选择模型、解释输出、调用工具、组织下次输入 | OAuth 授权的 ChatGPT 用量，受账户、工作区和应用限制。用户可在 [ChatGPT 设置](https://developers.openai.com/siwc/token-sharing-open-source/profiles-and-sessions)管理 |
| [Codex app-server 的 SIWC 配置](https://developers.openai.com/siwc/token-sharing-open-source/codex-app-server) | Taiji 通过标准输入输出发起线程与回合，Codex 处理内部循环和本地线程 | 在此配置下仍受 [SIWC 限制](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations)。Taiji 管理令牌更新，环境变量方式需要重启子进程并恢复线程 |
| [独立 API 项目](https://developers.openai.com/api/docs/guides/chatgpt-api-credits) | Taiji 也可直接控制 Responses 循环 | 项目 API 密钥按 API 组织计费。符合条件且已领取的赠送 API 额度独立核算，用完后可能继续扣已购额度。该渠道还可调用 Images API |

## 两个会话同时工作时的约束

1. **登录与会话身份分开。** 每台安装环境保留稳定的 `ext_agent_host_id`。首次以 Taiji 的真实名称和 `dynamic_agent_client` 发起浏览器 OAuth，使用 PKCE、独立的 `state` 与 `nonce`、`127.0.0.1` 回调。校验回调，保存获发的 `client_id` 后用它换取令牌，并验证 ID 令牌。请求身份范围及 `offline_access resource.invoke chatgpt.tokens.use.direct`，仅在实际获授 `chatgpt.tokens.use.direct` 后启用订阅推理。[注册与登录](https://developers.openai.com/siwc/token-sharing-open-source/sign-in) · [官方授权实现](https://github.com/openai/sign-in-with-chatgpt-devkit/blob/0a36fefeb913055c8c7a1a29b63d82b96b2e841a/packages/local/src/oauth.ts)
2. **共享授权需要协调刷新。** 注册绑定账号与工作区。会话 A、B 及不同界面使用同一授权时，同一令牌集必须串行刷新，原子保存轮换结果。令牌只在用户控制的本机受保护存储中持久化，避免进入消息、日志和工具上下文。登出时停止请求、尝试撤销并清除本机令牌。[账号与会话](https://developers.openai.com/siwc/token-sharing-open-source/profiles-and-sessions) · [SIWC 条款第 1 节](https://openai.com/policies/sign-in-with-chatgpt-terms/)
3. **收信与使用额度分别判断。** 请求限于已连接应用，须来自本人活动或明确授权的自动化，后台使用须事先取得明确同意。不得替其他用户处理请求、共享或轮换账户规避限制、向其他工具提供通用 API 中转，或要求用户另行付费才能在应用中使用 SIWC。[SIWC 条款第 2、3.1 节](https://openai.com/policies/sign-in-with-chatgpt-terms/) 据此，脚本向 B 投递构建结果、A 转交请求、关闭 GUI 后继续推理都需要检查授权范围。收到一条消息本身不足以证明已获后台使用授权。

## 一次本地工具调用怎么闭环

- **选择模型。** 用当前授权的访问令牌请求 `GET https://api.openai.com/v1/models`。从 `models` 中显示 `visibility=list` 的项目，用选定的 `slug` 请求推理。切换账号后刷新目录。[模型与推理](https://developers.openai.com/siwc/token-sharing-open-source/models-and-inference)
- **请求和历史。** 用同一 Bearer 令牌调用 `POST https://api.openai.com/v1/responses`。HTTP 要求 `stream: true` 和 `store: false`，每次在 `input` 数组提供必要历史，使用 `instructions` 或 developer 消息。省略 `previous_response_id`、`conversation`、`background`、`multi_agent`、`max_tool_calls` 等不支持的字段。WebSocket 续接只在同一已认证连接内有效。因此 Taiji 需要自己管理长期会话、并行协作和重启恢复。[预览限制](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations)
- **声明工具。** 按 [SIWC 约束](https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations)将函数或自定义工具组织为命名空间，或通过 `additional_tools` 输入项提供。可用本地工具表达文件、命令、发消息等操作。此路径不提供托管生图、文件搜索、Code Interpreter、原生电脑操作、托管 MCP 或 `tool_search`。网页搜索另受模型和账号策略限制。
- **读取完整结果。** 消费 SSE，文本增量供界面显示。即便已收到文本或参数片段，也要检查终态，只有 `response.completed` 才表示本次推理成功。失败、未完成和断流要分别处理。官方开发包示例聚合的是文本，Taiji 还需处理结构化工具调用。[流式推理约定](https://developers.openai.com/siwc/token-sharing-open-source/models-and-inference) · [官方流处理实现](https://github.com/openai/sign-in-with-chatgpt-devkit/blob/0a36fefeb913055c8c7a1a29b63d82b96b2e841a/packages/local/src/responses.ts)
- **回传结果。** 按 [Responses 函数调用协议](https://developers.openai.com/api/docs/guides/function-calling)保留可回传的模型输出，包括调用及所需的[推理项](https://developers.openai.com/api/docs/guides/reasoning)。对每个完整调用校验参数并检查本机权限。按原 `call_id` 附加 `function_call_output`，自由文本工具使用 [`custom_tool_call_output`](https://github.com/openai/openai-python/blob/main/src/openai/types/responses/response_input_param.py)。连同所需历史按前述 SIWC 约定发起下一次请求，直到没有待处理调用或触发本地停止条件。
- **失败与成本。** 用量限制可能在开始流式输出后出现。遇到 `subscription_sharing_usage_limit_exceeded` 暂停该路径并提示检查应用用量，不能推断整个订阅已耗尽。能力不支持时修改请求，临时不可用时有限退避。OpenAI 不会自动切换计费途径。Taiji 若要改用独立 API，需要用户知情选择。[错误恢复](https://developers.openai.com/siwc/token-sharing-open-source/errors-and-recovery)

## 仍需实测

公开资料能支持协议可行性，无法确认特定账号的资格、实际可选模型、额度和并行请求表现。后续接入验证可以先用只读工具做一次完整的调用和回传，核对两个会话共用授权时的刷新行为，再模拟中途断流、授权被撤销、脚本无后台授权以及重启后收信。另需在工具权限和恢复决策中明确如何避免重复执行已产生副作用的命令。
