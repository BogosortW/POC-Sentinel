# POC Sentinel

POC Sentinel 是一个 Burp Suite 主动 POC 检测扩展。它以 **Proxy、Repeater、Intruder** 中已经产生或正在产生的 HTTP 流量为基准，读取外部 YAML POC，构造额外的探测请求，匹配响应后把结果展示在扩展内，并可按设置写入 Burp Scanner / Site map。

它的核心模型是：

```text
Burp 流量（请求 + 响应）
        │
        ▼
选择一个或多个启用的 YAML POC
        │
        ▼
以原始请求的 host / port / scheme 为边界，按 POC 构造探测请求
        │
        ▼
发送探测请求 → 匹配响应 → 生成 Finding → 展示 / 报告
```

POC 采用声明式 YAML，不执行任意 Java、Python 或 shell 代码。扩展本身不内置 POC；POC 文件位于扩展 JAR 同目录的 `pocs/` 文件夹，或用户目录的回退位置。

---

## 目录

- [1. 能力边界](#1-能力边界)
- [2. 环境要求](#2-环境要求)
- [3. 安装与目录布局](#3-安装与目录布局)
- [4. 快速开始](#4-快速开始)
- [5. 界面说明](#5-界面说明)
- [6. 扫描模型](#6-扫描模型)
- [7. 配置入口](#7-配置入口)
- [8. POC 管理](#8-poc-管理)
- [9. 结果与报告](#9-结果与报告)
- [10. 构建与测试](#10-构建与测试)
- [11. 安全与授权](#11-安全与授权)
- [12. 文档索引](#12-文档索引)
- [13. 许可证](#13-许可证)

---

## 1. 能力边界

### 1.1 解决的问题

- 在真实 Burp 流量上复用已认证会话和请求上下文，验证 Spring Boot Actuator、Swagger、Druid、Nacos、Eureka、`.env`、`.git/config`、CORS 等常见暴露面。
- 通过 POC 声明多步骤请求、固定路径探测、目录回溯、参数变异、payload 枚举和响应规则，不需要为每个检测点编写 Java 代码。
- 支持 `{{nonce}}` 随机值、强制 HTTP/1.1 和 `raw_path` 路径保留，用于需要 cache-busting 或特殊路径形态的复杂检查。
- `parameters` 支持 Query、Form、Cookie、Header、JSON 和 XML 字段变异；支持 `set/add/append/remove`，`in: body` 自动识别格式，`each: true` 可自动逐参数/逐叶子生成请求。
- 把命中的证据、请求、响应和修复建议统一展示，并可选写入 Burp 的 Scanner / Site map。
- 对同一主机、同一上下文或同一端点做去重和限速，降低重复请求和对目标的影响。

### 1.2 不提供的能力

- 不提供被动匹配模式。所有 POC 都必须定义至少一个主动请求步骤。
- 不执行 POC 中的脚本、表达式语言或任意代码。
- 不提供 OAST / Collaborator 回连判定；盲 SSRF、盲命令注入等需要外部回连的漏洞应结合 Burp Collaborator 或人工验证。
- 不自动绕过认证、不自动登录、不自动处理验证码。
- 不保证 POC 一定没有副作用。POC 会发送真实请求，是否安全取决于 POC 内容和目标业务。
- 不替代人工确认。匹配成功只代表响应满足规则，仍应结合证据判断业务影响。

---

## 2. 环境要求

| 项目 | 要求 | 说明 |
|---|---|---|
| JDK | 17 或更高 | 源码使用 Java 17 语法编译 |
| Burp Suite | 2024.12 或更高 | 使用 Montoya API 2024.12 |
| Montoya API | 2024.12 | 编译期依赖；运行由 Burp 提供 |
| SnakeYAML | 2.2 | 构建时嵌入 JAR，用于 YAML 解析 |
| 操作系统 | Windows / Linux / macOS | UI 为 Swing；路径处理兼容各平台 |

---

## 3. 安装与目录布局

### 3.1 发布目录

```text
dist/
├─ poc-sentinel-1.0.0.jar
└─ pocs/
   ├─ 01-actuator-env.yaml
   ├─ 02-actuator-heapdump.yaml
   ├─ 03-swagger.yaml
   ├─ 04-druid.yaml
   ├─ 05-nacos.yaml
   ├─ 06-eureka.yaml
   ├─ 07-cors.yaml
   ├─ 08-dotenv.yaml
   ├─ 09-git-config.yaml
   ├─ README.md
   └─ custom-poc-template.yaml.example
```

- `poc-sentinel-1.0.0.jar` 只包含扩展代码和 SnakeYAML，不包含 POC。
- `pocs/` 是外部 POC 目录，扩展启动时优先读取它。
- 移动 JAR 时建议同时移动整个 `pocs/` 文件夹，保持两者同级。
- 如果 JAR 同目录没有 `pocs/`，扩展回退到 `%USERPROFILE%\.pocsentinel\pocs`（Linux/macOS 为 `~/.pocsentinel/pocs`）。

### 3.2 加载到 Burp

1. 打开 **Extensions → Installed → Add**。
2. Extension type 选择 **Java**。
3. 选择 `poc-sentinel-1.0.0.jar`。
4. 确认出现 **POC Sentinel** 标签页。
5. 打开 **POC 管理**，确认 POC 列表来自预期的 `pocs/` 目录。

扩展卸载时会注销 HTTP Handler、停止扫描线程池并释放 UI 定时器。

---

## 4. 快速开始

1. 保持 JAR 与 `pocs/` 同级。
2. 在 Burp 中加载 JAR。
3. 打开 **扫描配置**：
   - 确认 **自动检测来源** 中 Proxy / Repeater / Intruder 的开关符合预期；
   - 如只测试授权范围，启用 **Host/Path 过滤** 并填写规则；
   - 按目标承受能力调整线程数、请求间隔、超时和每个 POC 最大请求数。
4. 打开 **POC 管理**，勾选需要运行的 POC。
5. 正常使用 Proxy、Repeater 或 Intruder 产生流量。
6. 在 **扫描结果** 查看 Finding；双击查看完整请求/响应；可发送到 Repeater 或导出 HTML。
7. 只检测单条请求时，在 Burp 请求上右键选择 **POC Sentinel：用 POC 检测选中请求**。

> 自动检测在收到响应后触发；没有响应的事务不会成为自动检测基准。

---

## 5. 界面说明

### 5.1 顶部状态栏

- **启用自动检测**：总开关。关闭后 Proxy / Repeater / Intruder 的响应不再自动触发 POC；右键手动检测仍可使用。
- **模式标签**：显示 `自动检测 ON/OFF`、来源缩写 `P-R-I` 和 Host/Path 过滤摘要。
- **底部统计**：流量数、自动任务数、POC 请求数、进行中任务数、发现数、队列丢弃数。

### 5.2 POC 管理

表格列：

| 列 | 含义 |
|---|---|
| 启用 | 该 POC 是否参与自动和手动检测；状态持久化 |
| ID | POC 唯一标识 |
| 名称 | 展示名称 |
| 等级 | Critical / High / Medium / Low / Information |
| 标签 | 用于搜索和分类 |
| 来源 | YAML 文件相对路径；侵入性 POC 会追加标记 |

主要操作：

- 搜索：按 ID、名称、标签、来源过滤；等级下拉框按严重等级过滤。
- `Ctrl+A`：选中当前筛选结果的全部行。
- 右键：批量启用、批量禁用、删除选中（删除必须确认）。
- **新建 POC**：填写 ID、名称、文件名，生成合法 YAML 骨架并直接进入编辑状态。
- **重载 POC**：重新扫描 POC 目录并清空去重窗口。
- **打开目录**：打开当前实际使用的 POC 目录。
- **加载日志**：查看加载错误、警告、目录路径和文件数量。

详情区：

- 选中 POC 后默认只读显示 YAML 原文。
- 点击 **编辑** 后才可修改。
- `Ctrl+S` 或 **保存并重载** 会先完整解析校验，再原子写回文件并重载。
- **还原** 放弃编辑并重新读取文件。
- 保存失败不会覆盖原文件。

### 5.3 扫描结果

表格列：

| 列 | 含义 |
|---|---|
| 时间 | 结果显示时间（本地时间 HH:mm:ss） |
| 等级 | POC 的严重等级 |
| POC | POC 名称 |
| 方法 | 实际探测请求的方法 |
| URL | 实际探测请求的 URL |
| 状态 | 响应状态码；无响应为 `-` |
| 响应包大小 | 完整 HTTP 响应（状态行 + 头 + 正文）的字节数，格式化为 B/KB/MB |
| 来源 | Proxy / Repeater / Intruder + 自动/手动 |

- 表格保留当前会话的全部 Finding，不设固定条数上限；结果过多时可用“清空”释放内存。
- 双击或 **查看详情** 打开请求、响应、概览三个标签页。
- **发送到 Repeater** 会使用 Finding 保存的请求快照创建 Repeater 标签页。
- **导出 HTML** 导出当前表格中的 Finding。
- **清空** 只清空扩展内列表，不删除已经写入 Burp Site map 的问题。

### 5.4 扫描配置

包含自动检测来源与行为选项、目标过滤、扫描配置、安全开关。每个参数的默认值、范围、作用和交互见 [docs/CONFIGURATION.md](docs/CONFIGURATION.md)。

### 5.5 使用说明

应用内简要说明和 POC 示例。完整规范以 `docs/` 为准。

---

## 6. 扫描模型

### 6.1 自动检测

1. `HttpHandler` 接收 HTTP 响应。
2. 忽略扩展自身发起的请求和 `ToolType.EXTENSIONS`。
3. 只接受 `PROXY`、`REPEATER`、`INTRUDER` 三种来源。
4. 检查自动检测总开关、来源开关、Host/Path 过滤、静态资源跳过。
5. 对每个启用的 POC：
   - 检查 `intrusive` 与全局侵入性开关；
   - 用 POC 的 `when` 规则过滤原始请求/响应；
   - 按 `scan_scope` 计算去重键；
   - 已在去重窗口内或正在执行的任务不再入队。
6. 任务进入有界线程池；工作线程执行 POC 的请求步骤和 payload。
7. 命中的 Finding 经过结果去重后发送给 UI 和 Burp 报告器。

### 6.2 手动检测

右键 **POC Sentinel：用 POC 检测选中请求**：

- 对选中的每个请求 × 每个启用的 POC 提交任务。
- 绕过：自动检测总开关、来源开关、Host/Path 过滤、静态资源跳过、自动去重。
- 仍然遵守：POC 启用状态、`when` 规则、`intrusive` 全局开关、每 POC 请求上限、超时、限速。
- 提交前会弹出确认，提示会发送额外请求。

### 6.3 请求边界

- 探测请求固定使用原始请求的 host、port、scheme，不允许 POC 覆盖目标。
- `follow_redirects: true` 时只跟随同主机重定向；跨主机重定向不跟随。
- 原始 Cookie、认证头等会被复制，适合复用已登录会话。
- 扩展自身发出的 POC 请求由 `TrafficGuard` 和 `EXTENSIONS` 来源双重排除，避免递归扫描。

### 6.4 目录回溯

`scan_scope: context` 的 POC 中，包含 `{{path.dir}}` 的步骤会从触发请求的目录开始，逐级回溯到根目录。例如请求：

```text
/prod-api/auth/login
```

Actuator POC 会依次生成：

```text
/prod-api/auth/actuator/env
/prod-api/actuator/env
/actuator/env
```

回溯请求、普通步骤请求和 payload 展开都计入 **每个 POC 最大请求数**。超过上限立即停止该 POC。

### 6.5 去重

- **任务去重**：由 `scan_scope` 决定键：
  - `host`：`POC + host:port`
  - `context`：`POC + host:port + 触发请求的上下文目录`
  - `endpoint`：`POC + 方法 + host:port + path`（path 不含 query）
- **结果去重**：`POC + 方法 + scheme://host:port + path`，自动检测结果在窗口期内只报告一次。
- 手动检测不参与结果去重。
- 重载、新建、保存、删除 POC 会清空去重窗口。

### 6.6 并发、队列和限速

- 主动任务由固定大小线程池执行，线程数默认 5，可配置为任意正整数（无上限）。
- 任务队列容量可配置为 0–10000：`0` 表示无界队列；正数表示有界队列，队列满时丢弃新任务并累计丢弃计数。
- 每个 POC 的请求总数受“每个 POC 最大请求数”限制（默认 20，范围 1–500）。
- 同一主机的主动请求之间至少间隔“同主机请求间隔”（默认 150ms）。
- 单个请求的有效超时：步骤显式设置 `timeout_ms` 时使用步骤值；未设置时使用全局主动请求超时。两者都会限制在 500–60000ms。

---

## 7. 配置入口

配置页分为四类：

1. **自动检测来源**：Proxy / Repeater / Intruder，以及跳过静态资源、写入 Burp。
2. **目标过滤（Host / Path）**：只影响自动检测；手动检测绕过。
3. **扫描配置（并发 / 超时 / 请求上限）**：线程数、每 POC 请求数、响应体上限、超时、间隔、去重窗口。
4. **安全开关**：允许侵入性 POC。

每个参数的完整说明、默认值、范围、持久化键和组合行为见 [docs/CONFIGURATION.md](docs/CONFIGURATION.md)。

---

## 8. POC 管理

### 8.1 POC 来源

- POC 全部是外部 `.yaml` / `.yml` 文件。
- JAR 内不包含 POC。
- 目录选择顺序：JAR 同目录 `pocs/` → 用户目录回退。
- 支持 3 层子目录；不设固定 YAML 文件数量上限；单文件最大 2MB。
- 忽略隐藏文件、`.md`、以 `.example` 结尾的文件。
- `.json` 文件不加载，并在加载日志中提示转换为 YAML。
- 同一目录内重复 `id` 会报错并保留第一个。

### 8.2 新建、编辑、删除

- **新建**：填写 ID、名称、文件名，生成最小合法骨架；默认匹配标记不会产生误报；创建后自动进入编辑。
- **编辑**：默认只读；点击“编辑”进入可修改状态；保存前解析校验，失败不覆盖；成功后原子替换并重载。
- **删除**：右键删除选中，必须二次确认；删除磁盘文件，不可恢复。
- **重载**：重新读取目录，应用新的启用状态偏好，并清空去重窗口。

### 8.3 启用状态

- YAML 中的 `enabled` 只决定新 POC 首次出现时的默认勾选状态。
- 之后在 UI 中的勾选/取消会持久化到 Burp 扩展偏好，并覆盖 `enabled`。
- 删除 POC 不会自动清理其已有偏好键；重新出现同 ID 时会沿用上次选择。

完整 POC 编写规范见 [docs/POC_FORMAT.md](docs/POC_FORMAT.md)。

---

## 9. 结果与报告

### 9.1 结果预览

选中一条结果后，下方按固定字段和分节显示：

- 严重等级、置信度、来源、时间、POC、请求、状态
- `[说明]`
- `[证据]`

长内容会保留换行；预览对说明和证据分别截断，并标注“内容已截断”。

### 9.2 扫描详情概览

概览使用统一纯文本分节：

```text
[基本信息]
[漏洞说明]
[检测详情]
[证据]（当检测详情未包含证据时）
[修复建议]
[参考资料]
```

请求和响应标签页显示原始 HTTP 文本。正文按 `Content-Type` 的 `charset` 解码；缺省使用 UTF-8，并识别 UTF-8/UTF-16 BOM。响应体在 Finding 中最多保留 64KB，请求体保留完整快照用于 Repeater。

### 9.3 写入 Burp

开启 **将结果写入 Burp Scanner / Site map** 后：

- 每条 Finding 通过 `api.siteMap().add` 写入。
- 标题格式：`[POC Sentinel] <POC 名称>`。
- `Critical` 在 Burp 中映射为 `High`；其余等级按 High/Medium/Low/Information 映射。
- 关闭该开关只影响 Burp 报告，不影响扩展内结果列表。

---

## 10. 构建与测试

### 10.1 PowerShell 构建

```powershell
$env:MONTOYA_JAR = "C:\path\to\montoya-api-2024.12.jar"
$env:SNAKEYAML_JAR = "C:\path\to\snakeyaml-2.2.jar"
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

产物：

```text
dist/poc-sentinel-1.0.0.jar
dist/pocs/
```

`build.ps1` 会：

1. 编译主源码和测试源码；
2. 复制资源；
3. 将 SnakeYAML 类嵌入 JAR；
4. 运行 SelfTest、UI 冒烟测试、扩展生命周期测试；
5. 打包 JAR；
6. 确认 JAR 内不含 POC；
7. 将外部 `pocs/` 复制到 `dist/pocs/`。

跳过测试：

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1 -SkipTests
```

### 10.2 Maven 构建

```bash
mvn package
```

Maven 将 JAR 输出到 `target/`，并把外部 POC 复制到 `target/pocs/`。运行扩展时保持二者同级。

### 10.3 测试范围

- `SelfTest`：POC 加载/解析、模板、参数变异、匹配、去重、目标过滤、路径回溯、请求上限、结果格式化。
- `UiSmokeTest`：Swing 界面构建、Ctrl+A 筛选全选、YAML 编辑/保存、POC 新建/删除。
- `ExtensionSmokeTest`：SuiteTab、HttpHandler、右键菜单注册与卸载。

---

## 11. 安全与授权

- POC 检测会向目标发送额外 HTTP 请求，可能触发 WAF、产生日志、写入数据或影响业务。
- 只对明确授权的目标使用。
- 建议先用 **Host/Path 过滤** 限定自动检测范围，再逐步扩大。
- 侵入性 POC 需要单独开启全局开关；关闭时自动和手动都不会执行。
- 单 POC 请求上限、线程数、同主机间隔、超时共同限制请求规模。
- POC 只能访问原始请求的 host/port/scheme，避免被重定向到第三方目标。
- 不要把真实生产密钥写入 `variables`；POC 文件应按敏感配置管理。

---

## 12. 文档索引

| 文档 | 内容 |
|---|---|
| [docs/CONFIGURATION.md](docs/CONFIGURATION.md) | 所有扫描配置、过滤规则、默认值、范围、持久化和组合行为 |
| [docs/POC_FORMAT.md](docs/POC_FORMAT.md) | POC YAML 每个字段、匹配类型、证据、参数变异、模板变量、限制和示例 |
| [docs/DESIGN.md](docs/DESIGN.md) | 架构、数据流、线程模型、请求构造、去重、报告、安全设计 |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | 加载、扫描、路径回溯、结果、UI 和性能问题的排查 |
| [pocs/README.md](pocs/README.md) | 外部 POC 目录的操作手册和文件规则 |

---

## 13. 许可证

本项目使用 MIT License，详见 [LICENSE](LICENSE)。SnakeYAML 使用 Apache License 2.0，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
