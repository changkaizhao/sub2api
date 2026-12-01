# Sub2API 架构分析报告

> 一站式开源 AI API 中转服务的设计与实现
>
> 分析对象：[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)，本仓库位于 `/home/roby/proj/sub2api`
> 分析时间：2026-05-15
> 当前版本：0.1.126

---

## 一、项目概览

### 1.1 定位

**Sub2API** 是一个 AI API 网关 / 中转平台。它解决了一个非常现实的问题：

- 开发者手里有不同来源的 **AI 平台账号或订阅**（Claude Pro / Claude Max / ChatGPT Plus & Codex / Gemini Pro / Antigravity 等）；
- 这些账号 **认证方式各异**（OAuth、API Key、Cookie、Bedrock SigV4、Vertex AI Service Account…）；
- 客户端（Claude Code、Codex CLI、Gemini CLI、OpenAI SDK、ChatBox 等）**只想用一个统一的 API Key + Base URL** 调用，并希望支持负载均衡、限额、计费、监控。

Sub2API 把"上游账号/订阅"这一资源池，统一封装成对外的 **`sk-xxx` 标准 API Key**，对内做调度、计费、限流、用量统计与运维监控。

### 1.2 技术栈

| 层 | 技术 |
|----|------|
| 后端语言 | Go 1.25.7 |
| Web 框架 | Gin + h2c (HTTP/2 明文) |
| ORM | Ent (entgo.io) — 代码生成式 Schema |
| 依赖注入 | Google Wire |
| 数据库 | PostgreSQL 15+ |
| 缓存/限流/队列/Pub-Sub | Redis 7+ (含 Lua 脚本原子操作) |
| 前端 | Vue 3.4 + Vite 5 + TailwindCSS + Pinia + pnpm |
| 部署 | Docker Compose / systemd / 单二进制（前端 embed） |

### 1.3 顶层模块图

```mermaid
graph TB
    subgraph CLIENT["客户端层"]
        CC[Claude Code CLI<br/>claude-cli/x.x.x]
        CX[Codex CLI<br/>codex_cli_rs]
        GC[Gemini CLI]
        SDK[OpenAI / Anthropic SDK]
        UI[第三方 Chat UI<br/>ChatBox/Cherry]
    end

    subgraph S2A["Sub2API 网关"]
        direction TB
        GW[API Gateway 层<br/>Gin Router + Middleware]
        AUTH[鉴权 & 计费门控<br/>APIKeyAuth Middleware]
        ROUTE[协议路由<br/>v1/messages · v1/chat/completions<br/>v1/responses · v1beta · antigravity/v1*]
        SCHED[账号调度器<br/>Anthropic / OpenAI / Gemini /<br/>Antigravity Scheduler]
        FWD[上游转发器<br/>GatewayService / OpenAIGatewayService<br/>GeminiMessagesCompatService /<br/>AntigravityGatewayService]
        BILL[计费与用量<br/>BillingService + UsageRecordWorkerPool]
        OPS[运维监控<br/>OpsService + 实时WS推送]
    end

    subgraph STORE["持久层"]
        PG[(PostgreSQL<br/>账号·分组·APIKey·用量日志·订阅)]
        RD[(Redis<br/>会话粘性·并发槽位·限流·缓存)]
    end

    subgraph UP["上游 AI 平台"]
        ANT[Anthropic<br/>api.anthropic.com]
        OAI[OpenAI / ChatGPT<br/>chatgpt.com / api.openai.com]
        GMN[Google Gemini<br/>generativelanguage.googleapis.com]
        AGV[Antigravity<br/>cloudcode-pa.googleapis.com]
        BDR[AWS Bedrock]
        VTX[Vertex AI]
    end

    CC --> GW
    CX --> GW
    GC --> GW
    SDK --> GW
    UI --> GW

    GW --> AUTH --> ROUTE --> SCHED --> FWD
    FWD --> BILL
    FWD --> OPS

    AUTH <--> RD
    SCHED <--> PG
    SCHED <--> RD
    BILL --> PG
    OPS --> PG
    OPS --> RD

    FWD -->|按账号平台分流| ANT
    FWD --> OAI
    FWD --> GMN
    FWD --> AGV
    FWD --> BDR
    FWD --> VTX
```

---

## 二、目录结构与分层

### 2.1 仓库目录

```
sub2api/
├── backend/
│   ├── cmd/
│   │   ├── server/        # 主进程入口 main.go + Wire DI
│   │   └── jwtgen/        # JWT 工具
│   ├── ent/
│   │   ├── schema/        # 35+ 实体 Schema 定义
│   │   └── ...(Ent 代码生成)
│   ├── internal/
│   │   ├── config/        # 配置加载
│   │   ├── domain/        # 域常量（Platform/Status/...)
│   │   ├── handler/       # HTTP 处理器
│   │   │   ├── admin/     # 后台管理端 handler（约 60 个文件）
│   │   │   └── ...        # 网关 handler（gateway / openai / gemini / antigravity）
│   │   ├── service/       # 业务服务（约 400+ Go 文件，核心层）
│   │   │   ├── gateway_service.go              # Anthropic 主网关
│   │   │   ├── openai_gateway_service.go       # OpenAI 主网关
│   │   │   ├── gemini_messages_compat_service.go # Gemini 兼容层
│   │   │   ├── antigravity_gateway_service.go  # Antigravity 网关
│   │   │   ├── openai_account_scheduler.go     # OpenAI 多层调度
│   │   │   ├── billing_service.go              # 计费
│   │   │   ├── concurrency_service.go          # 并发控制
│   │   │   ├── ratelimit_service.go            # 限流/过载
│   │   │   └── ...
│   │   ├── repository/    # 数据访问层（Ent 实现）
│   │   ├── middleware/    # Redis 速率限制中间件
│   │   ├── pkg/           # 平台适配子包
│   │   │   ├── claude/    │ ├── openai/      │ ├── gemini/
│   │   │   ├── antigravity/  │ ├── geminicli/  │ ├── openai_compat/
│   │   │   ├── tlsfingerprint/  │ ├── usagestats/  │ └── ...
│   │   ├── server/
│   │   │   ├── http.go    │ ├── router.go
│   │   │   ├── middleware/ # CORS/JWT/APIKey/Admin 等
│   │   │   └── routes/    # 路由分册（gateway.go / admin.go / auth.go ...）
│   │   ├── payment/       # 支付（EasyPay/Alipay/WeChat/Stripe）
│   │   ├── setup/         # 一次性设置向导
│   │   └── web/           # 前端 embed
│   ├── migrations/        # 100+ SQL 迁移
│   └── resources/         # 模型价格数据等
├── frontend/              # Vue3 管理后台
└── deploy/                # docker-compose / install.sh / config.example.yaml
```

### 2.2 经典分层

后端遵循较为严格的分层结构（Handler → Service → Repository → Ent → DB），同时业务侧形成"平台插件"的横切：

```mermaid
flowchart LR
    H[Handler 层<br/>请求解析·错误响应·SSE 流] --> S[Service 层<br/>调度·转发·计费·缓存]
    S --> R[Repository 层<br/>AccountRepo·APIKeyRepo·UsageLogRepo...]
    R --> E[Ent ORM]
    E --> DB[(PostgreSQL)]
    S <--> C[Cache 接口<br/>BillingCache/GatewayCache/<br/>ConcurrencyCache]
    C <--> RD[(Redis)]
```

依赖注入采用 **Google Wire**：`backend/cmd/server/wire.go` 把全部 Repository、Service、Handler、Middleware 显式装配。

---

## 三、统一接入：多平台路由与协议矩阵

### 3.1 协议矩阵

Sub2API 同时暴露多套 **入口协议**（客户端看到的"形状"），与之解耦的是 **上游平台**（账号实际属于哪家）。

| 入口路径 | 协议形状 | 典型客户端 | 处理器 | 由分组平台决定的下游 |
|----------|-----------|------------|--------|----------------------|
| `POST /v1/messages` | Anthropic Messages | Claude Code、Anthropic SDK | `GatewayHandler.Messages` 或 `OpenAIGateway.Messages`（OpenAI 分组） | Anthropic / OpenAI（透传翻译）/ Antigravity / Gemini |
| `POST /v1/messages/count_tokens` | Anthropic count_tokens | Claude Code | `GatewayHandler.CountTokens` | Anthropic |
| `POST /v1/chat/completions` | OpenAI Chat | OpenAI SDK / 第三方 UI | `OpenAIGateway.ChatCompletions` 或 `Gateway.ChatCompletions` | OpenAI / Anthropic（反向翻译） |
| `POST /v1/responses` `/v1/responses/*` | OpenAI Responses API | Codex CLI / 新版 SDK | `OpenAIGateway.Responses` 或 `Gateway.Responses` | OpenAI / 转写到 Chat |
| `GET /v1/responses` | WebSocket Responses | Codex CLI WS Mode | `OpenAIGateway.ResponsesWebSocket` | OpenAI WS Pool |
| `POST /v1/images/generations` `/v1/images/edits` | OpenAI Images | OpenAI SDK | `OpenAIGateway.Images` | OpenAI / Gemini Image |
| `GET /v1/models` | Anthropic / 通用模型列表 | 各客户端 | `Gateway.Models` | 按分组 |
| `GET /v1/usage` | Anthropic Usage | Claude Code | `Gateway.Usage`（鉴权但跳过计费） | 内部用量 |
| `GET /v1beta/models` `GET /v1beta/models/{m}` `POST /v1beta/models/{m}:{action}` | Gemini 原生 | Gemini SDK / CLI | `Gateway.GeminiV1Beta*` | Gemini / Antigravity Gemini |
| `POST /antigravity/v1/messages` `GET /antigravity/v1/models` | Anthropic 兼容 + 强制 Antigravity | 隔离访问 Antigravity Claude | `Gateway.Messages` (+`ForcePlatform`) | **仅** Antigravity 账号 |
| `POST /antigravity/v1beta/...` | Gemini 兼容 + 强制 Antigravity | 隔离访问 Antigravity Gemini | `Gateway.GeminiV1Beta*` (+`ForcePlatform`) | **仅** Antigravity 账号 |
| `POST /backend-api/codex/responses` | ChatGPT 内部 Codex | Codex CLI 直连别名 | `OpenAIGateway.Responses` | OpenAI (chatgpt.com 内部 API) |
| `POST /chat/completions` `POST /responses` (不带 `/v1`) | 主路径别名 | 兼容路径前缀 | 同上 | — |

> 路由源头：`backend/internal/server/routes/gateway.go`

### 3.2 路由动态分流的关键代码

在 [backend/internal/server/routes/gateway.go:44-90](backend/internal/server/routes/gateway.go#L44-L90)，Sub2API 用一个非常巧妙的处理器闭包 — **根据 API Key 绑定分组的 `platform` 字段，在同一条路径上动态选择不同协议处理器**：

```go
gateway.POST("/messages", func(c *gin.Context) {
    if getGroupPlatform(c) == service.PlatformOpenAI {
        h.OpenAIGateway.Messages(c)       // OpenAI 分组：翻译到 OpenAI
        return
    }
    h.Gateway.Messages(c)                  // 其他：原生 Anthropic 转发
})
```

这相当于一个"协议代理 + 应用层路由"的混合：客户端始终把它当作 Anthropic API 使用，**实际转到哪一家上游由 Key 所属分组决定**。

### 3.3 平台域常量

`backend/internal/domain/constants.go:19-25` 集中定义四大平台：

```go
PlatformAnthropic   = "anthropic"     // 原生 Claude（OAuth/SetupToken/API Key/Bedrock/Vertex）
PlatformOpenAI      = "openai"        // OpenAI/ChatGPT/Codex（含 OAuth/API Key/WS）
PlatformGemini      = "gemini"        // Google Gemini（OAuth/API Key/CodeAssist）
PlatformAntigravity = "antigravity"   // Antigravity（同时承载 Claude 与 Gemini 模型）
```

外加 6 种账号 `Type`（[domain/constants.go:28-35](backend/internal/domain/constants.go#L28-L35)）：`oauth`、`setup-token`、`apikey`、`upstream`(自定义 Base URL)、`bedrock`、`service_account`(Vertex AI)。

### 3.4 协议适配子包

`backend/internal/pkg/` 下按平台拆分了纯协议适配子包：

- `pkg/claude/`：Claude 常量
- `pkg/openai/`：OpenAI OAuth、Codex 请求结构、`instructions.txt`
- `pkg/gemini/`：Gemini 模型清单
- `pkg/antigravity/`：Antigravity OAuth、Claude/Gemini 请求互转、SSE 流变换、Schema 清洗
- `pkg/geminicli/`：Gemini CLI 兼容
- `pkg/openai_compat/`、`pkg/apicompat/`：跨协议兼容工具

每个上游平台的"形状差异"在这一层吸收，往上抛给 Service 层一个统一的 Account/请求模型。

---

## 四、把订阅/账号额度分发成 API（核心抽象）

### 4.1 三个核心实体

```mermaid
erDiagram
    USER ||--o{ APIKEY : owns
    USER ||--o{ USERSUBSCRIPTION : has
    GROUP ||--o{ APIKEY : routes
    GROUP }o--o{ ACCOUNT : pools_via_account_groups
    GROUP ||--o{ USERSUBSCRIPTION : sells
    APIKEY ||--o{ USAGELOG : produces
    ACCOUNT ||--o{ USAGELOG : consumes

    USER {
        int64 id
        string email
        float balance
        int concurrency
        string role
    }
    APIKEY {
        int64 id
        int64 user_id
        int64 group_id "nullable"
        string key "sk-xxx UNIQUE"
        float quota
        float quota_used
        float rate_limit_5h
        float rate_limit_1d
        float rate_limit_7d
        time expires_at
        json ip_whitelist
        json ip_blacklist
    }
    GROUP {
        int64 id
        string name
        string platform "anthropic/openai/gemini/antigravity"
        string subscription_type "standard/subscription"
        float rate_multiplier
        float daily/weekly/monthly_limit_usd
        bool claude_code_only
        int64 fallback_group_id
        bool model_routing_enabled
        json model_routing
        int rpm_limit
    }
    ACCOUNT {
        int64 id
        string name
        string platform
        string type "oauth/apikey/setup-token/upstream/bedrock/service_account"
        jsonb credentials
        jsonb extra
        int concurrency
        int priority
        float rate_multiplier
        bool schedulable
        time rate_limited_at
        time rate_limit_reset_at
        time overload_until
        time temp_unschedulable_until
        time session_window_start
        time session_window_end
    }
    USERSUBSCRIPTION {
        int64 id
        int64 user_id
        int64 group_id
        time expires_at
        float daily_used_usd
        float weekly_used_usd
        float monthly_used_usd
    }
    USAGELOG {
        int64 id
        int64 user_id
        int64 api_key_id
        int64 account_id
        string model
        int input_tokens
        int output_tokens
        int cache_creation_tokens
        int cache_read_tokens
        float total_cost
        float actual_cost
        bool stream
        int duration_ms
    }
```

### 4.2 「订阅 → API Key」的分发链路

1. **管理员添加账号** — 通过后台 UI 录入 Claude / OpenAI / Gemini / Antigravity 凭证（OAuth Token、API Key、Cookie、AWS Credentials…）。账号字段见 [backend/ent/schema/account.go:51-196](backend/ent/schema/account.go#L51)。
2. **创建分组（Group）** — 分组定义平台、计费模式（标准 vs. 订阅）、模型映射、限额、是否仅 Claude Code、模型路由策略等。分组是"产品 SKU"层。
3. **账号挂到分组** — 通过 `account_groups` 中间表（多对多）。一个账号可以服务多个分组，一个分组可以拥有多个账号。
4. **用户生成 API Key** — 用户在前台勾选已有权限的分组，生成 `sk-xxx`。Key 携带 `quota`、`rate_limit_5h/1d/7d`、`expires_at`、`ip_whitelist/blacklist`。
5. **运行时分发** — 客户端把 Key 发到统一 Base URL，鉴权中间件把"Key → 用户 → 分组 → 账号池"链路串起来，再由调度器决定本次请求落到哪个上游账号。
6. **计费/用量统计反向链路** — 每次请求生成一条 `usage_logs`，并按需扣减用户余额 / 订阅额度 / Key 配额 / 账号配额，更新限流窗口。

### 4.3 鉴权 + 计费门控流程

源码 [backend/internal/server/middleware/api_key_auth.go:28-200+](backend/internal/server/middleware/api_key_auth.go#L28)：

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant M as APIKeyAuth Middleware
    participant S as APIKeyService
    participant SUB as SubscriptionService
    participant BC as BillingCacheService
    participant R as Redis

    C->>M: HTTP Header<br/>Authorization: Bearer sk-xxx<br/>(or x-api-key / x-goog-api-key)
    M->>M: 拒绝 query 参数中的 key（防泄漏）
    M->>S: GetByKey(sk-xxx) ↔ AuthCache L1+L2
    S->>R: GET auth_cache:{key}
    alt 缓存命中
        R-->>S: APIKey + User + Group
    else 缓存未命中
        S->>S: 查 Postgres，回填 Redis（带 TTL）
        S-->>R: Pub/Sub 通知其他实例失效
    end
    S-->>M: APIKey

    M->>M: 状态判断（disabled/expired/quota_exhausted）
    M->>M: IP 白/黑名单校验<br/>（编译后的 CIDR 规则）
    M->>M: User.IsActive() 检查

    alt RunMode = Simple
        M-->>C: 跳过计费，放行
    else
        opt 订阅型分组
            M->>SUB: GetActiveSubscription(user, group)
            SUB->>SUB: ValidateAndCheckLimits<br/>(daily/weekly/monthly)
        end
        M->>M: Key 过期/quota 用尽判断（运行时再校验一次）
        opt 标准计费
            M->>M: User.Balance > 0 检查
        end
    end
    M->>R: TouchLastUsed (节流 30s)
    M->>C: c.Next() — 进入 Handler
```

亮点：
- **同一中间件兼容多种 Header**：`Authorization: Bearer`、`x-api-key`、`x-goog-api-key`（Gemini CLI），同时拒绝 `?key=` query 形式以防被 access log 截获泄漏（[api_key_auth.go:32-37](backend/internal/server/middleware/api_key_auth.go#L32)）。
- **鉴权与计费分离**：`/v1/usage` 路径仅鉴权、跳过计费门槛，方便 Claude Code 即便额度耗尽也能查询剩余用量（[api_key_auth.go:130](backend/internal/server/middleware/api_key_auth.go#L130)）。
- **简易模式 (RunMode=simple)** 跳过所有计费检查，适合个人/内部环境。

---

## 五、多账号池管理与智能调度

### 5.1 账号生命周期与状态机

`Account` 实体（[ent/schema/account.go](backend/ent/schema/account.go)）携带完整的运行时状态机字段：

| 字段 | 含义 | 写入时机 |
|------|------|---------|
| `schedulable` | 总开关，false 表示暂时不参与调度 | 后台禁用 / token 刷新中 |
| `rate_limited_at` / `rate_limit_reset_at` | 429 限流窗口 | 上游 429 响应 |
| `overload_until` | 529 过载冷却 | Anthropic/Antigravity 过载 |
| `temp_unschedulable_until` + `reason` | 临时不可调度 | 命中 `error_passthrough_rule` |
| `session_window_*` | Claude Pro 5h 会话窗口 | OAuth 会话起止 |
| `expires_at` / `auto_pause_on_expired` | 过期自动暂停 | 后台维护任务 |
| `priority` | 数值越小优先级越高 | 管理员配置 |
| `concurrency` / `load_factor` | 账号并发上限与负载权重 | 管理员配置 |
| `rate_multiplier` | 账号计费倍率快照 | 管理员配置 |

### 5.2 调度器全景

Sub2API 把"选哪个账号"做成了**分层调度器**。对 Anthropic / Gemini 用 `GatewayService.SelectAccountWithLoadAwareness`（[gateway_service.go:1403+](backend/internal/service/gateway_service.go#L1403)）；对 OpenAI 用专门的 `OpenAIAccountScheduler`（[openai_account_scheduler.go:243+](backend/internal/service/openai_account_scheduler.go#L243)）。

```mermaid
flowchart TD
    Start([SelectAccount<br/>group_id + session_hash + model]) --> CC[Claude Code 限制检查<br/>不符合可降级到 fallback_group_id]
    CC --> CP[渠道定价限制预检]
    CP --> STK{命中粘性会话?}

    STK -->|是, 且账号健康| RET1([返回粘性账号])
    STK -->|否, 或粘性失效| ROUTE{Group.model_routing_enabled?}

    ROUTE -->|是, 命中规则| L1[Layer 1: 模型路由优先<br/>仅在 routingAccountIDs 内选]
    ROUTE -->|否| L2

    L1 -->|候选非空| LBR1[Layer 1.5: 路由集内的粘性优先]
    L1 -->|候选为空| L2[Layer 2: 全量可调度账号]

    L2 --> FILT[过滤:<br/>- 同分组/混合调度<br/>- 模型支持/映射<br/>- 模型范围限流<br/>- Quota 剩余<br/>- WindowCost 剩余<br/>- RPM 剩余<br/>- 排除列表 excludedIDs]
    FILT --> LB[Layer 3: 负载感知<br/>优先级 + 最久未用 +<br/>当前并发 + 等待队列]
    LB --> ACQ[尝试获取账号并发槽位<br/>Redis ZSET 原子操作]

    ACQ -->|获取成功| WIN[绑定粘性会话<br/>+ 计入选中]
    ACQ -->|未获取到且非粘性账号| WAIT[返回 AccountWaitPlan<br/>调用方进入等待队列]

    WIN --> ENDOK([返回 AccountSelectionResult])
    WAIT --> ENDOK
    RET1 --> ENDOK
```

### 5.3 Failover（账号切换）状态机

在 [handler/gateway_handler.go:115+](backend/internal/handler/gateway_handler.go#L115) 中，每次请求都会进入 `FailoverState` 循环：上游 429/529/特定 5xx/网络异常时，把失败账号加入 `failedAccountIDs`，循环回到调度器换一个，最多重试 `MaxAccountSwitches` 次（默认 Anthropic 10，Gemini 3）。

```mermaid
stateDiagram-v2
    [*] --> SelectAccount
    SelectAccount --> AcquireSlot: 拿到账号
    AcquireSlot --> Forward: 拿到槽位
    AcquireSlot --> WaitQueue: 需等待
    WaitQueue --> Forward: 槽位释放
    WaitQueue --> RejectTooMany: 等待队列满
    Forward --> Success: 上游 2xx
    Forward --> StreamPartial: 流已写入字节
    Forward --> FailoverDecide: 上游失败

    FailoverDecide --> SelectAccount: 未耗尽，加入 excludedIDs
    FailoverDecide --> SingleAccountRetry: 单账号分组特例
    FailoverDecide --> Exhausted: 切换次数耗尽

    StreamPartial --> Exhausted: SSE 已发出禁止failover

    SingleAccountRetry --> Forward: 本地等待重试
    Success --> RecordUsage
    Exhausted --> WriteError
    RejectTooMany --> WriteError
    RecordUsage --> [*]
    WriteError --> [*]
```

源码：`FailoverState.HandleFailoverError` / `HandleSelectionExhausted`。**禁止 failover 的关键约束**：一旦 SSE 流已经写出部分字节给客户端，**不再切换账号**（会破坏流拼接），直接把当前账号的错误回给客户端（[gateway_handler.go:447-453](backend/internal/handler/gateway_handler.go#L447)）。

### 5.4 OpenAI 专用三层调度器

OpenAI 由于有 ChatGPT OAuth 的强会话语义、`previous_response_id` 链、WS Mode 等特性，单独写了一个调度器（`defaultOpenAIAccountScheduler`，[openai_account_scheduler.go:243+](backend/internal/service/openai_account_scheduler.go#L243)）：

```mermaid
flowchart LR
    REQ([OpenAI 调度请求]) --> L1{previous_response_id?}
    L1 -->|有| H1[Layer 1<br/>按 previous_response_id<br/>找上次的账号<br/>Transport 兼容性检查]
    L1 -->|无| L2
    H1 -->|未命中| L2

    L2{session_hash 粘性?} -->|有| H2[Layer 2<br/>取粘性绑定的账号]
    L2 -->|无| L3
    H2 -->|不健康| L3

    L3[Layer 3<br/>负载均衡 TopK 选择] --> METRICS[更新 EWMA 错误率 + TTFT]
    METRICS --> OUT([Account])
```

每层都记录 metrics（`stickyPreviousHitTotal` / `stickySessionHitTotal` / `loadBalanceSelectTotal`），通过 `SnapshotMetrics` 暴露给运维面板。

### 5.5 粘性会话（Sticky Session）

为什么需要：

1. 上下文连续性 — 同一会话被多次切换账号会触发上游的"缓存失效→重算 input tokens"，体验差、费用高；
2. ChatGPT OAuth 强绑定 `conversation_id`；
3. Antigravity 部分端点对客户端指纹敏感。

实现要点：

- 会话哈希由 `(ClientIP, UserAgent, APIKeyID, Conversation 标识)` 等组合生成（[gateway_handler.go:266-271](backend/internal/handler/gateway_handler.go#L266)）。
- 绑定存 Redis：`session:{groupID}:{sessionHash} → accountID`，TTL = 1 小时（[gateway_service.go:47](backend/internal/service/gateway_service.go#L47)）。
- 调度时优先取粘性账号；只有在粘性账号"失效（限流/过载/不支持模型）"时才解绑重新选。
- 切换账号时如果是粘性会话，可触发 **ForceCacheBilling** —— 把后续请求的 `input_tokens` 转为 `cache_read_input_tokens` 计费，反映真实成本结构（[gateway_service.go:70-80](backend/internal/service/gateway_service.go#L70)）。

### 5.6 模型映射与渠道限制

每个账号在 `extra` JSONB 中可保存 `model_mapping`（客户端请求模型 → 上游真实模型）。例如 Antigravity 的默认映射（[domain/constants.go:73-117](backend/internal/domain/constants.go#L73)）：

```
claude-opus-4-7         → claude-opus-4-7         （透传）
claude-opus-4-6         → claude-opus-4-6-thinking
claude-haiku-4-5        → claude-sonnet-4-6       （Antigravity 不支持 Haiku 降级）
gemini-2.5-flash-image-preview → gemini-2.5-flash-image
```

Bedrock 则按 region 自动改写前缀（`us.` / `eu.` / `apac.` / `jp.`）。这些映射在调度器的 `isModelSupportedByAccountWithContext` 阶段就被检查。

---

## 六、计费、用量统计与限额

### 6.1 计费维度

每次请求最多触及五种独立的"额度容器"：

| 容器 | 主体 | 单位 | 控制点 |
|------|------|------|--------|
| 用户余额 | `users.balance` | USD | 标准计费分组 |
| 订阅窗口额度 | `user_subscriptions.{daily,weekly,monthly}_used_usd` vs `groups.*_limit_usd` | USD | 订阅型分组 |
| API Key 配额 | `api_keys.quota` / `quota_used` | USD | Key 维度独立 |
| API Key 速率限制 | `api_keys.rate_limit_5h/1d/7d` 滚动窗口 | USD | 防止突发滥用 |
| 账号 Quota（部分类型） | Account 上的 daily/weekly 用量 | 视平台 | 上游订阅本身的额度 |

### 6.2 价格解析与计算

`BillingService`（[billing_service.go:117+](backend/internal/service/billing_service.go#L117)）按"动态价格 → 硬编码 fallback"两级查询：

- 动态价格：`PricingService` 从配置目录/远程拉取 LiteLLM 兼容的 `prices.json`；
- Fallback 价格（[billing_service.go:140-261](backend/internal/service/billing_service.go#L140)）：在源码里硬编码 Claude / GPT-5.x / Gemini 主要型号的输入、输出、缓存创建、缓存读取价格。

`ModelPricing` 还细分 priority service tier 与 flex tier 倍率、长上下文倍率、图片 token 单价等（[billing_service.go:44-66](backend/internal/service/billing_service.go#L44)）。

计费命令结构（[usage_billing.go:16-42](backend/internal/service/usage_billing.go#L16)）：

```go
type UsageBillingCommand struct {
    RequestID           string
    APIKeyID            int64
    RequestFingerprint  string         // 用于幂等
    RequestPayloadHash  string
    UserID, AccountID   int64
    Model, ServiceTier  string
    InputTokens, OutputTokens, CacheCreationTokens, CacheReadTokens int
    BalanceCost         float64        // → 扣用户余额
    SubscriptionCost    float64        // → 累加订阅 used
    APIKeyQuotaCost     float64        // → 扣 Key 配额
    APIKeyRateLimitCost float64        // → 累加 5h/1d/7d 窗口
    AccountQuotaCost    float64        // → 账号侧 Quota
}
```

`UsageBillingRepository.Apply` 在 PG 中以单条 SQL（CTE + UPDATE … RETURNING）原子完成所有扣减，保证幂等（按 `RequestFingerprint`）和事务一致性。

### 6.3 异步落账与 worker pool

请求结束后并不会同步写日志/扣费，而是把 `UsageBillingCommand` 投递到 **`UsageRecordWorkerPool`**（`backend/internal/service/usage_record_worker_pool.go`）：

- 多 worker 并发消费；
- 失败带退避重试；
- 重试上限内仍失败的会走 `BillingCircuitBreaker`（"计费异常时 fail-closed"，见 config `billing.circuit_breaker`）：即下次请求直接拒绝以免亏钱；
- 计费完成后通过 `BillingCacheService` 把热数据回写 Redis，下次鉴权直接命中。

### 6.4 用量统计

`usage_logs` 表（[ent/schema/usage_log.go](backend/ent/schema/usage_log.go)）记录字段非常详细：requested_model、upstream_model、model_mapping_chain、billing_tier、billing_mode、五类 token 计数、五项 cost、stream/duration_ms/first_token_ms/UA/IP… **只追加，不更新不删除**。

聚合面板：

- `OpsAggregationService` / `DashboardAggregationService` 周期性把原始 `usage_logs` 卷成日级 rollup；
- 实时面板通过 `ops_realtime` + WebSocket 推送 QPS、错误率、延迟分位；
- 渠道监控 `ChannelMonitor` 主动对账号做探测请求，校验可用性。

### 6.5 限流与并发控制

#### 6.5.1 用户/账号并发槽位

`ConcurrencyService`（[concurrency_service.go:86+](backend/internal/service/concurrency_service.go#L86)）以 Redis ZSET 实现：

- 键 `concurrency:user:{userID}` 和 `concurrency:account:{accountID}`；
- 成员为 `requestID`（进程随机前缀 + 自增序号）；
- ZADD + ZCARD 检查并发数 → 超限则进入等待队列；
- 进程启动会清理"上一代进程"遗留的槽位（防止崩溃造成的泄漏）；
- 每个握有槽位的请求**必须**在 defer 中释放（包含 ctx 取消的兜底）。

请求路径上的并发流控（[gateway_handler.go:211-249](backend/internal/handler/gateway_handler.go#L211)）：

```mermaid
flowchart LR
    R([Request]) --> W{用户 wait 队列<br/>< maxWait?}
    W -->|否| TooMany1[429 Too Many Pending]
    W -->|是| UC{用户并发<br/>< user.concurrency?}
    UC -->|否| UW[等待用户槽位<br/>带 timeout]
    UC -->|是| AC
    UW -->|超时/断开| TooMany2
    UW -->|获取到| AC{账号并发<br/>< account.concurrency?}
    AC -->|否| AW[等待账号槽位]
    AC -->|是| FW[Forward Upstream]
    AW -->|超时| TooMany3
    AW -->|获取到| FW
    FW --> REL[释放槽位 + 计费]
```

#### 6.5.2 Redis Lua 滑动窗口限流（中间件）

`middleware.RateLimiter`（[rate_limiter.go:28-100](backend/internal/middleware/rate_limiter.go#L28)）针对登录、注册、验证码、密码重置等敏感端点用 Lua 脚本实现原子 `INCR + PEXPIRE`，Redis 故障时支持 fail-open 或 fail-close 切换。

#### 6.5.3 RPM 限流（账号维度）

Anthropic OAuth/SetupToken 账号有 RPM 上限。`GatewayService.IncrementAccountRPM`（成功转发后递增计数）+ `isAccountSchedulableForRPM`（调度前预检）形成软限制：高并发下短暂超出可接受，但不会触发上游硬封禁。

#### 6.5.4 错误状态机驱动的"账号自我休眠"

`RateLimitService`（[ratelimit_service.go:111+](backend/internal/service/ratelimit_service.go#L111)）在上游返回 429/529/401/403 时根据策略：

- 429：解析 `Retry-After` → 设置 `rate_limit_reset_at`；
- 529：设置 `overload_until = now + cooldown`；
- 401：刷新 OAuth Token，刷新失败则禁用账号；
- 403：累计连续 N 次（默认 3）则进入 10 分钟冷却；
- 自定义 `error_passthrough_rule` 命中：设置 `temp_unschedulable_until` + 原因；
- "池模式 / 自定义错误码"：管理员可配置只对部分状态码标记。

调度器在选取候选时通过 `isAccountSchedulableForSelection` / `isAccountSchedulableForModelSelection` 跳过处于这些状态的账号。

#### 6.5.5 限额维度小结

```mermaid
graph TB
    REQ[Inbound Request] -.限制.-> L1[用户余额/订阅额度<br/>BillingCacheService]
    REQ -.限制.-> L2[API Key Quota / 5h / 1d / 7d<br/>APIKeyRateLimitData]
    REQ -.限制.-> L3[用户并发 + Wait Queue<br/>ConcurrencyService - User]
    REQ -.限制.-> L4[账号并发 + Wait Queue<br/>ConcurrencyService - Account]
    REQ -.限制.-> L5[账号 RPM 软限<br/>RPM Cache]
    REQ -.限制.-> L6[分组 RPM 限制]
    REQ -.限制.-> L7[Redis Lua 端点级滑动窗口<br/>middleware.RateLimiter]
    REQ -.限制.-> L8[Claude Code 版本/UA 检查<br/>ClaudeCodeValidator]
    REQ -.限制.-> L9[内容审核 ContentModerationService]
    REQ -.限制.-> L10[IP 白/黑名单<br/>per API Key]
```

---

## 七、给 Claude Code / Codex 做兼容接口

Sub2API 把 Claude Code、Codex、Gemini CLI 这些"原生 CLI 客户端"作为一等公民。

### 7.1 Claude Code 识别

`ClaudeCodeValidator`（[claude_code_validator.go:14-130](backend/internal/service/claude_code_validator.go#L14)）按 claude-relay-service 的成熟规则做**四步验证**：

```mermaid
flowchart TD
    A([HTTP Request]) --> S1{User-Agent matches<br/>'claude-cli/x.x.x'?}
    S1 -->|否| FAIL([非 Claude Code])
    S1 -->|是| S2{Path 包含 'messages'?}
    S2 -->|否| OK([Claude Code 认证通过])
    S2 -->|是| S3{max_tokens=1<br/>+ Haiku 探测?}
    S3 -->|是| OK
    S3 -->|否| S4[严格校验:<br/>1) system prompt 与官方模板<br/>Dice 相似度 ≥ 0.5<br/>2) X-App / anthropic-beta /<br/>anthropic-version 头非空<br/>3) metadata.user_id 格式正确]
    S4 -->|全部通过| OK
    S4 -->|任一失败| FAIL
```

- **Dice 系数（bigram 相似度）** 用于宽松匹配真实 Claude Code 与镜像/伪装客户端；
- 版本号通过正则提取，并与 `setting.min_claude_code_version` / `max_claude_code_version` 比较；
- 用 `claude_code_only` 分组开关 + `fallback_group_id` 实现"原生 Claude Code 专属分组 / 非 CC 客户端降级到通用分组"。

### 7.2 Codex CLI / OpenAI Responses 兼容

#### 7.2.1 路径别名

为了无侵入接入 Codex CLI（其默认 Base URL 含 `/backend-api/codex`），Sub2API 同时暴露：

- `POST /v1/responses` / `POST /responses`（带和不带 `/v1`）；
- `GET /v1/responses` → WebSocket Mode（Codex 0.125+ 默认）；
- `POST /backend-api/codex/responses` / `GET /backend-api/codex/responses` 直接别名（[gateway.go:143-149](backend/internal/server/routes/gateway.go#L143)）。

#### 7.2.2 模型名标准化

Codex 客户端会发送非常多形如 `gpt-5.3-codex-high` / `gpt-5.4-mini-medium` / `codex-mini-latest` 的请求模型，`codexModelMap` + `codexVersionModelPrefixes`（[openai_codex_transform.go:9-64](backend/internal/service/openai_codex_transform.go#L9)）把它们统一规整到上游真正存在的模型 ID（如 `gpt-5.3-codex` / `gpt-5.3-codex-spark`）。这也是 [DEV_GUIDE.md 坑10](DEV_GUIDE.md#坑-10前端测试看似正常但后端调用失败模型映射被批量误改) 提到的关键映射点。

#### 7.2.3 两种上游路径

OpenAI 账号根据 `Type` 分流：

- `oauth` 类型 → 走 `https://chatgpt.com/backend-api/codex/responses`（ChatGPT 内部 API，复用浏览器登录的 cookie/access token）；
- `apikey` 类型 → 走 `https://api.openai.com/v1/responses`（Platform API）；
- WebSocket Mode → 复用 `openai_ws_pool` 长连接池，自动重连（默认重连 5 次，指数退避 120ms~2s）。

#### 7.2.4 OpenAI ↔ Anthropic 协议互转

`openai_messages_bridge.go`、`openai_messages_dispatch.go`、`gateway_forward_as_chat_completions.go`、`gateway_forward_as_responses.go` 实现了双向翻译：

- 客户端发 Anthropic `/v1/messages` ，分组平台是 OpenAI → 翻译成 `chat/completions` 或 `responses` 转发到 OpenAI，再把响应翻译回 Anthropic SSE；
- 反之亦然。

这就让"Claude Code 客户端 + OpenAI 账号"成为可行：用户拿 OpenAI 配额跑 Claude Code，前提是分组里勾选了 `allow_messages_dispatch` 并配好 `messages_dispatch_model_config`。

### 7.3 Gemini CLI / Antigravity 双形态

- Gemini CLI 直接打 `/v1beta/models/{m}:streamGenerateContent` —— 路由用通配符 `*modelAction` 捕获 `:action`（因为 Gin 把 `:` 当 param 标记，得用通配符兜底，[gateway.go:128-130](backend/internal/server/routes/gateway.go#L128)）。
- Antigravity 同时承载 Claude 模型（`/antigravity/v1/messages`）和 Gemini 模型（`/antigravity/v1beta`）；它们用 `middleware.ForcePlatform(PlatformAntigravity)` 强制选 Antigravity 账号，避免和 Anthropic / Gemini 原生账号"串台"（README 反复强调："不能在同一上下文中混合使用，请通过分组功能做好隔离"）。
- 也可选"混合调度"：在 Antigravity 账号上开启 `mixed_scheduling`，让它出现在通用 `/v1/messages` 调度池里，与原生 Claude 一起被选择。

### 7.4 TLS 指纹 / 浏览器伪装

`pkg/tlsfingerprint/` + `tls_fingerprint_profile.go` 实现可配置 TLS Client Hello 指纹（ja3 类）——主要针对 ChatGPT/Antigravity 等对 TLS 指纹敏感的上游，避免连接被识别为非官方客户端。

---

## 八、运维监控、支付与扩展

虽然不是用户问题的核心点，但完整性上简述：

| 模块 | 关键文件 | 作用 |
|------|---------|------|
| Ops 仪表盘 | `ops_dashboard.go` `ops_realtime.go` `ops_aggregation_service.go` | 实时 QPS / 错误率 / 延迟 / 账号可用性，含 WebSocket 推送 |
| 告警 | `ops_alert_evaluator_service.go` | 规则评估 + 邮件通知 + Silence 机制 |
| 渠道监控 | `channel_monitor_*.go` | 周期性主动探测账号 health + Token/限额 |
| 系统日志 | `ops_system_log_*.go` | 结构化日志落库 + 查询面板 |
| 内置支付 | `internal/payment/` `payment_service.go` `payment_webhook_provider.go` | EasyPay / Alipay / WeChat / Stripe 集成、订单生命周期、退款 |
| 卡密/优惠码 | `redeem_service.go` `promo_service.go` | 支持余额/订阅/并发等多类型 |
| 邀请返利 | `affiliate_service.go` | 三级冻结/有效期/上限可配 |
| 内容审核 | `content_moderation*.go` | 入参合规过滤 + 黑名单 + 用户封禁 |
| 数据备份 | `backup_service.go` | DB 备份/恢复 |
| 数据管理 | `data_management_grpc.go` | 通过 Unix Socket gRPC 调用宿主机进程 |
| 设置向导 | `internal/setup/` | 首次启动 Web 向导 |

---

## 九、端到端请求时序图（综合示例）

以 **Claude Code 客户端发起一次流式 `/v1/messages`** 为例，把所有模块串起来：

```mermaid
sequenceDiagram
    autonumber
    participant CC as Claude Code CLI
    participant GW as Gateway Router
    participant MW as APIKeyAuth MW
    participant H as GatewayHandler
    participant CMOD as ContentModeration
    participant CONC as ConcurrencyService
    participant BC as BillingCache
    participant SCH as GatewayService<br/>(Scheduler)
    participant FWD as Forward Pipeline
    participant ANT as Anthropic Upstream
    participant USAGE as UsageRecord WorkerPool
    participant DB as PostgreSQL
    participant RD as Redis

    CC->>GW: POST /v1/messages<br/>Authorization: Bearer sk-xxx<br/>User-Agent: claude-cli/2.1.22<br/>SSE stream=true
    GW->>MW: 进入中间件链
    MW->>RD: 查 auth_cache:{key}
    RD-->>MW: APIKey + User + Group
    MW->>MW: IP 白名单 / 状态 / 余额 / 订阅校验
    MW-->>H: c.Next() — 注入 APIKey/AuthSubject

    H->>H: ClaudeCodeValidator (UA + system prompt Dice ≥ 0.5)
    H->>H: 解析请求体，提取 model/stream/max_tokens
    H->>CMOD: 风控检查
    CMOD-->>H: 通过

    H->>CONC: 增加用户 wait_count
    H->>CONC: AcquireUserSlot(userID, concurrency)
    CONC->>RD: ZADD concurrency:user:{userID} requestID
    RD-->>CONC: 获取成功
    CONC-->>H: userReleaseFunc

    H->>BC: CheckBillingEligibility (Wait后二次)
    BC-->>H: 通过

    H->>H: GenerateSessionHash(ip, ua, apikey, conversation)
    H->>RD: GET session:{gid}:{sessionHash}
    RD-->>H: 已绑定 accountID

    H->>SCH: SelectAccountWithLoadAwareness
    SCH->>RD: 读取 windowCost / RPM prefetch
    SCH->>DB: ListSchedulableByGroupIDAndPlatform
    DB-->>SCH: 候选账号集
    SCH->>SCH: Layer 1 (model_routing) → Layer 2/3 (load-aware)
    SCH->>CONC: tryAcquireAccountSlot(accountID, account.concurrency)
    CONC->>RD: ZADD concurrency:account:{accountID}
    RD-->>CONC: 成功
    SCH-->>H: AccountSelectionResult + ReleaseFunc

    H->>H: BindStickySession(gid, sessionHash, accountID)
    H->>FWD: Forward(ctx, account, body)
    FWD->>FWD: TokenProvider.Refresh (若 OAuth 临期)
    FWD->>FWD: 应用 model_mapping / 改写 headers / TLS 指纹
    FWD->>ANT: POST api.anthropic.com/v1/messages?beta=true<br/>(SSE)
    ANT-->>FWD: SSE event_stream
    loop SSE 流
        FWD-->>CC: 逐 chunk 透传
    end
    ANT-->>FWD: message_stop
    FWD-->>H: ForwardResult{usage, model, ...}

    H->>CONC: 释放账号槽位 + 用户槽位
    H->>USAGE: 投递 UsageBillingCommand
    USAGE->>DB: INSERT usage_logs + UPDATE balance/quota/limits<br/>(单 SQL 幂等)
    USAGE->>RD: 更新 BillingCache (热数据)
    USAGE->>RD: 更新 APIKeyRateLimit 窗口

    Note over H,RD: RPM 计数递增，<br/>账号 LastUsedAt 节流更新
```

---

## 十、关键设计取舍与亮点

1. **协议入口与上游解耦** —— "客户端协议 × 上游平台"是个矩阵，Sub2API 用 `Group.Platform + ForcePlatform + 处理器动态分流`三件套覆盖全部组合，新增平台只需扩展平台常量和适配子包，路由层不变。

2. **账号是带状态机的资源对象** —— `schedulable / rate_limited / overload_until / temp_unschedulable / session_window` 等字段把"账号当前能不能用、什么时候能用"完全显式化，让调度器和管理后台共享一致视图。

3. **粘性会话 + 失败转移的边界** —— 通过"流是否已写出字节"作为禁止 failover 的硬约束，是流式 SSE 中转的常见正确实现方式（避免半截响应被另一个账号续写出错误）。

4. **限流分层** —— 八层限流（用户余额/订阅、Key 额度、Key 5h/1d/7d、用户并发、账号并发、账号 RPM、端点 Lua、内容审核、IP 白名单）每层职责单一可独立配置，故障域小。

5. **计费命令 + 幂等 fingerprint** —— `UsageBillingCommand.RequestFingerprint` 让落账过程对重试天然幂等，配合 worker pool 异步落账可以承受短暂数据库抖动，再加 `billing.circuit_breaker` 兜底防止"计费失败但请求成功"的灰色损失。

6. **Claude Code 强校验 + 版本闸门** —— 用 Dice 系数模糊匹配 system prompt + 严格 header 列表，可拒绝伪装客户端；版本最大/最小区间可绕过 Anthropic 临时下线某些版本的影响面。

7. **OpenAI 多形态共存** —— 同时支持 ChatGPT OAuth、Platform API Key、Codex WS、`previous_response_id` 链；为此专门写了三层调度 + EWMA 误差率/TTFT 学习。

8. **Ent ORM + 单 SQL 原子操作** —— 计费扣减用 CTE/UPDATE…RETURNING 在一次 SQL 完成，避免多步事务死锁，同时减少 PG 往返。

9. **运行模式 `simple / saas`** —— Simple 模式跳过所有计费校验，部署到内部即可"裸跑"；SaaS 模式有完整支付/订阅/邀请返利/封禁链路。

10. **Wire DI + 大量接口抽象** —— Service 层几乎所有外部依赖（cache、repo、token provider、scheduler、HTTP upstream）都接口化，配合 Wire 让单元测试可以用 stub 替换；test 文件密度极高（service 目录测试文件 200+）。

---

## 十一、可能的改进方向（参考性）

- **Service 文件规模** — `gateway_service.go` 已 4000+ 行，建议拆 `gateway_select.go` / `gateway_forward.go` / `gateway_billing.go` 等子文件（虽然已有部分分散文件）。
- **`forcePlatform` ↔ `Group.platform` 一致性约束** — 目前在多处分支判断，可考虑在请求上下文中做一次解析，下游函数仅读 ctx。
- **WebSocket 模式可观测性** — Codex WS pool 的连接数 / 等待数 / 重连指标可以更显式地投到 Ops 面板。
- **价格 JSON Hot Reload** — 当前依赖周期任务，热更新事件总线可以让管理员手动改价更即时生效。
- **更精细的"账号健康分"** — `OpenAIAccountScheduler` 已经用 EWMA 跟踪错误率/TTFT，可以把这套机制下沉到 Anthropic/Gemini 调度。

---

## 附：核心源文件速查

| 关注点 | 文件 |
|--------|------|
| 入口 | [backend/cmd/server/main.go](backend/cmd/server/main.go) |
| 路由 | [backend/internal/server/router.go](backend/internal/server/router.go) · [routes/gateway.go](backend/internal/server/routes/gateway.go) · [routes/admin.go](backend/internal/server/routes/admin.go) |
| API Key 鉴权 | [server/middleware/api_key_auth.go](backend/internal/server/middleware/api_key_auth.go) |
| Anthropic 网关主流程 | [handler/gateway_handler.go](backend/internal/handler/gateway_handler.go) · [service/gateway_service.go](backend/internal/service/gateway_service.go) |
| OpenAI 网关 | [handler/openai_gateway_handler.go](backend/internal/handler/openai_gateway_handler.go) · [service/openai_gateway_service.go](backend/internal/service/openai_gateway_service.go) · [service/openai_account_scheduler.go](backend/internal/service/openai_account_scheduler.go) |
| Gemini 兼容 | [service/gemini_messages_compat_service.go](backend/internal/service/gemini_messages_compat_service.go) · [handler/gemini_v1beta_handler.go](backend/internal/handler/gemini_v1beta_handler.go) |
| Antigravity | [service/antigravity_gateway_service.go](backend/internal/service/antigravity_gateway_service.go) · [pkg/antigravity/](backend/internal/pkg/antigravity/) |
| 计费 | [service/billing_service.go](backend/internal/service/billing_service.go) · [service/usage_billing.go](backend/internal/service/usage_billing.go) · [service/billing_cache_service.go](backend/internal/service/billing_cache_service.go) |
| 并发/限流 | [service/concurrency_service.go](backend/internal/service/concurrency_service.go) · [service/ratelimit_service.go](backend/internal/service/ratelimit_service.go) · [middleware/rate_limiter.go](backend/internal/middleware/rate_limiter.go) |
| Claude Code 检测 | [service/claude_code_validator.go](backend/internal/service/claude_code_validator.go) |
| Codex 转换 | [service/openai_codex_transform.go](backend/internal/service/openai_codex_transform.go) |
| Schema | [ent/schema/account.go](backend/ent/schema/account.go) · [ent/schema/api_key.go](backend/ent/schema/api_key.go) · [ent/schema/group.go](backend/ent/schema/group.go) · [ent/schema/usage_log.go](backend/ent/schema/usage_log.go) |
