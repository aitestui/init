# aitestui 现有 API 契约（只读参照，勿改平台）

基址：生产 `https://aitestui.com/api/v1`（**含 `/v1`，写死**）；仅用户明确要求本地开发平台时才用 `http://127.0.0.1:7001/api/v1`。**不从 runner/.env 推断**——其 `API_BASE_URL` 指向本地 7001、其 TOKEN 打生产返回 `code:1101`，两者都不可复用。以下端点均为**现行**：
导入导出端点现行有效；以本文件为准。

**鉴权（用用户给的平台身份令牌 PAT，Bearer 直调）**：用户在调用里给的 `atu_<key>:<projectId>` 令牌是 aitestui 个人访问令牌（尾部是签发项目 id 的标签；老格式 `h5qa_...` 已停用，遇到就请用户重新生成），所有 API 用脚本发请求带 Bearer 头即可，**不需要浏览器登录、不需要同源 fetch**：
```
Authorization: Bearer <用户给的身份令牌>
Content-Type: application/json
```
平台 guard（`access-token-auth.guard.ts`）对 Bearer 通道放行 PAT——`machine` 类型令牌**只在 Cookie 通道被禁**，Bearer 完全可用。令牌只放请求头，不写文件、不回显、日志脱敏。**绝不用 runner/.env 的机器 token**（打生产返回 `code:1101`）。

**尾部 `:项目id` 只是防拿错令牌的标签，不是权限边界**：服务端不按它鉴权（PAT = 用户替身、完整所有者权限）。skill 在阶段 2 建/复用项目拿到真实 `projectId` 后比对一次：与令牌冒号后的 id 不符就停下提醒用户确认，而不是自行换项目或猜名字。

**统一响应包装**：所有端点返回 `{"code":200,"data":<实体>,"message":"success","deployVersion":"..."}`，成功码 `code=200`；真正的业务数据在 `data` 里。`code≠200` 为失败，读 `message`。分页 data 是 `{rows,total,...}`。

## 执行闭环（阶段 5-6：导入 → 触发 → 轮询 → 日志 → 改用例重跑）

### 1) 导入后反查 caseId
`POST /test-cases/import` 只回计数、**不回 caseId**。用 `GET /test-cases/index?projectId=<>&branchId=<>&code=<精确编码>` 从 `data.rows[]` 取 `id`，建 `code → caseId` 映射。也可用 `tags` 过滤做批次筛选。

### 2) 触发执行
- 批量：`POST /test-runs/batch-run`，body `{projectId, branchId, caseIds:number[], environmentId?, variables?, modelRef?, name?}` → `data:{id}`（runId）。`variables` 是本次变量覆盖；`modelRef` 形如 `platform:<id>`/`project:<id>`，留空走默认解析链。
- 单条：`POST /test-runs/run`，body `{projectId, branchId, testCaseId, environmentId?, variables?, modelRef?}` → `data:{id}`。
- 重跑失败：`POST /test-runs/rerun-failed` body `{id:<原runId>}` → 新 runId（用最新发布版本）。
- 权限码：`execution:run:batch-run` / `execution:run:run`；登录用户需具备对应角色的权限。

### 3) 轮询终态
`GET /test-runs/get?id=<runId>` → `data` 是 TestRunEntity：
- `status`：`queued|running|passed|failed|cancelled`（后三者为终态）；
- 用例计数：`total/passed/failed/cancelled/warnings`；`traceWarnings`（过程漂移，**与视觉告警独立**）、`durationSeconds`、`tokenCount`、`startTime/endTime`；`warnings`/`traceWarnings` 都不等于用例失败。
- `attempts[]`：每条是一次用例尝试。关键字段：`id`（**= attemptId，本地日志目录名后缀**）、`caseId`、`caseName`、`runnerType`（`local`/`cloud`）、`runnerUuid`、`status`、`errorCode`、`errorMessage`、`failureResponsibility`、`failurePhase`、`failureScope`、`resultSummary`、`midsceneReportUri`——**用例级 pass/fail、失败原因、日志寻址的第一真相源**。`errorCode=runner_initialization_failed` 表示执行端准备阶段失败（用例未开始，`failureResponsibility=runner` / `failurePhase=setup` / `failureScope=system`），不是用例问题。（`executionToken` 不返回。）
- `attempts[].resultSummary.trace`：服务端裁定后的回放结论 `baselineId`、`hitCount`、`missCount`、`stepCount`、`drift`、`baselineInvalid`、`autoMaskCount`、`autoMaskActionCount`、`candidateId`。执行端只上报逐步证据，自带结论字段不被采信；归因以这里为准，不要本地按截图自己算命中。
- **视觉差异三分类（`diffCause` / `verdict`）**：终态 `qa_comparison` 与轨迹步骤共用一套 AI 裁决，`diffCause` ∈ `ui_error`（明显 UI 变形/错误，图片变空白/破图由渲染树确定性判此值）| `data`（数据内容变化）| `style`（其余样式更新）| `unknown`（模型失败/输出不合规/无结论）。服务端派生 `verdict`：`ui_error`⇒`failed`（失败码 `visual_ui_error`，`failureResponsibility=test`/`failurePhase=execute`/`failureScope=case`，不自动重试）；`data`⇒`passed`（差异写忽略区）；`style`/`unknown`⇒`warning`。优先级 **失败 > 告警 > 数据**，一次执行终态与轨迹都判 ui_error 只落一个 `visual_ui_error`。没有基线、或没有 `diffCause`（旧 runner/基线图缺失/模型不可用）时不判失败、最高 `warning`。报告页可人工改判（只作用当前生效基线、写审计），带 `diffCause` 的失败对比不留候选，`candidateState='none'`——接受新样式走「设为基线」。
- 轮询设总超时（建议 30 分钟），超时标 `needs_human`；需要执行日志时按需调 `GET /test-runs/<runId>/logs?after=<lastLogId>`，`after` 是上一批最后一条日志 id，单次最多返回 500 条。
- **浏览器实时态与 skill 无关**：平台浏览器端用 WebSocket（`web` 命名空间）推账号级权威快照（积分余额、活跃执行摘要、充值订单、在线测试机），重连后拉一次初始化快照；用户端 SSE 与四处定时轮询已删除。本 skill 用 PAT Bearer 无头调用，**不接 WebSocket、不订阅 SSE、不做事件流**，终态与日志仍走上面的 HTTP 端点；不要去找 `GET /test-runs/<id>/events`。

### 4) 读日志与报告（失败归因必做，本地优先）

**先判归属**：从 `attempts[]` 按 `caseId` 取目标条目的 `id`/`runnerType`/`runnerUuid`。`runnerType==='local'` 且 `runnerUuid` 与本地 runner 一致 → 走 4A；否则（cloud 或本地无目录/超期）→ 走 4B。

#### 4A) 本地 runner 日志（默认，`RUNNER_MODE=local`）
本地每执行一次 attempt 落一个目录，**无环境变量可改根路径**——根目录恒为 runner 进程 cwd 下的 `.h5qa-runs`（runner 代码 `resolve(process.cwd(), '.h5qa-runs', '<runId>-<attemptId>')`）。故 skill 必须传入 `LOCAL_RUNNER_ROOT`（runner 的工作目录，本地开发如 `/Users/yfj/code/h5qa/runner`；Docker 内为 `/app`，宿主挂载见下）。

```
<LOCAL_RUNNER_ROOT>/.h5qa-runs/<runId>-<attemptId>/
  log/<topic>.log        # Midscene 写入，colon→横杠命名
  report/<runId>-<attemptId>-YYYY-MM-DD_HH-mm-ss-<8hex>.html
  execution.webm         # 录像（失败回落 page@*.webm）
```
- **寻址**：精确用 `attempts[].id` 拼 `<root>/.h5qa-runs/<runId>-<attemptId>`；拿不到才兜底 glob `<runId>-*`。**重跑会产生新 runId**，绝复用旧 runId 找日志。
- **读哪些**：`log/` 下优先 `ai-call.log`（LLM 请求/响应，信息最全）、`planning.log`（模型决策）、`task-runner.log`、`agent.log`；`report/` 取 mtime 最新的 `*.html`（每步截图+dump，可视化最全）。日志行格式 `[时间戳] <message>`。
- **脱敏**：本地 `log/*.log` 是**未脱敏原文**（脱敏只在上传构件时对内存文本做，不回写本地）。展示/外发前按 `redactRunnerSecrets` 口径处理：sk- key、Bearer token、cookie/sessionid/token/csrf、OSSAccessKeyId/Signature 等。
- **时机与边界**：终态瞬间 topic 文件可能有毫秒级异步 flush 尾窗 → 读到空/半截就短暂等待重试一次；目录只保留 **3 天**（`RUN_DIR_RETENTION_DAYS`），超期转 4B。全程进程日志另在 `~/.h5qa-runner/logs/runner-YYYY-MM-DD.log`（7 天，未脱敏），可补充。
- 宿主侧若 runner 跑在 Docker：容器 `/app/.h5qa-runs` 通常挂载到宿主 `<instance>/runs`，`LOCAL_RUNNER_ROOT` 传容器工作目录还是宿主挂载路径取决于 skill 进程能否直连该目录。可参考 `runner/scripts/collect-runner-logs.py`（`--runs-root` 归档 `<runId>-<attemptId>` 的 log/report）。

#### 4B) 云 runner 日志（`RUNNER_MODE=cloud`，或本地不可用时兜底）
`GET /test-runs/<runId>/artifacts` → `data:[{attemptId,type,objectKey,mimeType,byteSize,previewUrl}]`（仅 `status=uploaded`）。`type` 枚举：
- `runner-log`：**失败全程日志**（脱敏后的 Midscene topic log + tee 窗口切片，**2MB 尾截**，仅 failed 上传）——云的失败归因主渠道；
- `midscene-report`：可视化 HTML 报告；`screenshot`：最终截图；`caselog-video`：录像；`pixel-diff`：视觉差异。
- **`previewUrl` 优先**：项目启用自定义存储时服务端下发解析好的绝对 http(s) 地址（`custom_oss` 按预览规则拼、`custom_upload` 用接口返回的地址），**原样使用，不做域名归一化/重拼**。没有覆盖时该字段为 `null`，此时才用 `objectKey` 拼公开域名：`https://static.appkc.com/<objectKey去掉前导/与旧域名>`（生产缺省；若平台配了 `VITE_OSS_PUBLIC_BASE` 以它为准）。`curl` 拉文本读尾部。
- 云 runner 是另一容器/进程，**本地 `.h5qa-runs` 不会有它的日志**，必须走本路径。

**兜底**：本地目录读不到且云 `artifacts` 无 `runner-log`，且 `errorMessage` 也空 → **不得猜着改用例**，标 `needs_human`。

### 5) runner 调度、runnerPreference 与目标端匹配（决定谁执行，进而决定日志在哪）
- 项目级真源是 `project.runner_preference`（`local`/`cloud`）；**新建 web 项目默认 `cloud`，非 web 端（windows/computer/android/ios）一律强制 `local`**（`projects.service.ts` add/edit 都收敛），传 cloud 无效。
- `targetType` 五值：`web`（默认，网页）/ `android` / `ios`（预留，runner 未实现，执行报 `unsupported_target`）/ `computer`（macOS 桌面原生 App）/ `windows`（Windows 桌面原生 App）。界面名「项目类型」即此字段。**「项目类型」与宿主 OS 正交**——Windows 宿主上也能跑 web 项目，只有声明 `windows` 的才是「测 Windows 桌面应用」。
- **派单按目标端严格相等匹配**：runner 心跳上报 `capabilities.targetType`，平台只把它派给 `targetType` 相等的项目。Mac runner 领不到 Windows 单；没有匹配且在线的执行机时 attempt 保持 `queued` 直到超时、报「缺 windows 能力执行端」，不翻转云。
- **`runners/index` 不返回 `targetType`**（`qa_runner` 表无此列，只在心跳里）——API 无法确认某台在线机是否为目标端能力。只能靠：接入命令带对 `--target-type`，再以执行时 `attempts[].errorMessage` 的「等待目标端匹配：项目要求 X，本执行机为 Y」为准判断是否装对。
- `GET /projects/<id>/runner-token` 取 token（**仅项目 Admin 可读**，普通成员 403；查看/生成/轮换都已收窄到 Admin，**不要再写「成员复制启动命令」**）；接入命令 `npx aitestuirunner join --url https://aitestui.com/api --token <token> [--target-type <web|android|computer|windows>]`——web 可省略（默认 web），**桌面/移动项目必须带对应值，否则按 web 上报、永远领不到任务**。桌面端 join 自动跳过 Chromium 安装。执行日常用 `npx aitestuirunner start`。
- **多项目共用一个测试机（同一 token 填到多个项目）**：`PUT /projects/<id>/runner-token`，body `{"token":"<base64url 明文，8~128 字符>"}`，**仅项目 Admin**（`assertAdmin`，普通成员 403）。平台 `authenticateRunner` 按 token 反查 `RunnerAuthentication.projects` 项目集合，claim / 写回 / STS 一律按「属于项目集合」放行，runner 本身零改动。`GET` 只读可看、不终止任务；`PUT` 填同值幂等短路（不写库、不停任务），**换值会终止本项目在跑的 local attempt**（`error_code='runner_token_rotated'`）。`/runner-token/rotate` 轮换同样仅 Admin、终止本项目 local attempt。**已知展示边界**：`qa_runner.project_id` 只记主项目（登记 token 的项目里 id 最小者），共用机器仅在**主项目**的 `runners/index` 列表可见——在别的项目按 `projectId` 查不到在线机**不等于没有可共用的测试机**，以 token 一致性 + 实际认领为准。
- **共用不改变调度偏好与目标端**：每个项目仍要各自 `PATCH /projects/<id>/execution-settings` 切 `runnerPreference='local'`；目标端能力（心跳 `capabilities.targetType`）与各项目 `targetType` 严格相等匹配，共用机器只能领目标端一致的项目任务。
- 触发执行时的 `runnerPreference` 入参覆盖项目偏好，但受**死锁矩阵**：cloud 项目传 `local`、local 项目传 `cloud` 都返回 422。所以 skill 一般**不传**，让项目偏好生效；只有用户明确要求且项目偏好一致时才传。
- local 任务只被 `authentication.type==='local'` 且项目/目标端匹配的在线 runner 认领；无人认领则队列超时。**本地模式要先确认有目标端匹配、在线的 local runner**。
- 云执行时日志只在云端 OSS，本地 `.h5qa-runs` 无目录——这正是 `RUNNER_MODE` 要与 `attempt.runnerType` 对齐校验的原因。

### 6) 执行模型（平台侧，全自动）
runner 从平台拿模型配置。**触发执行时不传 `modelRef`，走平台默认解析链**——不需要向用户要模型配置，也不需要 skill 查/配模型。文档→用例、失败→改用例由执行本 skill 的 AI 自己完成（它本身就是 LLM），无外部生成模型参数。family 兼容性与平台默认配置由平台负责。

### 7) 成本与按余额定量
每次入队判积分余额 ≥ 1，结算按实际消耗扣（无冻结、可扣负）。余额不足 attempt 落 `errorCode=user_credits_insufficient`。三批 + 反复重跑持续扣费——熔断（同 code 3 次）是成本护栏。

**查余额定生成数量**：`GET /credits/me` → `data.balance`（当前 PAT 用户的积分数，number；同包返回 `nearestExpiresAt`/`nearestExpiringCredits` 到期信息，定量用不到）。源码 `credits.controller.ts`。生成开始时查一次即可：

```
N = 用户显式数量 ? min(100, 用户数量)
  : min(100, 10 + floor(balance / 500) * 10)
```

余额 <500 → 10 条；每多 500 多 10 条；单次硬顶 100；单执行任务 ≤ 50 条（超了拆多个 batch-run 串行）。查询失败（`code≠200` / balance 非数字）→ 兜底 10 条、记入 summary、不阻塞。`balance<1` 提示积分不足但照常生成用例。

### 8) 基线回放与告警（视觉 vs 过程）
- 平台按「用例 + 分支 + 环境」维护两类基线：终态视觉基线、过程轨迹基线。用例在该作用域**首次成功且库中还没有可比基线**时，服务端自动用这次结果建基；之后重跑命中步骤直接回放、不调模型，全部步骤命中时跳过完成判定与目标校验，`tokenCount` 可以接近 0（终态视觉仍可能调用模型，别承诺必然为 0）。用例 prompt / 变量改动导致不变量变化，回放回退 AI 是正常的。
- `GET /test-runs/get` run 级：`warnings`＝终态视觉差异**告警数**，`traceWarnings`＝过程漂移**告警数**，独立计数；这两个告警计数不等于用例失败，但视觉差异未必只是告警——被 AI 判为明显 UI 错误时用例直接 `failed`（`visual_ui_error`，见第 3 节 `diffCause`），不计入 `warnings`。attempt 的 `resultSummary.trace` 结论见第 3 节。归因顺序：先按失败码判执行端 / 平台问题与视觉 UI 错误，再看两类告警与逐步证据决定改用例还是换基线；告警本身不是失败。
- 验证码被真正校验的用例：输入步每轮调用 AI 识别、不走轨迹回放，不计漂移和告警；用例写明固定值或走变量则照常回放。验证码图片内容刷新不算差异，但图片空白/破图或控件消失仍告警；页面框架自增 id 在对比时归一。
- **浏览器态快照种植降级**：`LOCAL_STORAGE`/`SESSION_STORAGE` 在入口文档创建时（`addInitScript`）、页面脚本之前种植，带 origin 守卫（只写入口 origin、单次种植）。入口 JS 客户端跳 SSO 已能正确种植、不再报 `browser_state_inject_failed`；**入口服务器直接 302 跳走**（入口文档从未创建）时降级为执行日志 `warn` 告警、继续执行，不翻转终态——归因时别把这类告警当注入硬失败。配置格式错（入口 URL 空）仍硬失败。
- 把任意一次成功执行设为基线：`POST /test-runs/set-baseline`，body `{runId, testCaseId, projectId}` → `data:{baselineId, traceBaselineId, warning?}`。**会替换该作用域既有基线，先问用户确认，不要自动调用**。限制：run 属于该项目、用例与该 run 同分支、对应用例 attempt 必须 `status=passed`；**没有终态截图或没有渲染树直接拒绝**，不能设基。作用域严格取该 run 自身的分支 / 环境（不是默认分支、不是空环境）。若该执行没有步骤截图材料，只建终态视觉基线，`traceBaselineId=null` 并返回 `warning`（过程回放仍用原基线），不伪造证据。平台已无调试运行链路，设基不存在"非 debug"之类的额外状态限制。

## 接入准备（先按名复用，找不到再新建）

用户一句话里可能给了项目名/环境名（如「主干系统项目」「testrun222 环境」）。**先查后用，不要每次新建**：

| 目标 | 端点 | 要点 |
|---|---|---|
| 找项目 | `GET /projects/index` | 返回 `data.rows[]`，按 `name` 匹配；命中取 `id` 复用。用户直接给 id 则跳过 |
| 建项目 | `POST /projects/add` | 必填仅 `name`；`targetUrl`/`targetType`/`runnerPreference`/`webFormFactor` 可空。`targetType` 五值 `web`(默认)/`android`/`ios`/`computer`/`windows`；**非 web 端服务端强制 `runnerPreference='local'`**（传 cloud 无效），`webFormFactor` 仅 web 有效 |
| 改项目（含换目标端） | `PUT /projects/edit` | body 带 `id` + 要改的字段（含 `targetType`）；改后非 web 端同样收敛 local。改现有项目类型属用户配置变更，先问用户确认 |
| 找环境 | `GET /project-envs/index?projectId=<>` | 返回 `data.rows[]`（`{id,key,name,...}`），按 `name` 或 `key` 匹配，命中取 `id` 复用 |
| 建环境 | `POST /project-envs/add` | 没命中时；必填 `projectId`/`key`/`name`；域名不是环境字段，写进 `URL` 变量 |
| 写普通变量（如 URL） | `POST /project-env-vars/batch` | 整批原子 upsert，行只带 `name`+`value`，定位键 `(scope,envId,name)`，上限 500；**不碰保密变量**（碰了整批 400） |
| 写保密变量 | `PUT /project-env-vars/edit`（或 `POST /project-env-vars/add`） | **支持 secret！** DTO 带 `type:'secret'`+`value`，service 加密落库。见下方详解 |
| 查变量行 id | `GET /project-env-vars/index?projectId=&envId=&name=` | `data.rows[]` 里每条有 `id`；secret 值只掩码回显（前二+星+后二），但**拿 id 就够**用来 edit |
| 查变量 | `GET /project-env-vars/resolve?...` | 解析项目级→环境级，`secret` 类型**不回读值**（只回 null），别指望从这里拿凭据 |
| 取分支 | `GET /project-branches/default?projectId=<>` | 项目无分支时自动补「主分支」，返回 `branchId` |

**保密变量（USERNAME/PASSWORD/COOKIE/LOCAL_STORAGE/SESSION_STORAGE）写入方法**（已核实源码 `project-env-vars.service.ts`，勿再当成"API 不支持"）：

1. 新建项目/环境时平台会预填这六行约定变量（`URL/USERNAME/PASSWORD/COOKIE/LOCAL_STORAGE/SESSION_STORAGE`）的**空行**。先用 `GET /project-env-vars/index?projectId=&envId=&name=USERNAME` 找到该行的 `id`（name 是模糊匹配，取精确等于的那条）。
2. 用 `PUT /project-env-vars/edit`，body：`{"id":<行id>,"projectId":<项目id>,"type":"secret","value":"<明文值>"}`。service 会把 value 加密落库；repeat edit 传新 value 即覆盖。
3. 凭据类三个变量分别写：`USERNAME`=账号、`PASSWORD`=密码、`COOKIE`=站点登录态（用户给令牌时）；两个 storage 变量各写一份整站快照 JSON，如 `{"token":"abc","theme":"dark"}`，键和值都必须是字符串（`{}` 表示执行前清空）。**secret 值绝不放进 batch**（DTO 无 type 字段，会被判脏行整批拒绝）。
4. 值与令牌只在请求体里出现，不写日志、不写产物、不回显。

**绝不需要**：开浏览器登录平台、识别验证码、在平台前端代填。这些都基于过时的"保密变量 API 写不了"的错误结论——那是错的。复用已有项目/环境时**不清空已有配置**，变量写入只覆盖本次用户明确给的那几行；导入用例是覆盖语义（见下）。

## 附件变量（上传类测试用；skill 默认不自主配置）

变量按值来源分**文本变量**与**附件变量**两类，互不转换。附件变量的值不在 `value` 列，而是指向一个 OSS 文件，用例里仍用 `${NAME}` 引用。

| 目标 | 端点 | 要点 |
|---|---|---|
| 新建附件变量 | `POST /project-env-vars/attachment/create` | **multipart/form-data**，字段 `projectId`(int)、`scope`(`project`\|`environment`)、`envId`(environment 必填)、`name`、`description?`、`group?`、`file`。一次只能一个文件 |
| 换文件 | `PUT /project-env-vars/attachment/replace` | multipart，字段 `projectId`、`id`(=变量行 id)、`file`；落新对象并删旧 |
| 列表回显 | `GET /project-env-vars/index` | 附件行 `value` 为空，带 `fileId` 与 `attachment:{uri,originalName,size}`；不是"没配值" |
| 解析 | `GET /project-env-vars/resolve` | 附件项回 `{type:'string',value:null,attachment:{...}}`；**不回读文件内容** |

**限制（写侧强校验，别猜）**：
- 白名单：图片 `png/jpg/jpeg/webp/gif` + 文档 `xlsx/xls/docx/doc/pdf/csv/txt/json`；**MIME 与扩展名必须互相匹配**（防伪装）；单文件 **≤ 2MB**；原文件名 ≤ 200 字符。
- 变量名**不能**是浏览器态名（`COOKIE` / `LOCAL_STORAGE` / `SESSION_STORAGE`）；附件变量**不做保密**、不能改成 secret，也不能与文本变量互转（要换只能删了重建）。
- **批量接口不可用**：`POST /project-env-vars/batch` 遇到附件行判脏、整批 400 一行不落。附件只能走上面的单条 multipart 端点。
- 附件 URL 是**公共可下载的明文 URL**，会出现在快照/日志里——**不要放真正的机密文件**。
- 覆盖链：环境级附件**整体替换**项目级同名附件；**运行覆盖不支持附件**（命中即忽略并告警）。

**执行期**：runner 在用例执行前把全部附件变量预下载到 attempt 工作目录 `files/` 子目录，落地文件名归一化为 `变量名.原扩展名`；`${NAME}` 插值结果 = **本地文件绝对路径**（不是 URI、不是文件名）。所以用例里写 `上传 ${REPORT}` 即可，不要写死路径/URL。若文件下载失败或对象已不存在，attempt **执行前判失败**、错误码 `variable_file_missing`，**不扣积分**——这是配置/资源问题，不是用例文本问题，别改用例。

**前端配置入口（教用户时用这个）**：项目 → 配置 → 环境与变量（`/projects/<id>/config/env`，项目级在 `/config/var`）→ 新建/编辑变量的单条弹窗 → 「值来源」选 **附件变量** → 选文件上传；列表行有「附件」徽标与下载链接。

> **skill 纪律**：文档只说「支持上传附件」而不给具体文件时，**不猜文件与功能的对应关系**，不替用户上传。只有用户明确给了文件 + 明确说明对应功能 + 无歧义时才走上面端点；否则提示、教会用户配置，或与用户确认对应关系。详见 SKILL.md「附件变量类功能」门禁。

## 网络可达性判定与 runner 部署（阶段 2a，仅 web 项目）

云 runner 在公网，访问不到内网/私网地址；内网 web 项目必须走本地 runner。**这套探活只对 `targetType='web'` 有意义**——桌面/移动项目（windows/computer/android）没有站点 URL、服务端强制 local，跳过整段判定直接走本地 runner 部署（但接入命令要带 `--target-type`，见「runner 调度」节）。

**web 项目先短路明显内网地址**：取 `TARGET_HOST` 的 host，命中 `localhost` / `127.*` / `10.*` / `172.16.*–172.31.*` / `192.168.*` / `169.254.*` / IPv6 `::1`、`fc00::/7`、`fe80::/10`，或 `*.local`/`*.internal`/`*.lan` 后缀 → **直接判内网，不做下面的探活**（私网地址公网必然不可达，探活浪费且受用户是否连 VPN 干扰会误判），直接去查 `GET /runners/index?projectId=<>&pageSize=100` 有无 `online=1` 的本地机。其余地址才做下面两条 curl 探活。

两条 curl 判定（从 skill 所在机器发起）：

```bash
# 1) 本地视角：TARGET_HOST = 站点 origin（scheme://host[:port]，去掉 hash/路径）
curl -sS -o /dev/null -w '%{http_code}' --max-time 8 '<TARGET_HOST>'

# 2) 云端视角：借平台 nginx /proxy 让平台机器访问同一地址
curl -sS --max-time 10 \
  -H 'Cookie: h5qa_sid=<用户 PAT 明文，形如 atu_xxx:123>' \
  'https://aitestui.com/proxy?url=<TARGET_HOST 的 URL 编码>'
```

**`/proxy` 端点（nginx 层，不在 API 源码里，按线上行为为准）**：
- 路径：`GET https://aitestui.com/proxy?url=<urlencoded-target>`（**不在 `/api/v1` 下**，是站点根路径的 nginx location）。
- 必带 query `url`（否则 400 `Missing query param url`）、必带 cookie `h5qa_sid`（否则 403 `Missing cookie h5qa_sid`）。cookie 名不变，值就是 PAT 原文（形如 `atu_xxx:123`）——源码 `auth-cookie.util.ts` 注明「`h5qa_sid`：值即令牌明文」。
- `url` 必须完整 URL 编码（`https%3A%2F%2F...`）；参考线上样例：`https://aitestui.com/proxy?url=https%3A%2F%2Faitestui.com%2Fprojects%2F9%2Fhistory%2F132%3Faaa%3Dbbb`。
- nginx 行为：`proxy_pass $arg_url`；**清空上游 Cookie**（`proxy_set_header Cookie ""`）、固定 UA `Nginx-Checker/1.0`、连接/发送/读取均 5s 超时、不回写上游 Set-Cookie。即纯探活，不会登录被测系统。
- 响应解读：拿到目标站点返回的任意 HTTP 码（含 401/403/500）＝云端**可达**；403/502/504（来自 nginx 且 body 是 Missing cookie/Bad Gateway/Gateway Timeout）、连接失败、超时无响应＝云端**不可达**。区分 nginx 的 403（body `Missing cookie h5qa_sid`）与目标站点自己的 403（业务页面）。

**判定矩阵**：本地通 + 云端通 → 公网（默认云 runner）；本地通 + 云端不通 → 内网；本地不通 → 地址/本机网络问题，停下问用户。**判为内网后**（含上面短路的私网地址）：先 `GET /runners/index?projectId=<>&pageSize=100` 查有无 `online=1` 本地机——有就复用、切 local 后直接继续；查不到时**先问用户是否已有测试机在别的项目跑、要不要共用**：有则 `GET /projects/<源项目id>/runner-token` 取 token + `PUT /projects/<本项目id>/runner-token` 填同值（**读写均仅 Admin**，见「runner 调度」节），共用机在别的项目列表查不到属正常；确实没有才**用大白话询问用户是否要在本机安装并启动测试机程序**——同意就按下方命令在当前机器装+启动，不同意就把命令给用户自己决定装在哪台。桌面/移动项目同样走这套「查在线机 → 问共用 → 询问 → 装/启动 → 切 local → 确认在线」，只是跳过探活。

**内网项目要串的三个端点**（均带 PAT Bearer）：

| 目标 | 端点 | 要点 |
|---|---|---|
| 取 runner 接入 token | `GET /projects/<projectId>/runner-token` | 返回 `{token}`（`data.token`），即项目共享 runner token，用于拼 join 命令；**仅项目 Admin**（普通成员 403），勿与 PAT 混用 |
| 切本地执行偏好 | `PATCH /projects/<projectId>/execution-settings` | body `{"runnerPreference":"local"}`；不切则本地 runner 报 `project_preference_cloud` 领不到任务。仅 `local\|cloud` 两值 |
| 确认 runner 上线 | `GET /runners/index?projectId=<>&pageSize=100` | 列表项 `online=1` / `status` / `lastHeartbeatAt`（心跳驱动）；公网项目无需此步 |

**安装并启动本地 runner（无在线机时，先询问用户同意）**：先用大白话问「要不要在这台电脑安装并启动测试机程序」，用户同意才在当前机器执行平台现成命令 `npx aitestuirunner join --url https://aitestui.com/api --token <runner-token>`（web 项目缺省目标端）；`--url` 是**去掉 `/v1` 的 API 基址**（runner path 自带 `/v1`，传 `/api/v1` 会拼成 `/api/v1/v1/...`）。**桌面/移动项目必须追加 `--target-type <windows|computer|android>`**，否则 runner 按 web 上报、永远领不到任务。`join` 自动写配置 + 装 Chromium（桌面端跳过）+ 自检 + **常驻启动**（后台方式、别阻塞会话）；之后每天只需 `npx aitestuirunner start`。执行前先确认这台机器能访问内网/被测应用（桌面项目还要是能启动被测应用的那台 OS）；runner token 只在命令里用、不回显、不进产物。**只做接入准备，不代替执行用例**。用户不同意或想装到别的机器 → 把命令给他、由他决定装在哪，skill 不替他执行。装完轮询 `runners/index` 确认在线再继续。

## 项目自定义存储（数据不出内网；仅核对，不代配置）

项目可覆盖全局默认存储，让终态截图、逐步截图、像素差异、录像、渲染树、基线图、变量附件、报告与失败日志包等产物留在内网。未配置覆盖的项目行为逐字不变。配置入口只在项目页「项目 → 配置 → 存储」，端点是项目作用域（**不带 `/admin/` 前缀、无 `@Perm`**），**仅项目 Admin 可调用**：

| 目标 | 端点 | 要点 |
|---|---|---|
| 查看配置 | `GET /projects/<projectId>/storage-config` | 无配置返回 `null`；凭证**永不回显**，只有 `credentialConfigured: true/false` |
| 保存配置 | `PUT /projects/<projectId>/storage-config` | body 字段见下；凭证留空＝维持原值（写后不可读回） |
| 启停配置 | `PATCH /projects/<projectId>/storage-config` | body `{"enabled":true\|false}`；配置行只停用不删除 |
| 测试链路 | `POST /projects/<projectId>/storage-config/test` | 服务端写探针→读回→解析预览→清理，逐步返回成功/失败与卡点；不写真实产物 |

- `provider` 只有两种：`custom_oss`（S3 兼容对象存储，服务端用项目凭证签一次 PUT，测试机只发 HTTP PUT、**不持有对象存储密钥**；界面显示「阿里云 OSS」，兼容 MinIO/COS/OBS）与 `custom_upload`（自定义上传接口）。**没有配置行＝全局默认存储**，不是一个 provider。
- `custom_oss` 必填 `accessKeyId`/`accessKeySecret` + `previewRule`（支持 `{endpoint}`、`{bucket}`、`{region}`、`{objectKey}`）；标准 OSS 域名可从预览规则自动推断 `endpoint`/`bucket`/`region`，用 CDN/CNAME 域名时需在高级设置补上传接口与 Bucket（路径风格签名与 SigV4 scope 都依赖它们）。
- `custom_upload` 必填 `endpoint`，`token` 可空。runner 按契约 `POST {endpoint}`，请求头带 `Authorization: Bearer <token>`（无 token 则省略）、`X-H5QA-Object-Key`、`X-H5QA-Mime-Type`，请求体是产物原始字节；接口返回 2xx JSON `{"url":"<绝对地址>"}`。服务端直接 GET 该地址读取产物，**必须可匿名读取**；查看运行日志走 JS `fetch`，该地址还必须返回 `Access-Control-Allow-Origin`（值与站点 Origin 匹配或 `*`，fetch 不带凭证）；平台不调用 DELETE，对象生命周期由接口自管。非 2xx / 非法 JSON / `url` 缺失或非绝对地址均视为上传失败。
- **三方可达是硬约束**：存储接口与预览源要同时被测试机、平台服务、用户浏览器访问到；站点是 https 时预览源也必须是 https（否则混合内容被拦）。配置保存时有提示，执行前由用户/Admin 确认；平台不按测试机类型拦截派单。
- **fail-closed**：执行开始时快照有效存储配置，中途改配置只影响后续执行。配置不可达 / 凭证失效 / 上传失败 → run 失败、`errorCode=artifact_upload_failed`，**绝不回落公网默认存储**，机器费与时长费照收；渲染树读取、产物删除、基线比对、差异裁决、变量附件上传等服务端路径同样不回落。存储故障时连失败日志包也可能传不上去，只剩 DB 里的终止原因可查。
- **旧数据不迁移**：存量基线图和变量附件是公网绝对地址，无公网出口的测试机可能取不到；切换后让用户重建基线、重新上传附件。测试机版本不做拦截，老版本会把产物传到公网默认存储，需由用户自行保证已升级。
- **skill 纪律**：不代填 AccessKey / 上传 token，不擅自保存或启停配置；只在用户提到自定义存储时核对上述约束，把不达标项写进 `summary.md`，失败按 `artifact_upload_failed` 归因。产物地址一律以 artifacts 的 `previewUrl` 为准。

## 灌入用例（阶段 4）

`POST /test-cases/import`，**纯 JSON**，单批上限 500：

```json
{
  "projectId": 12,
  "branchId": 34,
  "items": [
    {
      "code": "SMOKE_CART_CHECKOUT",
      "name": "购物车结算下单",
      "format": "prompt",
      "tags": ["冒烟", "核心"],
      "selfHealEnabled": 1,
      "promptContent": "购物车结算下单\n1. 打开 /cart\n...\n断言：页面出现「下单成功」文案",
      "scriptContent": ""
    }
  ]
}
```

**字段类型（照抄，别凭印象拼）**——类型错了整批会被 422 拒掉，`items` 里的类型错误尤其隐蔽：

| 字段 | 类型 | 约束 |
|---|---|---|
| `projectId` / `branchId` | **number** | 必须是查项目/分支接口返回的 `id`，不能传名字、字符串 id 或环境名 |
| `items` | array | 单批 ≤ 500 |
| `code` | string | `^[A-Z][A-Z0-9_]{1,127}$`；不合规进 `failed[]` |
| `name` | string | ≤ 512 字符；留空表示不改动该列 |
| `format` | string | `prompt` / `yaml` / `code`，本 skill 恒用 `prompt` |
| `tags` | **string[]** | **必须是数组**，如 `["核心","用户管理"]`；单个 ≤ 64 字符、≤ 20 个。后端不限制标签取值，分层标签（冒烟/核心/负向）与业务标签（菜单名称等）可混用；传 `"冒烟,核心"` 这种逗号字符串会被 `isArray` 判失败 |
| `selfHealEnabled` | number | `0` 或 `1`，不是字符串 `"1"`、不是布尔 |
| `promptContent` / `scriptContent` | string | 各 ≤ 256 KiB；自然语言全文放 `promptContent` |

- 列为**驼峰**（`selfHealEnabled`/`promptContent`/`scriptContent`），不是下划线。
- 自然语言全文放 `promptContent`；非 prompt 格式仅作存档、runner 不读。
- `code`：trim → 非 `[A-Z0-9_]` 转 `_` → 大写，须匹配 `^[A-Z][A-Z0-9_]{1,127}$`；不合规进 `failed[]`。建议 skill 直接生成合规码。
- **XLSX 往返模板与 JSON 不是一回事**：表格里的 `tags` 单元格是 `"冒烟,核心"` 文本，平台前端会切成数组；本 skill 直接 POST 的 JSON **没有这一步转换**，必须自己给数组。生成 `pool.json` 后跑 `case-lint.mjs`，它会拦下字符串 tags。
- **冲突语义 = 覆盖**：命中即局部覆盖（空列不碰、format 不可变），未命中新建。反复导入会更新平台已有内容——首次接入确认目标项目是空的或用户接受覆盖。新建行 `selfHealEnabled` 默认 0，要勾选需显式传 `1`。
- 返回 `created/updated/unchanged/failed/warnings`，导入后逐一核对。`failed[]` 每行带行号和原因，按它改用例再重导。
- 载荷不合规时平台返回 422 并在 `message` 里给出具体字段（如 `tags must be an array`）；**按 message 定位字段自修，不要原样重试**。
- 另一通道 `POST /test-cases/import-zip`（一案一文件）本 skill 不用。

## 用例生成（无需外部模型配置）

「文档→用例」「失败→改用例」由执行本 skill 的 AI 自己完成（它本身就是 LLM），**不读取、不要求任何外部模型配置**。不向用户索取模型名、接口地址或密钥。

## 不做的改造（若要，记入 changes.md 最后统一开发）

- 「一个端点完成全部初始化」的聚合接口 —— 目前只能串多个现有端点。
- 平台内的「上传文档→生成用例」UI 入口 —— 目前生成只能在平台外（本 skill）。
- 导入接口回传 caseId —— 目前只回计数，需要按 code 反查。
- 本 skill 接 WebSocket / 订阅 SSE —— 浏览器端实时态由平台 WebSocket 权威快照负责，skill 只走 HTTP 轮询与按需日志端点。
- 本 skill 代填项目存储密钥或改存储配置 —— 凭证只由项目 Admin 在平台填写，skill 只核对与归因。

保密变量经 API 写入**已经支持**（用单条 `add`/`edit` 带 `type:'secret'`），不再列入待改造项；`batch` 仍然不支持 secret，别把两者混为一谈。
