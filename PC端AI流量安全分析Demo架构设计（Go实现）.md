
# PC 端 AI 流量安全分析 Demo 架构设计（Go 实现）

> **文档定位**
> 本文描述**已经落地的实现**，不是规划草案。规划侧见 [PC端AI流量安全分析Demo规划（正向代理与OpenAI）](PC%E7%AB%AFAI%E6%B5%81%E9%87%8F%E5%AE%89%E5%85%A8%E5%88%86%E6%9E%90Demo%E8%A7%84%E5%88%92%EF%BC%88%E6%AD%A3%E5%90%91%E4%BB%A3%E7%90%86%E4%B8%8EOpenAI%EF%BC%89)，产品与市场侧见 [AI Agent安全网关产品分析（SMB视角）](AI%20Agent%E5%AE%89%E5%85%A8%E7%BD%91%E5%85%B3%E4%BA%A7%E5%93%81%E5%88%86%E6%9E%90%EF%BC%88SMB%E8%A7%86%E8%A7%92%EF%BC%89)。
> 代码位置：[yuylong/LensGate](https://github.com/yuylong/LensGate)

## 1. 目标与约束

### 1.1 要实现什么

在 PC 上截获 HTTP/HTTPS 流量，识别其中的 **OpenAI 兼容协议**调用，抽取通信内容，对危险流量产生告警并落盘，其余流量原样放行。

### 1.2 三条硬约束（来自规划调整）

| 约束 | 落地方式 |
| --- | --- |
| 代理与检测引擎用 Go | 单个 module `lensgate`，零第三方依赖，`go build` 得单二进制 |
| 不能只看域名，要识别 OpenAI 协议 | 路径形态 + JSON Schema + 认证/SDK 头 + 响应 `object` / SSE 事件，四级置信度 |
| 切换收发接口即可兼容透明代理 | 接入层抽象为 `ingress.Handler`，核心管线不 import 任何 `internal/ingress/*` |

> **架构底线**
> `internal/pipeline` 对「流量是怎么来的」完全无感。它只接收 `(ctx, model.ConnMeta, http.ResponseWriter, *http.Request)`。这条边界决定了后续能否低成本移植到网关设备。

## 2. 总体架构

```mermaid
graph TD
    A[应用 / 浏览器 / IDE / Agent] -->|显式代理 CONNECT| B[ingress/explicit]
    A -->|透明重定向（模拟）| C[ingress/transparent]
    B --> D[ingress.Handler<br/>ctx + ConnMeta + Request]
    C --> D
    D --> E[pipeline]
    E --> F[proto/openai<br/>协议识别与解析]
    E --> G[detect<br/>规则检测与脱敏]
    E --> H[store<br/>JSONL + 环形缓冲 + 订阅]
    H --> I[api<br/>REST / SSE / 控制台]
    E --> J[上游 http.Transport]
    J --> K[真实 AI 服务]
```

### 2.1 分层职责

| 层 | 包 | 职责 | 不做什么 |
| --- | --- | --- | --- |
| 接入层 | `internal/ingress`、`ingress/explicit`、`ingress/transparent` | 把字节流还原成 HTTP 请求，填充 `ConnMeta` | 不解析业务、不检测、不落库 |
| TLS 层 | `internal/tlsmitm` | 本地 CA、按 SNI 动态签发叶子证书、证书缓存、系统信任导入 | 不理解 HTTP 语义 |
| 核心管线 | `internal/pipeline` | 请求读取/转发、响应流式回写、SSE 聚合、编排识别与检测、组装 Flow/Alert | 不感知接入方式 |
| 协议层 | `internal/proto/openai` | 分类器、请求/响应解析、SSE 增量解析 | 不做告警决策 |
| 检测层 | `internal/detect` | 规则匹配、证据脱敏、摘要脱敏 | 不做网络 IO |
| 存储层 | `internal/store` | JSONL 追加、内存环形缓冲、订阅广播 | 不做查询语言 |
| 展示层 | `internal/api` + `static` | REST、SSE 实时推送、内嵌控制台 | 不直接读文件 |

### 2.2 目录结构

```
cmd/
  lensgate/            网关入口：配置、CA、Store、管线、API、Ingress
  mock-openai/         本地 OpenAI 模拟服务（HTTP + 自签名 HTTPS）
  demo-client/         12 个演示场景客户端
internal/
  api/                 REST / SSE / 内嵌控制台（go:embed static）
  config/              JSON 配置与已知域名匹配
  detect/              规则引擎、脱敏
  ingress/             Handler 抽象、单连接 HTTP 服务、读写辅助
  ingress/explicit/    显式正向代理（CONNECT + MITM）
  ingress/transparent/ 透明代理模拟适配器
  mockopenai/          mock 服务实现
  model/               ConnMeta / Session / Flow / Alert / Usage
  pipeline/            转发与编排
  proto/openai/        分类器、解析器、SSE 解析器
  store/               JSONL + 环形缓冲 + 订阅
  tlsmitm/             本地 CA、签发、系统信任
```

## 3. 一次请求的完整生命周期

```mermaid
sequenceDiagram
    participant Cli as 客户端
    participant Exp as explicit proxy
    participant Mitm as tlsmitm
    participant Pipe as pipeline
    participant Up as 上游 AI 服务
    participant St as store/api

    Cli->>Exp: CONNECT api.example.com:443
    Exp-->>Cli: 200 Connection Established
    Cli->>Exp: TLS handshake (SNI=api.example.com)
    Exp->>Mitm: 按 SNI 取/签叶子证书
    Mitm-->>Cli: 本地签发的证书
    Cli->>Pipe: POST /v1/chat/completions
    Pipe->>Pipe: 读请求体、分类、解析
    Pipe->>Up: RoundTrip（复用连接池）
    Up-->>Pipe: 200 + SSE 分块
    Pipe-->>Cli: 边读边回写 + Flush
    Pipe->>Pipe: SSE 聚合、检测、脱敏
    Pipe->>St: AddFlow / AddAlerts（仅 AI 流量）
    St-->>Cli: /api/events SSE 实时推送控制台
```

关键步骤与代码位置：

1. **CONNECT 与 MITM**：`ingress/explicit` 返回 200，然后 `tls.Server` 握手，握手后把解密后的连接交给 `ingress.ServeHTTPConn`。
2. **请求读取**：`pipeline.Handle` 用 `readRequestBody` 读取，最多 `max_request_bytes`（默认 32 MiB），超限保留已有部分并把剩余流作为 `tail` 继续转发。
3. **识别**：`openai.ClassifyRequest` 给出置信度与变体；仅保留前 `max_inspect_body`（默认 4 MiB）用于检查。
4. **转发**：`http.Transport`（上游允许 h2、禁用自动压缩、不复用系统代理）发起 RoundTrip。
5. **回写与聚合**：逐块 `Write + Flush` 保证流式体验；同一份字节喂给 `SSEParser` 增量聚合，最多保留 5000 个事件。
6. **检测与落库**：`detect.Inspect` 产出 findings；`confidence == not_ai` 且无 findings 时**直接返回、不落盘**。

## 4. 接入层设计（可移植性的关键）

### 4.1 唯一契约

```go
type Handler func(ctx context.Context, meta model.ConnMeta, w http.ResponseWriter, r *http.Request)

type Ingress interface {
    Name() string
    Serve(ctx context.Context, h Handler) error
    Close() error
}
```

### 4.2 归一化元数据

```go
type ConnMeta struct {
    Ingress     string
    Src         netip.AddrPort
    Dst         netip.AddrPort
    DstHost     string   // CONNECT/SNI 还原出的目标主机
    DstPort     uint16
    OriginalDst netip.AddrPort // 透明/DNAT 场景的原始目标
    SNI         string
    ALPN        []string
    IsTLS       bool
}
```

`DstString()` 优先返回 `DstHost:DstPort`，所以在显式代理下 `dst` 是域名而不是 IP；`OriginalDst` 留给 DNAT/TProxy 场景。

### 4.3 现有两个实现

| 适配器 | 入口 | 说明 |
| --- | --- | --- |
| `explicit` | `CONNECT` + 明文 HTTP | 显式正向代理，MITM 后交给管线 |
| `transparent` | 固定 `Target` 监听 | 模拟「流量被重定向」：目标固定、按 SNI 签证书，复用同一 Handler |

两者元数据一致性由 `TestIngressParity` 覆盖。移植到网关设备时只需再加一个 `ingress` 实现（WFP / iptables / nftables / TProxy），其余代码不动。

> **为什么不用 `httputil.ReverseProxy`**
> 需要拿到完整请求体做识别、同时保持响应流式回写并聚合 SSE，还要统计 chunks/truncated。手写转发比改造 ReverseProxy 更可控。

## 5. TLS MITM 与证书信任

- **算法**：ECDSA P-256；CA 有效期 10 年，叶子证书 30 天；按 SNI 内存缓存 `*tls.Certificate`。
- **下游 ALPN**：只声明 `http/1.1`，规避 h2 多路复用的实现复杂度；现代客户端会自动降级。
- **上游证书校验**：默认严格校验，`upstream_insecure_skip_verify` 仅供本地自签名 mock。
- **自动信任**（Windows）：启动时调用系统 `certutil` 把 `data/ca/ca.pem` 写入 `CurrentUser\Root`，无需管理员；先按 SHA-1 指纹查存在性，幂等。
  - `-ca-store user`（默认）/ `machine`（写本机存储，需管理员）/ `none`（关闭）。
  - 非 Windows 平台只打印提示，由用户按发行版方式信任。
- **注意**：Firefox 使用独立 NSS 存储，需单独导入；已建立的 TLS 连接要重连才生效。

## 6. 协议识别（proto/openai）

### 6.1 四个信号

| 信号 | 来源 | 权重 |
| --- | --- | --- |
| 路径形态 | 正则匹配 API 变体 | 强 |
| JSON Schema | 请求体字段（`messages` / `input` / `instructions`） | 强 |
| 认证与 SDK 头 | `Authorization: Bearer`、`api-key`、`OpenAI-Beta`、`X-Stainless-*`、UA 含 openai/langchain | 中 |
| 响应强特征 | `object`（`chat.completion` / `response` / `list`）、SSE `[DONE]`、`response.*` 事件 | 强 |

域名只是**弱信号**，只用于在同等条件下提升等级。

### 6.2 置信度判定矩阵

| 路径 | Schema | 认证/已知域名 | 置信度 |
| --- | --- | --- | --- |
| ✓ | ✓ | ✓ | `confirmed` |
| ✓ | ✓ | ✗ | `compatible` |
| ✓ | ✗ | 任意 | `suspected` |
| ✗ | ✓ | 任意 | `suspected` |
| ✗ | ✗ | 任意 | `not_ai` |

响应返回后再由 `RefineWithResponse` 修正：未知域名 + 非标准路径但响应强特征成立时，可升到 `compatible`；路径已匹配且响应成立时可升到 `confirmed`。

### 6.3 支持变体

| 变体 | 路径 |
| --- | --- |
| `chat.completions` | `/v1/chat/completions`、`/api/v1/chat/completions`、`/openai/deployments/{id}/chat/completions` |
| `responses` | `/v1/responses`、`/openai/responses` |
| `embeddings` | `/v1/embeddings`、`/openai/deployments/{id}/embeddings` |

实测补充：`opencode.ai/inference/openai/v1/chat/completions`、`opencode.ai/inference/go/openai/v1/chat/completions` 这类前缀路径同样命中 `confirmed`，因为正则只锚定结尾的 `/v1/chat/completions`。

> **已知识别盲区**
> 路径版本号不是 `v1` 的服务（如 DeepSeek 裸路径 `/chat/completions`、智谱 `/api/paas/v4/...`、火山 `/api/v3/...`）会降级为 `suspected`，靠响应特征升到 `compatible`；Claude `/v1/messages`、Gemini 原生协议、ChatGPT 网页版 WebSocket 不在识别范围。

### 6.4 解析器

- **请求**：`model`、`stream`、`messages[*].role/content`、`instructions`、`input`、`tools`、`tool_calls`；多模态只保留 `[image]` / `[audio]` 占位。
- **响应**：非流式解析 `choices[*].message`、`output[*]`、`tool_calls`、`usage`；流式走 SSE 聚合。
- **Token**：兼容 `prompt_tokens/completion_tokens` 与 `input_tokens/output_tokens` 两套命名。
- **聚合坑位**：Responses 流式的 `response.completed` 与增量 delta 会重复文本，已用「有 delta 时忽略 completed 文本」修正。

## 7. 检测引擎（detect）

### 7.1 五条内置规则

| 规则 | 名称 | 级别 | 方向 | 触发要点 |
| --- | --- | --- | --- | --- |
| `DLP-001` | 凭据泄露 | high | 请求+响应 | `sk-`、`sk-ant-`、`AKIA`、`ghp_`、PEM 私钥头、Bearer、`api_key=` 式赋值 |
| `DLP-002` | 个人敏感信息 | medium | 请求+响应 | 邮箱、中国大陆手机号、身份证（含日期校验）、15~19 位卡号 |
| `PI-001` | 提示词注入/越狱 | high | 仅请求 | 忽略/无视/绕过指令、套取 system prompt、jailbreak/DAN/开发者模式 |
| `TOOL-001` | 危险工具调用 | high | 请求+响应 | 工具名含 exec/shell/cmd/write_file/curl/sql 等；参数含 `rm -rf`、`drop table`、`chmod 777` |
| `DISC-001` | 未知域名 AI 调用 | medium | 仅请求 | 置信度为 confirmed/compatible 且 host 不在 `known_ai_hosts` |

### 7.2 工程细节

- **每规则每请求最多 5 条**（`maxPerRule`），去重键为 `ruleID|fieldPath|evidence`；超出静默丢弃，避免刷屏。
- **注入检测每个文本片段只报第一条命中**。
- **证据脱敏**：`mask()` 保留首尾各 2~4 字符；`Redact()` 用于请求/响应摘要。
- **不检测请求头**：`Authorization` 里的 Key 不参与内容检测，否则每请求必告警；同时也不落盘。
- **误报来源**：银行卡正则 `(\d[ -]?){15,19}` 会命中长订单号、毫秒时间戳，这是当前最明显的噪声。

### 7.3 自定义规则

`config.json` 的 `rules[]` 支持 `keywords` 与 `regexps`，`direction` 取 `request` / `response` / `both`，编译失败的正则被忽略而不影响启动。

## 8. 存储与推送（store / api）

### 8.1 存储

- `data/flows.jsonl`、`data/alerts.jsonl` 追加写；启动时回读恢复。
- 内存环形缓冲：Flow 2000 条、Alert 1000 条。
- `Subscribe` 采用**非阻塞广播**：控制台慢不会拖慢转发链路。
- 落盘判定：`confidence != not_ai` 或存在 findings。

### 8.2 HTTP API

| 端点 | 说明 |
| --- | --- |
| `GET /api/status` | 版本、监听地址、已知域名、运行时长 |
| `GET /api/flows` | 流量列表 |
| `GET /api/alerts` | 告警列表 |
| `GET /api/stats` | 总量、按协议/置信度/模型/规则聚合 |
| `GET /api/rules` | 规则说明 |
| `GET /api/events` | SSE 实时推送 |
| `GET /api/ca.pem` | 下载根证书 |
| `GET /` | 内嵌控制台 |

### 8.3 控制台

- 深色单页，`go:embed` 打进二进制，无外部 CDN。
- 三个标签：流量 / 告警 / 规则；支持关键词搜索与置信度过滤；点击行展开详情（证据与摘要）。
- **流量表固定列宽**：`table-layout: fixed` + 百分比列宽（10/28/13/10/14/10/6/9），超长主机与路径单行省略号截断，内容变化不再引起列宽跳动。

## 9. 关键数据模型

```go
type Flow struct {
    ID, Ingress, Src, Dst, OriginalDst, SNI string
    Method, Host, Path string
    Status int
    ProtocolFamily, APIVariant, Confidence string
    Evidence []string
    Model string
    Stream bool
    Usage *Usage
    RequestSummary, ResponseSummary string
    ParseStatus []string
    Findings []Finding
    StartedAt, EndedAt time.Time
    DurationMS int
}
```

`ParseStatus` 是排障主入口：`request_parsed` / `request_parse_failed` / `request_truncated` / `sse_aggregated` / `upstream_error` / `response_parse_failed`。

> **隐私边界**
> Flow/Alert 结构本身不含请求头；正文只在内存保留截断副本；证据与摘要统一脱敏。

## 10. 运行与配置

### 10.1 启动

```powershell
go run ./cmd/mock-openai                      # 终端 1：mock 上游
go run ./cmd/lensgate -insecure-upstream      # 终端 2：网关
go run ./cmd/demo-client -scenario all        # 终端 3：12 个场景
```

### 10.2 入口参数

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `-config` | `config.json` | JSON 配置，缺失时用内置默认 |
| `-data` | `./data` | 数据目录 |
| `-proxy` / `-api` | `127.0.0.1:8080` / `:8081` | 代理与控制台 |
| `-transparent-target` / `-transparent-listen` | 空 / `127.0.0.1:8082` | 透明模拟 |
| `-insecure-upstream` | false | 跳过上游证书校验（仅 mock） |
| `-ca-store` | `user` | 自动导入根证书：user / machine / none |

### 10.3 配置结构

```json
{
  "proxy_addr": "127.0.0.1:8080",
  "api_addr": "127.0.0.1:8081",
  "data_dir": "./data",
  "max_inspect_body": 4194304,
  "max_request_bytes": 33554432,
  "upstream_insecure_skip_verify": false,
  "known_ai_hosts": ["api.openai.com", "chatgpt.com"],
  "rules": []
}
```

## 11. 验证结果

### 11.1 本地 mock 全场景

12 个场景全部 200，`total_flows=12`、`total_confirmed=12`、`total_alerts=26`（`DISC-001`×12、`DLP-001`×5、`DLP-002`×5、`PI-001`×1、`TOOL-001`×3）。流式 chat 的 usage 为 42/28/70，Responses 流式 36/22/58，摘要无重复。

### 11.2 真实服务

| 场景 | 结果 |
| --- | --- |
| `api.deepseek.com/v1/chat/completions` | `confirmed`，`chat.completions`，401（假 key）也能正确入库 |
| 官方裸路径 `/chat/completions` | 降级为 `suspected` |
| opencode IDE 流量 | `confirmed`、`deepseek-v4.1-flash`、`stream=true`、`sse_aggregated`、usage 正常 |
| `api5-normal.mchost.guru/.../messages` | 仅 `suspected`（Anthropic 形态，不在识别范围） |

> **实测提醒**
> PowerShell 5.1 下 `curl.exe -d {"a":1}` 会被错误转义成 `curl: (3) bad range specification`，导致 `request_parse_failed`、告警不触发。测试请把 JSON 写成 UTF-8 无 BOM 文件后用 `--data-binary @file`。

## 12. 与规划文档的差异

| 规划 | 实现 | 原因 |
| --- | --- | --- |
| YAML 配置 | JSON | 零依赖，保持单二进制 |
| SQLite | JSONL + 内存环形缓冲 | 同上，接口已隔离可替换 |
| WebSocket 推送 | SSE | 标准库直接支持，满足单向推送 |
| 下游 h2 MITM | 下游仅 HTTP/1.1，上游支持 h2 | 首版降复杂度 |
| 操作系统级透明代理 | 固定目标模拟适配器 | 验证上层复用，不写 WFP/iptables 驱动 |

## 13. 已知限制与演进方向

- 请求体先缓冲再转发，超大上传场景不适用（已做 tail 流式兜底）。
- 所有 HTTPS 都被 MITM，不信任本地 CA 的客户端会报证书错误。
- 告警只记录不阻断；策略引擎（阻断/改写/限流）待补。
- JSONL 不轮转，长期运行需按天切分或换 SQLite。
- 非 OpenAI 协议（Anthropic `/v1/messages`、Gemini）暂无专门解析器。
- 识别覆盖不足的路径版本号（`v3` / `v4` / 无版本）可放宽正则，让国产模型服务直接进 `confirmed`。
- 银行卡正则误报率高，建议加 Luhn 校验。

## 14. 测试

```powershell
gofmt -w . ; go vet ./... ; go test ./... ; go build ./...
```

覆盖点：四级置信度与变体匹配、Azure/OpenRouter 路径、SSE 增量聚合、Responses 流式不重复、工具调用聚合、五类规则、证据脱敏、存储环形缓冲与重启恢复、显式/透明接入元数据一致性。
