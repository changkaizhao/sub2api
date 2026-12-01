# sub2api 架构分析报告

> 基于当前仓库代码的静态分析生成。重点分析统一接入 Claude、OpenAI、Gemini、Antigravity 等平台，把上游订阅/账号额度包装成 API，并实现账号池调度、计费、限流、并发控制和 Claude Code/Codex 等客户端兼容的方式。

## 1. 项目定位

sub2api 是一个 Go 后端 + Vue 前端的 AI API 网关平台。它不是单纯的反向代理，而是在“用户 API Key”和“上游 AI 平台账号/订阅”之间增加了一层控制平面和数据平面：

- 控制平面：管理用户、API Key、分组、订阅、上游账号、渠道、价格、支付、后台任务、监控和配置。
- 数据平面：接收 OpenAI/Anthropic/Gemini/Codex 风格请求，完成鉴权、额度检查、账号选择、协议转换、转发、失败切换、用量记录和扣费。

从代码结构看，核心后端入口在 `backend/cmd/server/main.go`，依赖注入在 `backend/cmd/server/wire_gen.go`，HTTP 路由在 `backend/internal/server/router.go` 和 `backend/internal/server/routes/gateway.go`，核心网关服务分布在 `backend/internal/handler` 与 `backend/internal/service`。

## 2. 总体架构

```mermaid
flowchart LR
    Client["客户端<br/>Claude Code / Codex / OpenAI SDK / Gemini SDK / Chat UI"]
    Router["Gin Router<br/>/v1 /v1beta /antigravity /backend-api/codex"]
    Auth["API Key 鉴权<br/>用户/分组/订阅/额度/IP 校验"]
    Handler["网关 Handler<br/>Gateway / OpenAI / Gemini / Antigravity"]
    Scheduler["账号池调度<br/>分组、平台、模型、粘性会话、负载、优先级"]
    Forwarder["平台转发器<br/>Anthropic / OpenAI / Gemini / Antigravity"]
    Upstream["上游平台<br/>Claude / OpenAI / Gemini / Antigravity"]
    Usage["用量记录与扣费<br/>token、图片、成本、余额、订阅窗口"]
    Admin["管理端 API + Vue 前端"]
    DB[("PostgreSQL<br/>Ent + migrations")]
    Redis[("Redis<br/>并发槽、缓存、RPM、调度快照、粘性会话")]
    Jobs["后台任务<br/>Token 刷新、调度快照、清理、监控、支付"]

    Client --> Router --> Auth --> Handler --> Scheduler --> Forwarder --> Upstream
    Forwarder --> Handler --> Usage
    Usage --> DB
    Usage --> Redis
    Auth --> DB
    Auth --> Redis
    Scheduler --> DB
    Scheduler --> Redis
    Admin --> DB
    Admin --> Redis
    Jobs --> DB
    Jobs --> Redis
```

整体调用链可以概括为：

1. 客户端调用统一入口，例如 `/v1/messages`、`/v1/responses`、`/v1/chat/completions`、`/v1beta/models/...` 或 `/backend-api/codex/responses`。
2. 中间件从 `Authorization: Bearer`、`x-api-key`、`x-goog-api-key` 等位置读取平台 API Key。
3. 平台 API Key 绑定用户和分组，分组决定平台类型、订阅策略、模型路由、价格倍率、是否允许特定客户端。
4. Handler 根据接口和分组平台选择具体服务，例如 Anthropic 兼容网关、OpenAI 网关、Gemini 兼容服务或 Antigravity 转发服务。
5. 调度器从账号池中选择一个可用上游账号，考虑平台、模型、分组、优先级、粘性会话、并发、RPM、限流状态和账号额度。
6. 转发器按上游平台协议组装请求，必要时做 Anthropic/OpenAI/Gemini/Codex 协议转换。
7. 响应返回客户端，同时异步记录 token、费用、请求耗时、账号消耗、订阅窗口和用户余额。

## 3. 目录与模块分层

| 模块 | 主要路径 | 职责 |
| --- | --- | --- |
| 启动入口 | `backend/cmd/server/main.go` | 加载配置、初始化依赖、启动 HTTP 服务、优雅关闭 |
| 依赖注入 | `backend/cmd/server/wire_gen.go` | 组装 repository、service、handler、router、后台任务 |
| HTTP 服务 | `backend/internal/server` | Gin 路由、中间件、CORS、安全头、静态前端嵌入 |
| 网关路由 | `backend/internal/server/routes/gateway.go` | 注册 `/v1`、`/v1beta`、`/antigravity`、Codex 兼容路径 |
| 鉴权中间件 | `backend/internal/server/middleware` | API Key 解析、用户/订阅/额度/IP 校验、强制平台上下文 |
| Handler | `backend/internal/handler` | 解析请求、上下文准备、并发控制、调用服务、处理 failover |
| Service | `backend/internal/service` | 账号调度、平台转发、计费、缓存、限流、OAuth token、支付等核心业务 |
| Repository | `backend/internal/repository` | Ent/SQL/Redis 数据访问，包含原子扣费和并发缓存 |
| 数据模型 | `backend/ent/schema`、`backend/migrations` | 用户、API Key、账号、分组、订阅、用量、渠道、支付等表 |
| 前端 | `frontend` | 管理控制台，用于配置账号、分组、用户、API Key、账单和监控 |

后端采用较清晰的分层：`handler` 处理协议入口和 HTTP 细节，`service` 承担业务规则和上游协议，`repository` 负责持久化和缓存。项目里存在大量后台服务，例如 token 刷新、调度快照、清理、监控、告警、支付同步等，说明它是一个长期运行的网关系统，而不是一次性代理进程。

## 4. 统一接口入口

统一接口主要在 `backend/internal/server/routes/gateway.go` 注册。

### 4.1 Anthropic / Claude 兼容入口

主要路径：

- `POST /v1/messages`
- `POST /v1/messages/count_tokens`
- `GET /v1/models`
- `GET /v1/usage`

`/v1/messages` 会根据 API Key 所属分组的平台自动分发：

- 分组平台是 `openai`：进入 `OpenAIGatewayHandler.Messages`，走 OpenAI/Codex 账号池，但接受 Anthropic Messages 风格请求。
- 其他平台：进入 `GatewayHandler.Messages`，再按分组平台选择 Anthropic、Gemini 或 Antigravity 转发逻辑。

### 4.2 OpenAI 兼容入口

主要路径：

- `POST /v1/responses`
- `GET|POST|DELETE /v1/responses/*subpath`
- `POST /v1/chat/completions`
- `POST /v1/images/generations`
- `POST /v1/images/edits`

另外还注册了无 `/v1` 前缀别名：

- `/responses`
- `/chat/completions`
- `/images/generations`
- `/images/edits`

这些路径用于兼容 OpenAI SDK、第三方 Chat UI 和一些只允许配置 base URL 的工具。

### 4.3 Gemini 兼容入口

主要路径：

- `GET /v1beta/models`
- `GET /v1beta/models/:model`
- `POST /v1beta/models/*modelAction`

对应 Gemini API 的 `generateContent`、`streamGenerateContent`、`countTokens` 等风格。Gemini 入口使用专门的 `APIKeyAuthWithSubscriptionGoogle`，能返回更接近 Google API 的错误格式，并支持 `x-goog-api-key`。

### 4.4 Antigravity 专用入口

主要路径：

- `/antigravity/models`
- `/antigravity/v1/...`
- `/antigravity/v1beta/...`

这些路由通过 `ForcePlatform(service.PlatformAntigravity)` 强制平台为 Antigravity，不依赖分组默认平台判断。这样同一个系统既能按分组平台自动路由，也能暴露明确的 Antigravity 专用接口。

### 4.5 Codex 兼容入口

主要路径：

- `/backend-api/codex/responses`

这是为 Codex CLI / Codex 类客户端保留的路径。OpenAI 网关内部还会根据账号类型，把 OAuth 账号请求转到 ChatGPT/Codex 内部接口，把 API Key 账号请求转到 OpenAI Platform API 或自定义 base URL。

## 5. 请求生命周期

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Gin Router
    participant A as APIKeyAuth
    participant H as Gateway Handler
    participant B as BillingCache
    participant CC as Concurrency
    participant S as Account Scheduler
    participant F as Forward Service
    participant U as Upstream AI
    participant W as Usage Worker
    participant DB as PostgreSQL
    participant Redis as Redis

    C->>R: POST /v1/messages 或 /v1/responses
    R->>A: 解析 Authorization / x-api-key / x-goog-api-key
    A->>DB: 读取 API Key、用户、分组、订阅
    A->>B: 检查余额、订阅窗口、API Key 限额、RPM
    B->>Redis: 读取缓存窗口和 RPM 计数
    A-->>H: 写入 APIKey/User/Group/Subscription 上下文
    H->>CC: 获取用户并发槽
    H->>S: 选择可用上游账号
    S->>Redis: 读取调度快照、负载、粘性会话、限流缓存
    S->>DB: 必要时读取账号/分组/模型配置
    S-->>H: 返回账号或等待计划
    H->>CC: 获取账号并发槽
    H->>F: 构造上游请求并转发
    F->>U: Anthropic / OpenAI / Gemini / Antigravity
    U-->>F: 流式或非流式响应
    F-->>H: 响应 + usage + upstream metadata
    H-->>C: 原样或转换后返回
    H->>W: 异步提交用量记录
    W->>DB: 原子扣费、写 usage_logs、更新账号统计
    W->>Redis: 更新余额/订阅/API Key/账号缓存
```

几个关键点：

- 鉴权阶段不只验证 key 是否存在，还会检查用户状态、API Key 状态、IP 黑白名单、过期时间、API Key quota、订阅窗口和用户余额。
- Handler 在转发前会再次检查计费资格，这是为了降低缓存延迟、并发竞争或长请求导致的超额风险。
- 用户并发和账号并发分别控制。用户级防止单个 key 打爆系统，账号级防止某个上游账号被并发打爆。
- 用量记录走异步 worker pool，但扣费逻辑通过数据库事务和 dedup 表保证幂等。

## 6. API Key、订阅和账号额度如何包装成 API

平台对外暴露的是自己的 API Key，而不是上游账号凭据。核心实体关系如下：

```mermaid
erDiagram
    USERS ||--o{ API_KEYS : owns
    USERS ||--o{ USER_SUBSCRIPTIONS : has
    USERS ||--o{ USAGE_LOGS : consumes
    GROUPS ||--o{ API_KEYS : assigned_to
    GROUPS ||--o{ USER_SUBSCRIPTIONS : subscribes
    GROUPS ||--o{ ACCOUNT_GROUPS : binds
    ACCOUNTS ||--o{ ACCOUNT_GROUPS : belongs_to
    ACCOUNTS ||--o{ USAGE_LOGS : serves
    API_KEYS ||--o{ USAGE_LOGS : billed_by
    CHANNELS ||--o{ CHANNEL_MODEL_PRICINGS : defines

    USERS {
        int id
        string email
        string role
        decimal balance
        int concurrency
        string status
    }

    API_KEYS {
        int id
        int user_id
        int group_id
        string key
        string status
        decimal quota
        decimal quota_used
        datetime expires_at
        json ip_whitelist
        json ip_blacklist
    }

    GROUPS {
        int id
        string platform
        string subscription_type
        decimal rate_multiplier
        json model_routing
        int rpm_limit
        string status
    }

    ACCOUNTS {
        int id
        string platform
        string type
        json credentials
        json extra
        int concurrency
        float priority
        bool schedulable
        datetime rate_limit_reset_at
    }

    USER_SUBSCRIPTIONS {
        int id
        int user_id
        int group_id
        datetime starts_at
        datetime expires_at
        decimal daily_usage_usd
        decimal monthly_usage_usd
        string status
    }

    USAGE_LOGS {
        int id
        string request_id
        int input_tokens
        int output_tokens
        decimal cost
        string model
        string billing_type
        bool stream
        datetime created_at
    }
```

### 6.1 用户 API Key

`backend/ent/schema/api_key.go` 定义了平台 API Key：

- `key` 是用户调用 sub2api 的凭据。
- `user_id` 绑定用户余额和用户状态。
- `group_id` 绑定账号池、平台类型、订阅类型、价格倍率和模型路由。
- `quota`、`quota_used`、`expires_at` 和多窗口 rate limit 字段用于 API Key 级限制。
- `ip_whitelist`、`ip_blacklist` 用于访问来源控制。

鉴权逻辑在 `backend/internal/server/middleware/api_key_auth.go` 和 `api_key_auth_google.go`。

### 6.2 分组是账号池和产品策略边界

`backend/ent/schema/group.go` 是非常关键的控制实体。它把“这个 API Key 能用什么平台、什么账号池、什么模型、如何计费”组织在一起：

- `platform`：决定默认上游平台，例如 Anthropic、OpenAI、Gemini、Antigravity。
- `subscription_type`：决定走用户余额扣费还是订阅窗口扣费。
- `rate_multiplier`：分组价格倍率。
- `model_routing`：模型到账号集合的路由规则。
- `daily/monthly/weekly_usage_limit_usd`：订阅窗口额度。
- `rpm_limit`：分组 RPM。
- `claude_code_only`、`fallback_group_id`：Claude Code 专用限制和回退分组。
- `allow_messages_dispatch`：OpenAI 分组是否允许接收 Anthropic Messages 并转换。
- `image_generation_*`：OpenAI 图片接口计费和权限配置。

这说明 sub2api 的“订阅/账号额度分发成 API”不是简单把账号转成 key，而是通过 group 把账号池、价格、权限、模型路由和订阅策略封装成一个可售卖/可分配的产品。

### 6.3 上游账号

`backend/ent/schema/account.go` 保存上游账号：

- `platform`：账号所属平台。
- `type`：账号凭据类型，例如 API Key、OAuth、Service Account、Bedrock、上游代理等。
- `credentials`：上游凭据，JSONB 存储。
- `extra`：模型映射、项目配置、策略开关等扩展信息。
- `concurrency`、`load_factor`、`priority`：调度参数。
- `schedulable`、`rate_limited_at`、`overload_until`、`temp_unschedulable_until`：运行状态。
- `session_window_*`：会话级窗口限制。

账号通过 `account_groups` 多对多绑定到 group。一个 group 可以拥有多个上游账号，一个账号也可以被多个 group 共享。

## 7. 多平台转发实现

### 7.1 Claude / Anthropic

核心代码：

- `backend/internal/handler/gateway_handler.go`
- `backend/internal/service/gateway_service.go`

Claude 兼容入口以 Anthropic Messages API 为主。`GatewayService.Forward` 会处理：

- Anthropic API Key、OAuth、Bedrock、Vertex/Service Account 等账号类型。
- OAuth token 获取和刷新。
- 自定义 base URL 和自定义 relay URL。
- Anthropic beta header、版本 header、客户端 fingerprint、Claude Code 伪装/兼容逻辑。
- 模型映射、cache_control 修正、thinking/budget/signature 错误修正。
- 流式和非流式响应的 usage 提取。

当上游返回可切换错误时，服务返回 `UpstreamFailoverError`，Handler 会释放当前账号槽并尝试下一个账号。

### 7.2 OpenAI / Codex

核心代码：

- `backend/internal/handler/openai_gateway_handler.go`
- `backend/internal/service/openai_gateway_service.go`
- `backend/internal/service/openai_account_scheduler.go`

OpenAI 网关支持：

- `/v1/responses`
- `/v1/chat/completions`
- `/v1/images/generations`
- `/v1/images/edits`
- `/backend-api/codex/responses`

账号类型上，OpenAI 网关区分：

- OpenAI Platform API Key：转发到 `https://api.openai.com/v1/responses` 或账号自定义 base URL。
- ChatGPT/OpenAI OAuth：转发到 ChatGPT/Codex 内部 backend API。

实现细节包括：

- Codex CLI 限制、Codex User-Agent/Originator header、conversation/session 隔离。
- Responses API 参数规范化，例如 reasoning effort、service tier、max output、图片模型兼容。
- OpenAI OAuth 场景下对 Codex 内部协议的请求转换。
- WebSocket v2 协议分支和 HTTP 分支。
- `previous_response_id`、session hash 的粘性会话。
- Codex rate limit header 的快照和运行时统计。

这使得 Codex、OpenAI SDK 和支持 OpenAI base URL 的 Chat UI 可以通过同一个 sub2api API Key 接入不同 OpenAI 上游账号。

### 7.3 Gemini

核心代码：

- `backend/internal/service/gemini_messages_compat_service.go`
- `backend/internal/server/middleware/api_key_auth_google.go`

Gemini 有两类接入方式：

1. 原生 Gemini API 兼容：通过 `/v1beta/models/...` 接收 Google 风格请求。
2. Claude Messages 兼容：把 Anthropic Messages 请求转换为 Gemini `generateContent` 或 `streamGenerateContent`。

账号类型包括：

- AI Studio API Key：使用 `x-goog-api-key`。
- OAuth：可走 Gemini CLI Code Assist 内部 API，也可走 Bearer token。
- Service Account：可走 Vertex AI 风格 URL。

服务内部还处理 Gemini 的 `thoughtSignature`、streaming 响应转换、usage 提取和错误格式兼容。

### 7.4 Antigravity

核心代码：

- `backend/internal/service/antigravity_gateway_service.go`

Antigravity 在项目里既可以作为专用平台，也可以参与部分混合调度。其核心实现是：

- Claude Messages 请求转换为 Gemini/Antigravity 风格请求。
- Gemini 原生请求转换为 Antigravity 内部请求。
- 使用 Antigravity OAuth token 和 project 配置。
- 总是使用类似 `streamGenerateContent` 的流式上游动作。
- 根据错误策略临时下线账号、清理粘性会话或触发账号切换。

## 8. 多账号池管理与调度

Anthropic/Gemini/Antigravity 的主要调度入口是 `GatewayService.SelectAccountWithLoadAwareness`。OpenAI/Codex 使用更专门的 `OpenAIAccountScheduler`。

```mermaid
flowchart TD
    Start["收到请求"] --> Platform["确定平台<br/>ForcePlatform > Group.Platform > 默认 Anthropic"]
    Platform --> Snapshot["读取可调度账号快照<br/>group + platform + mixed scheduling"]
    Snapshot --> ModelRoute{"是否启用模型路由"}
    ModelRoute -- 是 --> Routed["只优先/限制到模型路由账号集合"]
    ModelRoute -- 否 --> StickyCheck["检查粘性会话账号"]
    Routed --> StickyCheck
    StickyCheck --> StickyOK{"粘性账号仍可用"}
    StickyOK -- 是 --> SlotSticky{"能拿到账号并发槽"}
    SlotSticky -- 是 --> UseSticky["使用粘性账号"]
    SlotSticky -- 否 --> WaitPlan["生成等待计划"]
    StickyOK -- 否 --> Filter["过滤不可用账号<br/>状态、平台、模型、额度、RPM、窗口、并发"]
    Filter --> Score["按 priority、load、LRU、随机扰动排序"]
    Score --> Slot{"尝试获取账号并发槽"}
    Slot -- 成功 --> Bind["绑定粘性会话"]
    Bind --> Selected["返回账号"]
    Slot -- 失败 --> WaitPlan
    WaitPlan --> Retry["等待后重试或 failover"]
```

### 8.1 调度输入

调度器考虑的输入包括：

- API Key 所属 group。
- group 平台和强制平台。
- 请求模型。
- 是否 Claude Code 客户端。
- 是否启用模型路由。
- sticky session hash。
- 上游账号状态、平台、类型、优先级、并发、负载、RPM、额度窗口。
- Redis 中的实时并发和调度快照。

### 8.2 粘性会话

`GatewayService.GenerateSessionHash` 会优先从请求 metadata、cache_control 内容、用户 IP + User-Agent + API Key + 消息摘要等信息生成 session hash。

粘性会话用于：

- 多轮对话尽量落到同一个上游账号。
- 支持 OpenAI `previous_response_id` 或 Anthropic/Claude Code 的上下文连续性。
- 减少某些上游会话状态不一致导致的错误。

当账号限流、模型不支持、额度不足或临时不可调度时，粘性会话会被绕过或清理。

### 8.3 负载均衡

调度不是简单 round-robin。它大致按以下层次执行：

1. 分组和平台过滤。
2. 模型路由过滤或优先。
3. 粘性会话优先。
4. 模型支持、配额、RPM、窗口、状态过滤。
5. 按优先级、实时负载、最近使用时间和随机扰动排序。
6. 尝试获取账号并发槽。
7. 如果没有立即可用账号，生成等待计划或触发 failover。

OpenAI 账号调度额外考虑：

- `previous_response_id` 关联账号。
- session hash。
- HTTP / WebSocket v2 transport 兼容。
- compact、image、Codex 能力。
- 运行时 EWMA 错误率和首 token 延迟。
- top-K 加权选择。

## 9. 计费和用量统计

核心代码：

- `backend/internal/service/billing_cache_service.go`
- `backend/internal/service/billing.go`
- `backend/internal/service/gateway_service.go`
- `backend/internal/service/openai_gateway_service.go`
- `backend/internal/repository/usage_billing_repo.go`
- `backend/internal/service/usage_record_worker_pool.go`

### 9.1 请求前额度检查

`BillingCacheService.CheckBillingEligibility` 会检查：

- Simple mode：跳过扣费，只做基础记录。
- 订阅模式：检查订阅状态、过期时间、日/周/月窗口额度。
- 余额模式：检查用户余额。
- API Key quota 和多窗口 rate limit。
- 用户/分组 RPM。

这些检查会尽量使用 Redis 缓存，数据库作为回退。

### 9.2 请求后用量记录

转发完成后，Handler 把 usage 任务提交到 `UsageRecordWorkerPool`。记录内容包括：

- request_id，用于幂等。
- user_id、api_key_id、account_id、group_id、subscription_id。
- 请求模型、上游模型、计费模型、channel、模型映射链。
- input/output/cache/read/create tokens。
- 图片数量、图片模型、图片价格。
- 成本、账号成本、倍率、计费类型。
- stream、请求耗时、首 token 时间、客户端 IP、User-Agent。

### 9.3 原子扣费

`UsageBillingRepository.Apply` 在数据库事务中完成：

- 通过 `usage_billing_dedup` 按 `request_id + api_key_id` 去重。
- 更新用户余额或订阅窗口用量。
- 更新 API Key quota 和 rate-limit 计数。
- 更新账号 quota 和统计。
- 必要时写入调度 outbox，让账号状态变化被调度快照感知。

这种设计避免了流式请求、客户端重试或 worker 重放导致重复扣费。

## 10. 限流、并发控制和失败切换

### 10.1 用户并发和账号并发

核心代码：

- `backend/internal/service/concurrency.go`
- `backend/internal/repository/concurrency_cache.go`

并发槽主要放在 Redis 中，用 sorted set 和 Lua 脚本实现：

- 用户并发槽：限制单个用户/API Key 的并发请求。
- 账号并发槽：限制某个上游账号同时转发请求数。
- wait queue：当账号暂时没有槽时，允许等待一小段时间，而不是立刻失败。
- stale cleanup：清理异常退出导致的过期槽。

### 10.2 RPM 和窗口限制

RPM 检查在 `BillingCacheService` 中做，支持：

- 用户 RPM。
- 分组 RPM。
- 用户 + 分组覆盖规则。
- API Key 多窗口限制。

Redis 不可用时，部分逻辑采用 fail-open 或数据库回退，避免网关完全不可用。

### 10.3 上游错误处理

核心代码：

- `backend/internal/service/rate_limit_service.go`

`RateLimitService.HandleUpstreamError` 会根据状态码和错误体处理：

- 401：OAuth token 失效，清 token cache，账号临时不可调度或置错。
- 402/403：可能是额度、权限、区域、模型访问问题，按策略下线或临时下线。
- 429：解析 Anthropic/OpenAI/Gemini/Codex rate limit header 或错误体，设置账号 rate-limited until。
- 529/overload：设置 overload cooldown。
- 自定义错误规则：按状态码和关键词临时下线账号。

Handler 收到可 failover 的错误后，会换账号重试。某些错误会清理 sticky session，防止后续继续命中坏账号。

## 11. Claude Code、Codex 和第三方工具兼容

### 11.1 Claude Code

Claude Code 相关能力分布在 `GatewayHandler` 和 `GatewayService`：

- 检测 Claude Code 客户端上下文。
- group 支持 `claude_code_only`，可以限制某些分组只给 Claude Code 使用。
- 支持 fallback group，在请求不满足当前组约束时切到备用组。
- OAuth 账号下支持对非 Claude Code 客户端进行 header、metadata、system、fingerprint 等兼容处理。
- 支持 Anthropic Messages 和 `count_tokens` 风格接口，适配 Claude Code 常用调用形态。

### 11.2 Codex

Codex 相关能力集中在 OpenAI 网关：

- 兼容 `/backend-api/codex/responses`。
- OAuth 账号转发到 ChatGPT/Codex 内部 backend API。
- API Key 账号转发到 OpenAI Platform API 或自定义 base URL。
- 支持 Codex CLI only 限制。
- 为 Codex 请求设置特定 header、session/conversation 隔离和 originator 信息。
- 收集 Codex rate limit 快照，用于调度和监控。

### 11.3 OpenAI SDK 和 Chat UI

项目暴露 `/v1/responses`、`/v1/chat/completions`、`/v1/images/*` 等 OpenAI 兼容路径，并在 `backend/internal/pkg/apicompat` 中提供 Anthropic、Responses、Chat Completions 之间的转换能力。

这意味着常见 OpenAI SDK、Chat UI 或只支持配置 `OPENAI_BASE_URL` 的工具，可以把 base URL 指向 sub2api，再使用 sub2api 的 API Key 调用。

### 11.4 Gemini SDK

Gemini 兼容路径支持 `x-goog-api-key` 和 `/v1beta/models/...`，并返回更接近 Google API 的错误结构。对于只支持 Gemini API 风格的客户端，可以直接接入该入口。

## 12. 渠道、模型映射和价格

项目里除了 account/group，还存在 channel 和 channel model pricing 的概念。它用于把“用户请求模型”映射到“上游模型”和“计费模型”：

- Handler 解析请求模型后，会尝试解析 channel mapping。
- 转发前根据账号、平台和 channel 规则替换上游模型。
- 计费时可以使用请求模型、映射模型或 channel 指定的 billing model。
- 图片生成有单独的价格和倍率策略。
- group、user、account 都可能影响最终倍率。

这使得平台可以提供统一模型名，同时后端实际调度到不同平台、不同账号、不同上游模型。

## 13. 后台任务和缓存体系

主要后台能力包括：

- OAuth token 刷新：Claude/OpenAI/Gemini/Antigravity 账号都可能依赖 token provider。
- 调度快照：减少请求热路径直接扫数据库账号表。
- 使用记录 worker pool：将流量路径和扣费写库解耦。
- 清理任务：清理过期缓存、会话、日志或临时状态。
- 监控和告警：收集账号状态、实时流量、错误、成本和系统指标。
- 支付和订阅：支持充值、订阅、兑换码、支付 provider 同步。

Redis 在系统里承担的不是普通缓存角色，而是请求路径的一等组件：并发槽、RPM、余额/订阅缓存、调度快照、sticky session、账号限流状态都依赖它。

## 14. 关键实现总结

sub2api 的核心设计可以概括为五个闭环：

1. **统一入口闭环**：用 `/v1`、`/v1beta`、`/antigravity` 和 Codex path 接住不同客户端协议。
2. **产品封装闭环**：用 API Key + Group + Subscription 把上游账号池包装成可分配、可计费、可限制的产品。
3. **账号调度闭环**：用调度快照、粘性会话、模型路由、负载、优先级、并发和限流状态选择账号。
4. **失败恢复闭环**：用上游错误分类、临时下线、rate limit cooldown、overload cooldown、failover 和 sticky 清理维持可用性。
5. **计费审计闭环**：用 usage worker、原子扣费、dedup、usage_logs、缓存更新和账号统计保证费用可追踪。

## 15. 架构风险与改进建议

### 15.1 强依赖 Redis

Redis 承载并发、RPM、调度快照、sticky session 和缓存余额。虽然部分逻辑有 fail-open 或 DB fallback，但 Redis 异常会显著影响调度质量、并发控制和额度准确性。

建议：

- 明确 Redis 降级策略文档。
- 为 Redis 延迟、Lua 错误、缓存命中率、并发槽泄漏增加独立指标。
- 对“fail-open”路径增加审计日志，方便事后追踪超额风险。

### 15.2 Handler 和 Service 复杂度较高

`GatewayService` 和 `OpenAIGatewayService` 承担了调度、协议修正、转发、错误处理、计费记录等大量职责。功能强，但长期会增加回归风险。

建议：

- 将平台协议转换、上游错误分类、计费 usage 构建、模型映射拆成更独立的组件。
- 为每个平台建立契约测试，覆盖流式、非流式、错误、usage 提取和 failover。

### 15.3 多协议兼容需要持续验证

OpenAI Responses、Anthropic Messages、Gemini v1beta、Codex 内部接口都可能变化。尤其 Codex/ChatGPT 内部接口稳定性弱于公开 API。

建议：

- 增加每日或定时的真实账号 smoke test。
- 对协议转换层增加 golden file 测试。
- 对 Codex 和 Claude Code 客户端版本变化保留兼容矩阵。

### 15.4 计费准确性依赖 usage 提取

不同上游返回的 usage 字段差异很大，流式响应、错误中断、图片生成、cache token、reasoning token 都可能影响成本。

建议：

- 对每个平台保留原始 usage 摘要字段，便于审计。
- 对缺失 usage 的请求建立标记和补偿机制。
- 对模型价格变更做版本化，避免历史账单按新价格重算。

## 16. 结论

当前项目已经具备“一站式开源中转服务”的核心架构特征：它用自有 API Key 层隔离用户和上游账号，用 group/subscription/channel 封装产品和价格策略，用 Redis + PostgreSQL 支撑高频调度和原子计费，用多个平台转发器实现 Claude、OpenAI、Gemini、Antigravity 和 Codex 的兼容接入。

从实现深度看，sub2api 的重点不只是“请求转发”，而是围绕账号池商业化使用所需的完整链路：鉴权、额度、调度、限流、failover、协议转换、token 刷新、usage 扣费、审计和管理端配置。
