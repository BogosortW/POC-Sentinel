# POC YAML 规范

本文档定义 POC Sentinel 的 POC 文件格式（`schema: 1`）。

一个 POC 是一个 YAML 映射对象，描述：

1. 在什么 Burp 流量上触发（`when`）；
2. 发送哪些主动请求（`requests`）；
3. 每个请求如何从原始请求继承或变形（方法、路径、头、体、参数、payload）；
4. 响应满足什么条件才算命中（`match`）；
5. 命中后提取什么证据（`evidence`）；
6. 结果中展示什么详情和修复建议（`detail`、`remediation`）。

POC 是声明式数据，不执行代码。所有模板渲染、参数变异和匹配都在扩展内部的受限实现中完成。

---

## 1. 文件与语法基础

### 1.1 文件类型

- 只加载 `.yaml` / `.yml`。
- `.json` 文件不加载，会在“加载日志”中给出转换提示。
- 忽略隐藏文件、`.md` 和以 `.example` 结尾的文件。
- 文件按相对路径排序后加载；同一目录内 `id` 重复时保留第一个，后续文件报错。

### 1.2 目录和文件限制

- 最多递归 3 层子目录。
- 不设固定 YAML 文件数量上限；文件数量受磁盘、内存和启动加载时间影响。
- 单文件最大 2MB。
- 单文件 YAML 解析上限：400 万个码点、嵌套 30 层、集合别名 25 个。
- 禁止重复键（`allowDuplicateKeys=false`）。
- UTF-8 BOM 会在读取时自动剥离，不会进入字段名或第一行内容。

### 1.3 YAML 根节点

根节点必须是映射对象：

```yaml
schema: 1
id: my-poc
name: 我的 POC
severity: Low
confidence: Tentative
requests:
  - method: GET
    path: /probe
    match:
      condition: and
      rules:
        - source: response.status
          type: equals
          value: "200"
```

如果根节点是列表、标量或空内容，加载失败。

### 1.4 类型转换约定

- 布尔字段接受：`true/false`、`yes/no`、`1/0`、`on/off`。
- 整数字段接受 YAML 数字或可解析的整数字符串。
- 字符串字段会把数字、布尔等标量转换为字符串。
- `tags` 可以是列表，也可以是逗号分隔字符串；列表元素内部的逗号也会继续拆分。
- `references` 可以是列表，也可以是单个字符串。
- 未知字段不会报错，但不会被解析或执行；不要依赖拼写错误的字段。

---

## 2. 顶层字段

| 字段 | 类型 | 必填 | 默认 | 作用与行为 |
|---|---|---:|---|---|
| `schema` | 整数 | 否 | `1` | 格式版本。存在时必须是 `1`；其他值加载失败。 |
| `id` | 字符串 | 是 | — | POC 唯一标识。转换为小写后必须匹配 `[a-z0-9][a-z0-9._-]{2,63}`。用于启用偏好、去重和报告。 |
| `name` | 字符串 | 是 | — | 展示名称。去除首尾空白，最长 160 字符。出现在表格、结果、Burp 标题中。 |
| `type` | 字符串 | 否 | — | 兼容字段。只接受 `active` / `主动`；存在其他值时加载失败。检测能力由 `requests` 定义。 |
| `description` | 字符串 | 否 | 空 | 漏洞说明。结果概览 `[漏洞说明]` 和 Burp background 使用。 |
| `author` | 字符串 | 否 | `unknown` | 作者，仅元数据。空值回退为 `unknown`。 |
| `version` | 字符串 | 否 | `1.0` | POC 版本，仅元数据。空值回退为 `1.0`。 |
| `severity` | 字符串 | 是 | — | `Critical`、`High`、`Medium`、`Low`、`Information`；中文别名见 2.6。 |
| `confidence` | 字符串 | 是 | — | `Certain`、`Firm`、`Tentative`；中文别名见 2.6。 |
| `enabled` | 布尔 | 否 | `true` | 新 POC 首次出现时的默认启用状态。用户在 UI 中的选择会持久化并覆盖它。 |
| `intrusive` | 布尔 | 否 | `false` | 标记为侵入性。只有扫描配置开启“允许侵入性 POC”时才执行。 |
| `scan_scope` | 字符串 | 否 | `endpoint` | 自动任务去重范围：`host`、`context`、`endpoint`。也接受别名。 |
| `tags` | 列表/字符串 | 否 | 空 | 分类标签，用于搜索和管理。不参与扫描逻辑。 |
| `when` | 映射 | 否 | 所有请求 | 触发过滤器。只对满足条件的原始请求运行该 POC。 |
| `match` | 映射/列表 | 否 | — | 顶层默认匹配规则。步骤可以覆盖；至少一个层级必须提供。 |
| `evidence` | 映射 | 否 | — | 顶层默认证据提取。步骤可以覆盖。 |
| `detail` | 字符串 | 否 | 自动生成 | 结果详情模板。为空或渲染失败时使用默认详情。 |
| `remediation` | 字符串 | 否 | 通用建议 | 修复建议模板。为空或渲染失败时使用默认建议。 |
| `background` | 字符串 | 否 | 空 | 写入 Burp Issue 的背景说明。 |
| `references` | 列表/字符串 | 否 | 空 | 参考资料，显示在概览和 Burp Issue 中。 |
| `variables` | 映射 | 否 | 空 | 自定义变量。值会转为字符串，以 `{{var.名称}}` 使用。 |
| `stop_on_match` | 布尔 | 否 | `true` | 命中后是否立即结束整个 POC。`false` 时继续执行剩余步骤和 payload。 |
| `requests` | 列表 | 是 | — | 主动请求步骤，1–20 个。 |

### 2.1 `id` 的约束与用途

- 允许字符：小写字母、数字、点、下划线、短横线。
- 必须以字母或数字开头。
- 长度 3–64。
- 大小写输入会被转为小写，因此 `My-POC` 和 `my-poc` 是同一个 ID。
- 用于以下键：
  - UI 启用偏好：`pocSentinel.poc.enabled.<id>`；
  - 自动任务去重；
  - 结果去重；
  - 报告标题和结果归属。

ID 必须稳定。修改 ID 会被视为一个新的 POC，旧的启用偏好和去重记录不会自动迁移。

### 2.2 `enabled` 与用户选择

```yaml
enabled: false
```

- 只影响该 ID **第一次出现**时的默认勾选状态。
- 用户之后在表格中勾选/取消，会写入 Burp 扩展偏好。
- 重新加载或重启后，偏好优先于 YAML 的 `enabled`。
- 删除 POC 不删除偏好；同 ID 再次出现时沿用上次选择。

### 2.3 `intrusive` 的执行条件

```yaml
intrusive: true
```

执行该 POC 必须同时满足：

1. 扫描配置中“允许侵入性（intrusive）POC”开启；
2. POC 已启用；
3. `when` 匹配；
4. 自动模式下来源、Host/Path、静态过滤等也通过；手动模式仍需 `when` 和侵入性开关。

将 POC 标记为侵入性不会自动使它更危险或更安全；这是对使用者的显式提示。作者应在 `description` 和 `remediation` 中说明副作用。

### 2.4 `scan_scope` 的选择逻辑

| 值 | 别名 | 去重键 | 适用场景 | 不适用场景 |
|---|---|---|---|---|
| `host` | `主机` | `POC + scheme://host:port` | 完全与路径无关、每个主机只探测一次的根路径 | 步骤路径使用 `{{path.dir}}` / `{{path.context}}` |
| `context` | `dir`、`上下文`、`目录` | `POC + scheme://host:port + 触发请求的上下文目录` | 需要根路径 + 多级目录回溯的暴露面 | 每个参数/端点都要单独检测 |
| `endpoint` | `path`、`端点` | `POC + 方法 + scheme://host:port + path` | CORS、参数注入、逐端点检测 | 同一端点大量重复请求且只想每个主机跑一次 |

`scan_scope` 同时影响自动任务去重和 `{{path.dir}}` 目录回溯：

- `host`：每个主机只自动执行一次。步骤中不允许使用 `{{path.dir}}` 或 `{{path.context}}`，否则加载时报错，因为只执行一次无法覆盖后续目录。
- `context`：每个上下文目录都会得到一次执行机会；`{{path.dir}}` 步骤会逐级回溯父目录。
- `endpoint`：每个方法 + path 组合执行一次；不会自动回溯目录。

手动检测不使用这些去重键，但 POC 的 `scan_scope` 仍决定 `{{path.dir}}` 是否展开父目录。

### 2.5 等级和置信度的取值

`severity`：

| 规范值 | 可接受别名 | Burp 映射 |
|---|---|---|
| `Critical` | `严重`、`紧急` | High |
| `High` | `高` | High |
| `Medium` | `中` | Medium |
| `Low` | `低` | Low |
| `Information` | `info`、`informational`、`信息` | Information |

`confidence`：

| 规范值 | 可接受别名 |
|---|---|
| `Certain` | `确定` |
| `Firm` | `较确定` |
| `Tentative` | `推测` |

等级和置信度只影响展示、排序和 Burp 映射，不改变匹配逻辑。

### 2.6 `stop_on_match`

```yaml
stop_on_match: false
```

- `true`（默认）：任一请求命中后立即返回该 POC 的所有已产生 Finding，不再发送后续步骤或 payload。
- `false`：继续执行剩余步骤和 payload，可能产生多条 Finding；最终仍受结果去重影响。

适用：

- 根路径命中即可确认漏洞 → 保持 `true`，减少请求。
- 需要同时收集多个路径/多个 payload 的证据 → 设为 `false`。
- 目录回溯场景：如果希望即使某一级命中也要继续验证其他层级，设为 `false`；否则默认命中即停。

---

### 2.7 字段设计理由

| 字段 | 为什么这样设计 |
|---|---|
| `schema` | 给未来格式演进留出显式版本边界；当前只接受 1，避免旧/新语义混用。 |
| `id` | 需要稳定、可持久化、可作为偏好键和去重键的标识，因此限制字符集并统一小写。 |
| `name` | 结果和报告中需要人类可读标题，与稳定 ID 分离。 |
| `enabled` | POC 作者可以表达推荐初始状态，但最终是否执行由用户偏好决定，避免重载重置用户选择。 |
| `intrusive` | 副作用不能靠 POC 自己“声明安全”来判断，必须由使用者显式开启全局开关。 |
| `scan_scope` | 不同检测点的合理执行粒度不同：根路径每主机一次、上下文按目录、参数注入按端点；用 POC 级字段表达，避免全局策略一刀切。 |
| `when` | 先过滤原始流量，避免对无关页面、静态资源或错误响应发送探测请求；它与响应匹配是不同阶段。 |
| `match` | 用有限枚举规则表达“什么算命中”，可审计、可测试，不需要执行表达式或脚本。 |
| `evidence` | 命中判定和“展示什么证据”是两个问题；单独配置可以精确提取一行/一个捕获组，而不是把整个响应塞进结果。 |
| `requests` | POC 必须显式定义主动行为；不提供隐式请求，避免“加载即扫描”的不可见副作用。 |
| `variables` | 把重复出现的标记/占位符集中管理，降低多个步骤之间的不一致。 |
| `detail` / `remediation` | 检测逻辑与报告文案分离：同一份 YAML 既可用于扫描，也可生成可读结果。 |
| `stop_on_match` | 既要支持“确认即停”的低请求量模式，也要支持“收集多级证据”的完整模式。 |
| 外部 YAML 文件 | POC 可审计、可版本管理、可在不重新构建 JAR 的情况下调整；JAR 只保留执行引擎。 |

---

## 3. `when`：触发过滤器

`when` 在**原始 Burp 流量**上判断是否运行 POC。自动检测在收到响应后执行；手动检测在用户选中的请求/响应快照上执行。

```yaml
when:
  methods: [GET, POST]
  path_regex: '(?i)/api/'
  query_regex: 'token='
  request_body_regex: 'userId'
  response_body_regex: 'application/json'
  content_type_regex: 'json'
  status_in: [200, 401, 403]
```

| 字段 | 类型 | 默认 | 匹配对象 | 行为 |
|---|---|---|---|---|
| `methods` | 列表/字符串 | 空=全部 | 原始请求方法 | 转大写后精确匹配（因此 `get` 等于 `GET`）；列表内任一匹配即可 |
| `path_regex` | 正则 | 空=全部 | `request.path()`（含 query） | `find()` 子串查找，不是整串匹配 |
| `query_regex` | 正则 | 空=全部 | query 部分，不含 `?` | `find()` |
| `request_body_regex` | 正则 | 空=全部 | 原始请求体 | `find()` |
| `response_body_regex` | 正则 | 空=全部 | 原始响应体 | 响应为空时不匹配 |
| `content_type_regex` | 正则 | 空=全部 | 原始响应 `Content-Type` | 响应为空时不匹配 |
| `status_in` | 整数列表/字符串 | 空=全部 | 原始响应状态码 | 列表或 `"200,302"` 形式均可 |

规则逻辑：

- 所有非空条件之间是 **AND**。
- 空 `when` 或省略表示所有请求。
- 正则使用 `Pattern.DOTALL`，默认区分大小写；需要不区分大小写时在表达式内写 `(?i)`。
- `path_regex` 匹配的是包含 query 的路径字符串；只想匹配路径本身时，用 `^/api/` 锚定或更精确的表达式。
- `when` 只决定“是否运行”，不参与探测响应的 `match`。

为什么需要 `when`：避免对静态页面、无关接口、错误状态或没有认证上下文的流量运行 POC，降低请求量和误报。

---

## 4. `match`：命中规则

`match` 可以定义在 POC 顶层，也可以定义在单个请求步骤。

- 顶层 `match` 作为所有未单独定义 `match` 的步骤的默认值。
- 步骤自己的 `match` 优先于顶层。
- 如果步骤没有 `match` 且顶层也没有，加载失败。
- 顶层 `match` 可以写成规则列表，等价于 `condition: and`。
- 一个 `match` 最多 30 条规则；`rules` 不能为空。

### 4.1 结构

```yaml
match:
  condition: and
  rules:
    - source: response.status
      type: equals
      value: "200"
    - source: response.body
      type: regex
      value: '"propertySources"\s*:'
```

`condition`：

| 值 | 别名 | 语义 |
|---|---|---|
| `and` | `all`、`与` | 所有规则都为真才命中 |
| `or` | `any`、`或` | 任一规则为真即命中 |

规则列表简写：

```yaml
match:
  - source: response.status
    type: equals
    value: "200"
  - source: response.body
    type: contains
    value: "root"
```

等价于 `condition: and`。

### 4.2 规则字段

| 字段 | 类型 | 必填 | 默认 | 作用 |
|---|---|---:|---|---|
| `source` | 枚举 | 是 | — | 从请求或响应中取哪个值 |
| `type` | 枚举 | 否 | `contains` | 如何比较 |
| `value` | 字符串/列表 | 除 `exists` 外必填 | — | 比较值；列表会以逗号连接 |
| `name` | 字符串 | 否 | — | Header 名称；仅用于 headers 来源 |
| `negate` | 布尔 | 否 | `false` | 对匹配结果取反 |
| `case_sensitive` | 布尔 | 否 | `false` | 字符串比较和正则是否区分大小写 |

### 4.3 `source`

| 值 | 取值 | 说明 |
|---|---|---|
| `request.url` | 完整绝对 URL | 探测请求的 URL |
| `request.path` | 路径（含 query） | 探测请求的 path |
| `request.method` | 方法 | 探测请求的方法 |
| `request.headers` | 请求头 | 无 `name` 时每个头为 `Name: value`；有 `name` 时取该头的所有值 |
| `request.body` | 请求体 | 探测请求的 body |
| `response.status` | 状态码 | 响应不存在时不可用 |
| `response.headers` | 响应头 | 规则同请求头 |
| `response.body` | 响应体 | 响应不存在时不可用 |
| `response.content_type` | 响应 Content-Type | 响应不存在时不可用 |

Header 规则：

- 不写 `name`：所有头按 `Name: value` 组成候选列表，任一候选满足规则即匹配。
- 写 `name`：只取该名称的头，大小写不敏感；多个同名头会形成多个候选值。
- `name` 只能用于 headers 来源；用于其他来源会加载失败。

### 4.4 `type`

| 值 | 语义 | 大小写/空白 |
|---|---|---|
| `contains` | 候选值包含 `value` | 默认不区分大小写 |
| `regex` | 正则 `find()`，允许子串匹配 | 默认不区分大小写；`DOTALL` |
| `equals` | 候选值等于 `value` | 两边 `trim`；默认不区分大小写 |
| `starts_with` | 候选值以 `value` 开头 | 不 trim；默认不区分大小写 |
| `ends_with` | 候选值以 `value` 结尾 | 不 trim；默认不区分大小写 |
| `status_in` | 响应状态码属于 `value` 集合 | 可写列表或 `"200,302"` |
| `exists` | 候选值存在且非空 | Header 有该头即真；其他来源要求值非空 |

匹配细节：

- 多候选值：规则对任一候选成立即匹配。
- `status_in` 直接读取响应状态码，不依赖 `source` 的普通文本值。
- 响应不存在时，`response.*` 来源视为不可用，规则先按 false 处理，再应用 `negate`。
- `negate: true` 会把 true/false 翻转。被 `negate` 的规则即使最终为 true，也不会作为证据规则。
- 正则 `case_sensitive: false` 同时使用 `CASE_INSENSITIVE` 和 `UNICODE_CASE`。

### 4.5 证据规则的选择

一个 `RuleSet` 命中后：

- 按规则顺序选择第一条“匹配且未被 `negate`”的规则作为证据规则。
- 如果所有命中规则都是 `negate`，证据为空。
- 若 POC 或步骤没有显式 `evidence`，会使用该证据规则的匹配值/正则提取值作为证据。

---

## 5. `evidence`：证据提取

证据用于结果中展示“为什么判定命中”，并写入 Burp Issue 的详情。

可以定义在顶层或步骤：

```yaml
evidence:
  source: response.body
  type: regex
  value: '"propertySources"\s*:'
  max_length: 300
```

| 字段 | 类型 | 必填 | 默认 | 作用 |
|---|---|---:|---|---|
| `source` | 枚举 | 是 | — | 与 `match.source` 相同的来源 |
| `type` | `regex`/`contains` | 否 | `regex` | 提取方式；`regex` 也接受 `正则`，`contains` 也接受 `包含` |
| `value` | 字符串 | 是 | — | 正则或查找文本 |
| `name` | 字符串 | 否 | — | Header 名称；仅 headers 来源 |
| `group` | 整数 | 否 | `0` | 正则捕获组；小于 0 按 0；超出组数时回退 0 |
| `max_length` | 整数 | 否 | `300` | 证据最大长度；≤0 按 300；最大 2000 |
| `case_sensitive` | 布尔 | 否 | `false` | 是否区分大小写 |

提取行为：

- `regex`：在来源值中 `find()`，取指定捕获组；不匹配时回退到匹配规则值。
- `contains`：取匹配所在整行；如果该行没有换行，则最多再取匹配结束后 160 字符；随后清洗。
- 清洗：替换 CR、制表符，压缩连续空行，去除首尾空白，超过 `max_length` 加省略号。
- Header 无 `name` 时使用所有 `Name: value` 行；有 `name` 时使用该头的值。

显式 `evidence` 优先于自动回退。自动回退规则：

1. 使用命中规则的正则/文本值；
2. 如果规则是正则，尝试从响应中提取；
3. 失败时使用规则字面值。

---

## 6. `requests`：主动请求步骤

```yaml
requests:
  - method: GET
    path: /actuator/env
    headers:
      Accept: application/json
    remove_headers: [Content-Type, Content-Length]
    timeout_ms: 8000
    follow_redirects: false
    match:
      condition: and
      rules:
        - source: response.status
          type: equals
          value: "200"
```

| 字段 | 类型 | 必填 | 默认 | 作用 |
|---|---|---:|---|---|
| `method` | 字符串 | 否 | 原始请求方法 | 字母方法名；转大写；必须匹配 `[A-Z]+` |
| `path` | 字符串 | 否 | 原始路径 | 请求路径模板；省略表示沿用原始 path |
| `headers` | 映射 | 否 | 空 | 要设置/覆盖的请求头；值支持模板 |
| `remove_headers` | 列表 | 否 | 空 | 从继承的请求头中删除指定名称 |
| `body` | 字符串 | 否 | 见下文 | 请求体模板；显式空字符串表示空体 |
| `payloads` | 列表 | 否 | 空 | 逐个执行的 payload；最多 100 个 |
| `parameters` | 列表 | 否 | 空 | Query/Form/Cookie/Header 参数变异 |
| `match` | 映射/列表 | 否 | 顶层 match | 本步骤的命中规则 |
| `evidence` | 映射 | 否 | 顶层 evidence | 本步骤的证据提取 |
| `timeout_ms` | 整数 | 否 | 全局主动超时 | 500–60000；显式设置时优先于全局值 |
| `follow_redirects` | 布尔 | 否 | `false` | 是否跟随重定向；只允许同主机 |
| `http_version` | 字符串 | 否 | `auto` | 请求协议：`auto`、`1.1`、`2`；`1.1` 强制 HTTP/1.1 |
| `raw_path` | 布尔 | 否 | `false` | 跳过 POC 层的前导 `/` 归一化，保留模板路径形态 |

### 6.1 请求继承规则

1. 复制原始请求的方法、路径、头、体、host、port、scheme。
2. 删除 `Content-Length`、`Transfer-Encoding`、`Proxy-Connection`、`Connection`、`Accept-Encoding`。
3. 添加 `Accept-Encoding: identity`，便于匹配原始响应文本。
4. 应用步骤 `remove_headers`。
5. 应用步骤 `headers`（同名头覆盖；`add` 语义不使用，步骤 headers 是 set）。
6. 如果最终 body 为空，删除 `Content-Length`。
7. 路径补前导 `/`，拒绝 CR、LF、空格、`#` 和控制字符。

Header 优先级：

```text
原始头
  → 删除默认传输头
  → 添加 Accept-Encoding: identity
  → 删除 remove_headers
  → 设置 headers 中的同名头
```

如果某个头同时出现在 `remove_headers` 和 `headers` 中，最终会以 `headers` 的值存在。

### 6.2 `method`

- 省略：沿用原始请求方法。
- 设置：去除空白并转大写。
- 只接受字母；例如 `GET`、`POST`、`PATCH`。
- 发送时不限制为常见方法，但必须符合 `[A-Z]+`。

为什么允许覆盖：同一路径可能需要 POST JSON、PUT 更新等不同方法；POC 应显式写出，避免依赖原始方法造成误判。

### 6.3 `path`

- 省略或 `null`：沿用原始请求 path。
- 空字符串：加载失败；省略和空字符串语义不同。
- 自动补前导 `/`。
- 可以使用全部模板变量。
- 路径中的 query 可以手写，也可以通过 `parameters` 修改。
- 路径校验会拒绝可能导致请求行注入的字符。

### 6.4 `headers`

```yaml
headers:
  Accept: application/json
  X-Probe: '{{var.marker}}'
```

- 名称必须符合 HTTP token 规则。
- 值不能包含 CR/LF。
- 值支持模板变量和 payload 变量。
- 与原始头同名时覆盖原始值。
- 不提供“追加同名头”的语法；需要追加时使用 `parameters` 的 `in: header`, `action: add`。

### 6.5 `remove_headers`

```yaml
remove_headers: [Content-Type, Content-Length]
```

- 名称大小写不敏感。
- 在默认传输头清理后执行。
- 随后 `headers` 可以重新设置同名头。
- 适合探测“不带 Content-Type 的请求”“去掉认证头”等场景。

### 6.6 `body`

三种状态：

| 写法 | 行为 |
|---|---|
| 不写 `body`，写 `path` | 发送空 body |
| 不写 `body`，不写 `path` | 继承原始请求 body |
| 写 `body: ""` | 显式发送空 body |
| 写 `body: '...'` | 使用模板渲染后的 body |

- 如果继承的 body 因为 `maxBodyKb` 被截断，POC 看到的是截断后的原始 body。
- body 为空时删除 `Content-Length`。
- 需要整段 JSON 请求体时，直接把 JSON 文本放在 `body` 中。
- 需要只修改 JSON 的某个字段时，使用 `parameters` 的 `in: body`；引擎按 `Content-Type` 自动识别 JSON（见 8.3）。
- `in: json` 是显式 JSON 别名，保留兼容；日常 POC 推荐统一写 `in: body`。

### 6.7 `timeout_ms`

- 省略时使用扫描配置中的“主动请求超时”。
- 显式设置时优先于全局值，允许 500–60000。
- 实际值：`max(500, min(步骤值或全局值, 60000))`。
- 步骤级超时用于慢端点或需要较长等待的探测；全局值提供统一默认。

### 6.8 `follow_redirects`

- 默认 `false`。
- `true` 时只跟随同主机重定向。
- 跨主机重定向不跟随，避免 POC 被目标重定向到第三方。
- 跟随重定向后，最终响应用于 `match` 和 `evidence`。

### 6.9 `http_version`

```yaml
http_version: "1.1"
```

- `auto`（默认）：由 Burp 根据目标协商协议。
- `1.1`：强制 HTTP/1.1。对依赖请求行、点段路径、连接语义的旧 IIS/ASP.NET 检测很重要。
- `2`：强制 HTTP/2；目标不支持时请求失败。
- 解析器还接受 `1`、`1.1`、`http1`、`h1`、`2`、`2.0`、`http2`、`h2`。
- 这是协议选择，不改变 Host/port/scheme。

限制：Burp 的 HTTP 客户端仍可能对请求做内部处理；`http_version` 不能保证像原始 socket 一样逐字节控制连接。

### 6.10 `raw_path`

```yaml
raw_path: true
```

- 默认 `false`：路径会补齐前导 `/`。
- `true`：不补齐前导 `/`，模板渲染结果原样交给请求构造层。
- 仍然拒绝 CR、LF、空格、`#` 和控制字符，避免请求行注入。
- 适合需要保留 `..`、`...`、反斜杠、`%XX` 或特殊路径形态的检测。
- 仍受 Burp 请求解析和归一化影响；需要严格逐字节控制时，原始 socket 工具更合适。

### 6.11 请求边界

- 目标 host/port/scheme 固定来自原始请求。
- POC 不能通过 `headers` 中的 `Host` 改变连接目标；`Host` 头可以保留原始 vhost 语义，但 TCP 连接仍使用原始 service。
- 主动请求同样受 `TrafficGuard` 保护，不会被扩展再次当作扫描输入。

---

## 7. `payloads` 与步骤执行顺序

```yaml
payloads: ["'", "\"", "1 AND 1=1", "{{var.marker}}"]
```

执行顺序：

```text
for 每个请求步骤（按 YAML 顺序）:
    for 每个 payload（按列表顺序）:
        1. 渲染 path / headers / body / parameters
        2. 发送请求
        3. 匹配响应
        4. 命中则生成 Finding
        5. 根据 stop_on_match 决定是否结束整个 POC
```

- `payloads` 为空或省略：该步骤执行一次，payload 为空字符串。
- 每个 payload 都计入“每个 POC 最大请求数”。
- payload 中的引号、空格等不会自动转义；是否 URL 编码由参数变异的 `encode` 决定。
- `{{payload}}` 是当前 payload 原文；`{{payload.url}}`、`{{payload.urlencode}}`、`{{payload.base64}}`、`{{payload.html}}` 提供不同编码形式。

---

## 8. `parameters`：参数变异

参数变异让你在原始请求基础上修改 Query、Form body、Cookie、Header 或 JSON 字段，而不必重写整个请求。

```yaml
parameters:
  - in: query
    name: id
    value: '{{payload}}'
    action: set
    encode: true
```

| 字段 | 类型 | 必填 | 默认 | 作用 |
|---|---|---:|---|---|
| `name` | 字符串 | 是 | — | 参数/头/Cookie 名称，或 JSON 路径；不能为空 |
| `in` | 枚举 | 否 | `query` | 数据位置：`query`、`body`、`cookie`、`header`；`json` 是兼容别名 |
| `action` | 枚举 | 否 | `set` | `set`、`add`、`append`、`remove` |
| `value` | 字符串 | 除 remove 外通常必填 | 空 | 值模板；Header 允许空值；JSON 支持 JSON 字面量或普通字符串 |
| `encode` | 布尔 | 否 | `true` | Query/Body 值是否 URL 编码；Cookie/Header/JSON 直接使用渲染值 |
| `each` | 布尔 | 否 | `false` | 为每个参数/叶子分别生成一次请求；适用于 query/body/cookie/header/json；也接受 `each_leaf` |

### 8.0 操作语义

| action | 语义 |
|---|---|
| `set` | 用渲染后的 `value` 替换原值；不存在时创建 |
| `add` | 新增一个参数/字段/数组元素；已存在时的具体行为由位置决定 |
| `append` | 在原值末尾追加渲染后的 `value`；不存在时按空原值处理 |
| `remove` | 删除参数/字段/节点 |

`append` 是字符串拼接，不自动插入分隔符。需要空格、分号、引号等分隔符时，把它们写进 `value`，例如：

```yaml
value: "';--"
```

### 8.1 字段别名

为了让 POC 更易读，解析器接受以下别名：

| 字段 | 规范值 | 别名 |
|---|---|---|
| `in` | `query` | `url`、`get` |
| `in` | `body` | `form`、`post` |
| `in` | `cookie` | — |
| `in` | `header` | — |
| `in` | `json` | `jsonpath`、`json_pointer`、`json-pointer` |
| `each` | — | `each_leaf` |
| `action` | `set` | `replace`、`update` |
| `action` | `add` | — |
| `action` | `append` | `insert`、`suffix`、`after`、`追加`、`插入` |
| `action` | `remove` | `delete` |

别名只影响解析，不改变语义。一个字段只能使用一个值。

### 8.2 `in: query`

- 作用于路径中的 query。
- `set`：存在同名参数时替换第一个并删除其余同名；不存在时追加。
- `add`：追加一个同名参数。
- `append`：在现有值末尾追加 payload；不存在时相当于新增该参数。
- `remove`：删除所有同名参数。
- `encode: true`（默认）：值按 URL 编码（空格通常为 `+` 或 `%20`，取决于表单序列化实现）。
- `encode: false`：原样写入；仍受路径非法字符校验限制。

示例：

```yaml
# 原始：/search?q=old&page=1
parameters:
  - in: query
    name: q
    value: "{{payload}}"
    action: set
    encode: true
```

### 8.3 `in: body`：按 Content-Type 自动识别

`in` 只表示“数据在请求的哪个位置”，不要求作者选择 JSON/Form/XML 类型。`in: body` 会根据 `Content-Type` 自动选择处理器：

| Content-Type | 处理方式 |
|---|---|
| `application/json` 或 `+json` | JSON 字段变异；`name` 使用 JSON Pointer/点路径 |
| `application/x-www-form-urlencoded` | 表单字段变异；`name` 使用参数名 |
| `application/xml`、`text/xml` 或 `+xml` | XML 节点变异；`name` 使用 XPath |
| 缺失 | 观察 body：以 `{`/`[` 开头按 JSON，以 `<` 开头按 XML，否则按表单 |
| 其他 | 报错，不猜测 |

示例：

```yaml
# 不需要写 in: json
headers:
  Content-Type: application/json
body: '{"username":"alice","role":"user"}'
parameters:
  - in: body
    name: /username
    action: set
    value: '{{payload}}'
```

表单：

```yaml
headers:
  Content-Type: application/x-www-form-urlencoded
body: 'username=alice&role=user'
parameters:
  - in: body
    name: username
    action: set
    value: '{{payload}}'
```

- JSON：见 8.6。
- XML：见 8.7。
- 表单：`set` / `add` / `remove` 语义同 Query；值默认 URL 编码。
- Body 为空且 Content-Type 缺失时按空表单处理。
- `encode` 对 JSON/XML 不生效，对表单生效。

### 8.4 `in: cookie`

- 从 `Cookie` 头解析 `name=value; name2=value2`。
- `set` / `add` 对同名 Cookie 都表现为 upsert：替换已有值，不存在则追加。
- `append` 在现有 Cookie 值末尾追加 payload；不存在时相当于新增。
- `remove` 删除同名 Cookie。
- 值直接使用渲染结果，不做 URL 编码。
- 如果删除后没有 Cookie，移除整个 `Cookie` 头。

### 8.5 `in: header`

- `name` 必须是合法 Header 名。
- `set`：覆盖同名头。
- `add`：追加同名头。
- `append`：在现有头值末尾追加 payload；不存在时相当于新增该头。
- `remove`：删除所有同名头。
- 值不能包含 CR/LF；`encode` 对 Header 不生效。
- Header 允许空值（例如显式发送空头）。

### 8.6 JSON 字段变异

当 `Content-Type` 为 JSON 时，`in: body` 会自动使用 JSON 处理器；`in: json` 是显式别名。

```yaml
parameters:
  - in: body
    name: /profile/role
    action: set
    value: '{{payload}}'
```

`name` 支持两种路径写法：

| 写法 | 示例 | 说明 |
|---|---|---|
| JSON Pointer | `/profile/role`、`/items/0/name` | 推荐；`~1` 表示 `/`，`~0` 表示 `~` |
| 点路径 | `profile.role`、`items.0.name` | 简单场景；键名包含 `.` 时使用 JSON Pointer |

路径语义：

- `/profile/role`：对象字段。
- `/items/0/name`：数组第 0 个元素的字段。
- `/items/-`：仅用于 `add`，表示数组末尾追加。
- 空路径或 `/` 不作为普通字段路径使用。
- `**`（或 `$..*`）表示所有叶子值；`set`/`add` 会把所有标量叶子替换为同一个值。
- `**` 的 `remove` 不支持。
- `name` 本身也支持模板变量，可以用 `{{payload}}` 枚举字段路径。
- `each: true` 与 `name: '**'` 一起使用时，自动为每个参数或叶子生成一次请求（见 8.6.1）。

`action` 语义：

| action | 对象 | 数组 |
|---|---|---|
| `set` | 覆盖/新增字段；中间对象缺失时创建普通对象 | 替换指定下标的元素；下标必须存在 |
| `add` | 新增/覆盖字段；中间对象缺失时创建 | 在指定下标插入；`-` 追加；下标允许等于数组长度 |
| `append` | 将 payload 追加到现有标量值末尾，结果变为字符串 | 将 payload 追加到指定下标现有值末尾 |
| `remove` | 删除字段；路径不存在时无操作 | 删除指定下标；越界时无操作 |

`value` 的解析规则：

1. 先按严格 JSON 解析；
2. 解析成功则使用对应类型：字符串、数字、布尔、`null`、对象、数组；
3. 解析失败则作为普通字符串插入。

`append` 例外：不解析 value，直接作为字符串拼接到原标量末尾。原值是数字/布尔/`null` 时先转字符串；对象/数组不支持 append，会报错。

示例：

```yaml
# 原始 body
# {"username":"alice","role":"user","profile":{"age":20},"tags":["a"]}

parameters:
  - in: body
    name: /role
    action: set
    value: admin            # 解析失败 -> 字符串 "admin"

  - in: body
    name: /profile/age
    action: set
    value: "21"             # 解析成功 -> 数字 21

  - in: body
    name: /enabled
    action: add
    value: "true"            # 布尔 true

  - in: body
    name: /tags/-
    action: add
    value: '"b"'             # 字符串 "b"
```

结果：

```json
{"username":"alice","role":"admin","profile":{"age":21},"tags":["a","b"],"enabled":true}
```

替换所有叶子值：

```yaml
parameters:
  - in: body
    name: '**'
    action: set
    value: INJECT
```

这会把对象/数组中的每个标量叶子替换为 `"INJECT"`，保留对象的键和数组结构。

如果要对每个字段分别测试，而不是一次替换全部，可以用 `payloads` 枚举字段路径：

```yaml
variables:
  fuzz: "INJECT"

requests:
  - method: POST
    path: /api/user/update
    headers:
      Content-Type: application/json
    body: |
      {"username":"alice","role":"user","profile":{"age":20}}
    parameters:
      - in: body
        name: '{{payload}}'
        action: set
        value: '{{var.fuzz}}'
    payloads:
      - /username
      - /role
      - /profile/age
```

每执行一个 payload，只会替换该路径的一个字段，其他字段保持不变；适合逐字段验证。
如果希望第一个字段命中后仍继续测试其他字段，设置 `stop_on_match: false`；所有 payload 都计入“每个 POC 最大请求数”。

### 8.6.1 `each: true`：自动逐参数/逐叶子请求

`each` 不再只用于 JSON。`name: '**'` + `each: true` 会让引擎自动枚举该数据位置中的参数，每个参数生成一次请求：

```yaml
parameters:
  - in: query
    name: '**'
    action: set
    value: '{{payload}}'
    each: true
payloads:
  - "1"
  - "x'"
```

如果原始 query 是 `?id=1&name=alice`，会生成：

```text
id=payload1, name=alice
id=payload2, name=alice
id=1, name=payload1
id=1, name=payload2
```

即 `参数数 × payload 数` 个请求，每次只替换一个参数。

各位置枚举规则：

| `in` | 枚举对象 |
|---|---|
| `query` | query 中每个参数名 |
| `body`（form） | 表单中每个字段名 |
| `body`（JSON） | 每个标量叶子路径，如 `/user/name`、`/tags/0` |
| `body`（XML） | 每个文本元素和属性路径，如 `/root/user/name`、`/root/user/@id` |
| `cookie` | Cookie 中每个名称 |
| `header` | 除 Host/Content-Length/Content-Type 等传输头外的每个头 |
| `json` | 与 `body` JSON 相同 |

JSON 示例：

```yaml
parameters:
  - in: body
    name: '**'
    action: set
    value: '{{payload}}'
    each: true
```

原始 body：

```json
{"username":"alice","role":"user","profile":{"age":20},"tags":["a"]}
```

自动生成 4 个请求，每次只替换一个叶子：

```text
{"username":"INJECT","role":"user","profile":{"age":20},"tags":["a"]}
{"username":"alice","role":"INJECT","profile":{"age":20},"tags":["a"]}
{"username":"alice","role":"user","profile":{"age":"INJECT"},"tags":["a"]}
{"username":"alice","role":"user","profile":{"age":20},"tags":["INJECT"]}
```

XML 示例：

```yaml
parameters:
  - in: body
    name: '**'
    action: set
    value: '{{payload}}'
    each: true
```

原始 body：

```xml
<root><user id="1"><name>alice</name></user></root>
```

会分别替换 `/root/user[1]/@id`、`/root/user[1]/name[1]`。

约束：

- `each` 只允许 `action: set` 或 `action: append` + `name: '**'`；
- 一个请求步骤只能有一个 `each` 变异；
- query/form/cookie/header/XML 没有任何可枚举项时报错；
- JSON 必须是合法对象/数组，空对象/空数组/根标量没有叶子；
- XML 只枚举无命名空间前缀的文本元素和属性；
- 所有生成请求共享“每个 POC 最大请求数”；
- `stop_on_match: true` 时命中第一个参数后就停止，逐参数跑完请设为 `false`；
- 大 JSON/XML 或参数很多时可能生成很多请求，使用前评估数量与预算。

Content-Type：

- 必须是 `application/json` 或以 `+json` 结尾；
- 缺少 Content-Type 时自动设置为 `application/json`；
- 已有其他 Content-Type 时执行失败；
- JSON 解析/序列化使用内置严格解析器；重复键、非法转义、尾随内容会报错；
- `encode` 对 JSON 不生效；
- 多个 JSON 变异按顺序应用，后一个可以看到前一个的结果。

限制：

- 不支持 JSONPath 过滤表达式和递归下降语法；只支持 `**` 全叶子替换；
- 不支持在数组中间“创建”新数组；
- 不支持保留原始 JSON 的格式/缩进；
- 数字使用 `BigDecimal` 解析，序列化时可能规范化指数/小数形式；
- 键名包含 `.` 时应使用 `/a.b/c` 形式的 JSON Pointer。

### 8.7 XML 字段变异

当 `Content-Type` 为 `application/xml`、`text/xml` 或以 `+xml` 结尾时，`in: body` 使用 XML 处理器。

```yaml
headers:
  Content-Type: application/xml
body: '<root><user><name>alice</name></user></root>'
parameters:
  - in: body
    name: /root/user/name
    action: set
    value: '{{payload}}'
```

- `name` 是 XPath 表达式，不是 JSON Pointer。
- `set`：把匹配节点的文本/属性值替换为渲染后的字符串。
- `append`：把 payload 追加到匹配节点的文本/属性值末尾。
- `remove`：删除匹配节点或属性；无匹配时无操作。
- `add`：当前不支持，会报错。
- XML 使用安全的 DOM 解析器，禁用 DOCTYPE 和外部实体；不保留原始缩进。
- 当前 XPath 不支持命名空间前缀绑定；带命名空间的文档可使用 `local-name()` 表达式，或改用整段 `body` 模板。
- 不是合法 XML 时请求构造失败，日志会记录具体原因。

### 8.8 多个变异的顺序

`parameters` 按 YAML 列表顺序依次应用。后面的变异可以看到前面的结果。

例如先 `set` 再 `add` 会得到一个替换值加一个追加值；先 `add` 再 `remove` 会删除所有同名值。

---

## 9. 模板变量

模板使用 `{{变量名}}` 语法，变量名允许字母、数字、点、下划线、短横线，允许 `{{ path.dir }}` 这种空白。

### 9.1 请求上下文变量

| 变量 | 含义 | 示例 |
|---|---|---|
| `{{origin}}` | 原始请求的 scheme://host:port | `https://example.com:443` |
| `{{baseUrl}}` | 同 `origin` | 同上 |
| `{{host}}` | 主机名 | `example.com` |
| `{{port}}` | 端口 | `443` |
| `{{scheme}}` | `https` 或 `http` | `https` |
| `{{method}}` | 原始请求方法 | `GET` |
| `{{path}}` | 原始路径，含 query | `/api/user?id=1` |
| `{{path.dir}}` | 当前触发请求的目录；根路径为空字符串 | `/api` |
| `{{path.context}}` | 根路径安全的上下文目录；根路径为 `/` | `/api` |
| `{{query}}` | query，不含 `?` | `id=1` |
| `{{body}}` | 原始请求体 | `{"a":1}` |
| `{{url}}` | 原始绝对 URL | `https://example.com/api` |
| `{{nonce}}` | 每次请求生成的 32 位十六进制随机值 | `9f2c...` |
| `{{uuid}}` | 同 `{{nonce}}` | `9f2c...` |

`path.dir` 的规则：

- 取最后一个 `/` 之前的路径。
- `/api/user` → `/api`。
- `/api/` → `/api`。
- `/login` → 空字符串，因此 `{{path.dir}}/actuator` 渲染为 `/actuator`。
- `/` → 空字符串。
- 在 `scan_scope: context` 且步骤路径包含 `{{path.dir}}` 时，会按当前目录、父目录、祖父目录……分别生成请求。详见第 10 节。

`path.context` 与 `path.dir` 的区别：

- `path.dir` 在根路径返回空字符串，适合直接拼路径。
- `path.context` 在根路径返回 `/`，适合需要“根上下文”语义的场景。
- 两者都来自触发请求，不是固定配置。

### 9.2 Payload 变量

| 变量 | 含义 |
|---|---|
| `{{payload}}` / `{{payload.raw}}` | 当前 payload 原文 |
| `{{payload.url}}` | URL 编码，空格为 `%20` |
| `{{payload.urlencode}}` | URL 编码，空格为 `+` |
| `{{payload.base64}}` | Base64 |
| `{{payload.html}}` | HTML 转义 |

### 9.3 自定义变量

```yaml
variables:
  marker: pocsentinel
  token: "abc"
```

- 所有值会转为字符串。
- 使用 `{{var.marker}}`。
- 可用于 path、headers、body、parameters、detail、remediation。
- 不要写入真实生产密钥；POC 文件可能被共享或提交到仓库。

### 9.4 结果模板变量

`detail` 和 `remediation` 在 Finding 生成时渲染，额外拥有：

| 变量 | 含义 |
|---|---|
| `{{evidence}}` | 当前证据文本 |
| `{{status}}` | 响应状态码；无响应为 `-` |
| `{{poc.id}}` | POC ID |
| `{{poc.name}}` | POC 名称 |
| `{{source}}` | 来源 + 触发器，如 `Proxy·自动` |
| `{{tool}}` | 来源，如 `Proxy` |
| `{{trigger}}` | `自动` 或 `手动` |
| `{{scan_scope}}` | 扫描范围标签 |

结果模板还可以使用第 9.1 节的请求上下文变量和 `var.*`。

注意：结果模板没有当前 payload 上下文；`{{payload}}` 在结果模板中不可用。需要把 payload 写入证据或详情时，应在请求步骤中把信息带入响应匹配，或使用证据规则。

### 9.5 未知变量

- 请求路径/头/体/参数中出现未知变量：该步骤构造失败，记录错误，停止当前步骤的后续处理。
- `detail` / `remediation` 中出现未知变量：渲染失败，使用默认详情/默认修复建议。
- 变量名区分大小写；`{{path}}` 与 `{{Path}}` 不同。

---

## 10. 多级目录回溯

### 10.1 启用条件

同时满足：

1. POC 的 `scan_scope` 为 `context`；
2. 某个请求步骤的 `path` 包含 `{{path.dir}}`（允许 `{{ path.dir }}` 空白形式）。

### 10.2 生成规则

对触发请求的路径取目录，然后逐级向上：

```text
触发：/prod-api/auth/login
目录：/prod-api/auth
生成：
  /prod-api/auth/<步骤路径剩余部分>
  /prod-api/<步骤路径剩余部分>
  /<步骤路径剩余部分>
```

以：

```yaml
path: '{{path.dir}}/actuator/env'
```

为例，实际请求为：

```text
/prod-api/auth/actuator/env
/prod-api/actuator/env
/actuator/env
```

根目录使用空字符串替换 `{{path.dir}}`，因此不会产生双斜杠。

### 10.3 去重与顺序

- 目录从当前目录开始，逐级向上，最后是根目录。
- 同一目录变体如果渲染出相同方法 + path，会被去重。
- 变体按上述顺序发送；`stop_on_match: true` 时命中即停止。
- 所有变体计入“每个 POC 最大请求数”。

### 10.4 为什么需要多级回溯

很多应用部署在网关前缀下：

```text
/prod-api/auth/login
/prod-api/order/list
```

Actuator、Swagger、Druid 等暴露面可能位于：

```text
/prod-api/actuator/env
/actuator/env
```

只探测直接父目录会漏掉上层上下文。逐级回溯在“请求预算”和“覆盖范围”之间取得平衡；预算由扫描配置控制。

### 10.5 `scan_scope: host` 的限制

`scan_scope: host` 每个主机只执行一次，无法覆盖后续出现的不同目录，因此：

- 步骤 path 中不允许 `{{path.dir}}` / `{{path.context}}`；
- 需要目录探测时使用 `scan_scope: context`；
- 需要逐端点探测时使用 `scan_scope: endpoint`。

---

## 11. 结果详情与修复建议

### 11.1 `detail`

```yaml
detail: |
  POC：{{poc.name}}（{{poc.id}}）
  请求：{{method}} {{url}}
  状态：{{status}}

  证据：
  {{evidence}}

  请人工确认返回内容。
```

- 为空、缺失或渲染失败时，扩展生成默认详情，包含 POC 名称/ID、说明、证据、请求和响应状态。
- 详情会显示在扫描详情概览的 `[检测详情]`，也会进入 Burp Issue。
- 概览格式化器会保留多行缩进；如果详情中已包含证据原文，概览不会重复插入证据段。

### 11.2 `remediation`

```yaml
remediation: |
  1. 禁止未认证访问该端点。
  2. 收敛管理端暴露面。
  3. 轮换可能泄露的凭证。
```

- 为空或渲染失败时使用通用修复建议。
- 写入概览和 Burp Issue。

### 11.3 `background`

- 纯文本，写入 Burp Issue 的 background。
- 不出现在扩展内概览的固定字段中。
- 适合放漏洞原理、影响范围、业务背景。

### 11.4 `references`

```yaml
references:
  - https://docs.spring.io/spring-boot/reference/actuator/endpoints.html
```

- 显示在概览 `[参考资料]`，编号从 1 开始。
- 写入 Burp Issue。
- 不做 URL 可达性校验。

---

## 12. 完整示例：Actuator 环境变量暴露

```yaml
schema: 1
id: active-actuator-env
name: Spring Boot Actuator env 未授权访问
description: 探测 Actuator env 端点是否在未认证情况下返回环境变量与配置属性。
severity: High
confidence: Firm
enabled: true
intrusive: false
scan_scope: context
author: POC Sentinel
version: "1.0"
tags: [spring, actuator, exposure, active]
references:
  - https://docs.spring.io/spring-boot/reference/actuator/endpoints.html

when:
  methods: [GET, POST]

requests:
  - method: GET
    path: /actuator/env
    headers:
      Accept: application/json
    remove_headers: [Content-Type, Content-Length]
    timeout_ms: 8000
    match:
      condition: and
      rules:
        - source: response.status
          type: equals
          value: "200"
        - source: response.body
          type: regex
          value: '"propertySources"\s*:'
    evidence:
      source: response.body
      type: regex
      value: '"propertySources"\s*:'

  - method: GET
    path: '{{path.dir}}/actuator/env'
    headers:
      Accept: application/json
    remove_headers: [Content-Type, Content-Length]
    timeout_ms: 8000
    match:
      condition: and
      rules:
        - source: response.status
          type: equals
          value: "200"
        - source: response.body
          type: regex
          value: '"propertySources"\s*:'
    evidence:
      source: response.body
      type: regex
      value: '"propertySources"\s*:'

detail: |
  POC：{{poc.name}}（{{poc.id}}）
  请求：{{method}} {{url}}
  状态：{{status}}

  证据：
  {{evidence}}

  目标返回了 Actuator 环境变量数据，可能泄露数据库连接串、云密钥、缓存口令和内网地址。
  请人工确认返回内容，并立即轮换已暴露凭证。

remediation: |
  1. 禁止未认证访问 /actuator/env。
  2. 将 management.endpoints.web.exposure.include 收敛为 health/info。
  3. 为 Actuator 使用独立管理端口，并增加认证或内网 ACL。
  4. 将 management.endpoint.env.show-values 设为 NEVER。
  5. 轮换可能已泄露的凭证。
```

行为说明：

- 第一个步骤探测根路径 `/actuator/env`。
- 第二个步骤使用 `{{path.dir}}`，在 `scan_scope: context` 下按目录逐级回溯。
- 请求 `/prod-api/auth/login` 时，第二步骤会探测 `/prod-api/auth/actuator/env`、`/prod-api/actuator/env`、`/actuator/env`。
- 两个步骤都使用顶层 `detail`/`remediation`，步骤没有单独覆盖。
- `stop_on_match` 默认 `true`，任一命中即结束该 POC。

---

## 13. 完整示例：参数注入

```yaml
schema: 1
id: active-query-sqli-probe
name: 查询参数 SQL 注入探测
description: 对原始请求中的 id 参数替换 payload，匹配数据库错误特征。
severity: High
confidence: Tentative
scan_scope: endpoint
when:
  methods: [GET]
  query_regex: '(?i)(^|&)id='

requests:
  - method: GET
    path: '{{path}}'
    parameters:
      - in: query
        name: id
        action: set
        value: '{{payload}}'
        encode: true
    payloads:
      - "'"
      - "1 AND 1=1"
      - "1' OR '1'='1"
    timeout_ms: 8000
    match:
      condition: or
      rules:
        - source: response.body
          type: regex
          value: '(?i)(SQL syntax|MySQLSyntaxErrorException|ORA-[0-9]{5}|PostgreSQL.*ERROR)'
    evidence:
      source: response.body
      type: regex
      value: '(?i)(SQL syntax|MySQLSyntaxErrorException|ORA-[0-9]{5}|PostgreSQL.*ERROR)[^\n]{0,120}'
      max_length: 300
```

说明：

- `when.query_regex` 先筛选带有 `id` 参数的请求。
- 每个 payload 都替换 `id` 参数。
- `match.condition: or` 允许任一数据库错误特征命中。
- `confidence: Tentative` 表示仅凭错误特征可能需要人工确认。

---

## 14. 完整示例：CORS 凭证反射

```yaml
schema: 1
id: active-cors-credentials
name: CORS 任意 Origin + 凭证
description: 检查响应是否反射 Origin 且允许携带凭证。
severity: Medium
confidence: Firm
scan_scope: endpoint
when:
  methods: [GET, POST]

requests:
  - method: GET
    headers:
      Origin: https://poc-sentinel.invalid
    timeout_ms: 8000
    match:
      condition: and
      rules:
        - source: response.headers
          name: Access-Control-Allow-Origin
          type: equals
          value: https://poc-sentinel.invalid
        - source: response.headers
          name: Access-Control-Allow-Credentials
          type: equals
          value: "true"
    evidence:
      source: response.headers
      type: contains
      value: Access-Control-Allow-Credentials
```

说明：

- 省略 `path`，沿用原始请求路径。
- 只覆盖 `Origin` 头。
- 两个响应头条件必须同时满足。
- 证据使用 headers 来源，不需要正则。

---

## 15. 验证与排错

加载时校验：

- YAML 根节点必须是映射；
- `schema` 只能是 1；
- `id`/`name`/`severity`/`confidence` 必填且合法；
- `requests` 1–20 个；
- 每个步骤必须有 `match` 或顶层 `match`；
- `path` 不允许空字符串；
- `payloads` 最多 100；
- `match.rules` 最多 30；
- `timeout_ms` 500–60000；
- 正则必须可编译；
- `evidence.value` 不能为空；
- `name` 只能用于 headers；
- `scan_scope: host` 不允许路径中的 `{{path.dir}}` / `{{path.context}}`；
- 目录内 `id` 唯一。

运行时错误会写入 Burp 扩展的 Output/Error 日志和 POC 管理页的“加载日志”。请求构造失败只影响当前步骤，不会让整个扩展崩溃。

常见问题：

| 现象 | 排查 |
|---|---|
| 没有找到 POC | 检查目录、扩展名、`.example` 后缀、文件大小、是否被隐藏 |
| 加载报 id 重复 | 同目录只能保留一个同 ID 文件 |
| 路径只探测直接父目录 | 检查 `scan_scope` 是否为 `context`，路径是否真的包含 `{{path.dir}}` |
| 没有发生目录回溯 | 只有 `context` + `path.dir` 才会回溯；`endpoint`/`host` 不会 |
| 请求被截断 | 检查“每个 POC 最大请求数”和 payload 数量 |
| 一直不命中 | 检查 `match.source` 是否正确、大小写、正则是否使用 `find()`、响应是否为空 |
| 响应头匹配不到 | Header 名称大小写不敏感，但值按规则比较；确认没有多余空格 |
| 手动扫描也不执行 | 检查 POC 是否启用、`when`、`intrusive` 开关 |

更完整的排查步骤见 [TROUBLESHOOTING.md](TROUBLESHOOTING.md)。
