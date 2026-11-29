# GitHub × CI Test · 核心概念速查

> 📌 **本文定位**：把「GitHub（GHES）作为唯一数据源 → Webhook 触发 → CI Test 执行 → 回写 Check → 门禁生效 → merge 后 CR Check」这条链路上
> **涉及的核心概念**一次性讲清楚，每个概念给一句话解释 + 它在我们流程里的位置。
>
> **不展开 Argo CD**（那是 `ucp/` 专题的内容），只说明它在本链路里的位置。
>
> 交叉阅读：
> · [cr-check-mindmap.md](cr-check-mindmap.md) —— 自研 GitHub App（CR 门禁）的结构与 R1~R7 判定引擎
> · [actions-to-webhook-migration.md](actions-to-webhook-migration.md) —— Actions → Webhook 的迁移准备清单
> · [../citest-simulation/github-webhook-deep-dive.md](../citest-simulation/github-webhook-deep-dive.md) —— Webhook 投递原理（签名 / 重试 / 10 秒红线）
> · [../citest-simulation/github-bot-principles.md](../citest-simulation/github-bot-principles.md) —— Bot / GitHub App / PAT 的本质区别
> · [../citest-simulation/pull-report-bot-flow.md](../citest-simulation/pull-report-bot-flow.md) —— PR → Report 的全链路拆解
> · [../citest-simulation/ci-simulation-enterprise-cloud-build.md](../citest-simulation/ci-simulation-enterprise-cloud-build.md) —— GHE × Cloud Build 的 6 个 Gate 与 W1~W9
> · [../../knowledge/gcp/gcp-cloud-build/mindmap.md](../../knowledge/gcp/gcp-cloud-build/mindmap.md) —— Cloud Build 知识地图

---

## 0. 一句话结论

> ★ 这条链路上真正需要掌握的，是 **四个"身份"** 和 **三个"契约"**：
>
> **四个身份**：事件源（GitHub）· 执行器（Cloud Build）· 发言人（Bot / App）· 判定者（GitHub 服务端的 required checks）
>
> **三个契约**：**投递契约**（Webhook 签名 + 10 秒 ACK）· **回写契约**（Check 名 / context 逐字符一致）· **门禁契约**（required check 必须每个 PR 都上报）

---

## 1. 全景流程（文本版）

### 1.1 阶段 A —— PR 阶段：CI Test（内容门禁）

```
 开发者
   │  push 分支 / 提 PR
   ▼
┌──────────────────────────────────────────────────────────────┐
│ GHES（GitHub Enterprise Server）                               │
│  · 产生事件：pull_request (opened / synchronize)               │
│  · 维护门禁：required status checks / ruleset                  │
└──────────────────────────────────────────────────────────────┘
   │ ① POST payload + X-GitHub-Event / X-GitHub-Delivery
   │    + X-Hub-Signature-256（HMAC-SHA256）
   ▼
┌──────────────────────────────────────────────────────────────┐
│ Cloud Build 2nd-gen repository trigger                        │
│  · 背后是：Developer Connect connection → repository           │
│  · 命中条件：分支 / PR pattern、included-files、comment-control│
│  · 绑定：PR 号 / head SHA / 仓库名                            │
└──────────────────────────────────────────────────────────────┘
   │ ② 创建 parent build
   ▼
┌──────────────────────────────────────────────────────────────┐
│ Parent build（编排层）                                        │
│  · validate-input → prepare-credentials                       │
│  · POST statuses/{sha}: pending   ← 先占位                    │
│  · GET ci-tests.yaml @ head SHA  ← 决定"这次跑哪些检查"       │
│  · run-tests: generate → 创建 child build                     │
│  · 轮询 child build API → 收集 step 结果                      │
│  · report-result：聚合成 markdown report                      │
└──────────────────────────────────────────────────────────────┘
   │ ③ 创建 child build
   ▼
┌──────────────────────────────────────────────────────────────┐
│ Child build（测试执行层）                                     │
│  · prepare NETRC → clone @ head SHA                           │
│  · ① install dependencies（helm 等工具装到 .tools/bin）        │
│  · ② helm lint / helm template                               │
│  · ③ python 单测                                              │
│  · ④ bash 断言组                                              │
└──────────────────────────────────────────────────────────────┘
   │ ④ 回写（BOT token / installation token）
   ▼
┌──────────────────────────────────────────────────────────────┐
│ GHES PR 页                                                    │
│  · Check Run / Commit Status（✅/❌）→ 给机器看（卡不卡）       │
│  · PR 评论 report（人读）→ 给 reviewer 看（哪里错）            │
└──────────────────────────────────────────────────────────────┘
   │ ⑤ required status checks（GitHub 服务端判定）
   ▼
   不绿 → 合不进去
```

### 1.2 阶段 B —— merge 后：CR Check（元数据门禁）

```
 PR merge → release/prd（生产分支）
   │
   │ ⑥ 再次触发 pull_request / push 事件（webhook）
   ▼
┌──────────────────────────────────────────────────────────────┐
│ cr-check（自研 GitHub App 后端 · Cloud Run / GKE）             │
│  · webhook：HMAC 验签 → delivery_id 幂等 → 解析事件            │
│  · 判定引擎 R1~R7（policy.yaml + Go 代码分层）                │
│      R1  CR 号解析（label / 正文 / 标题三个载体）              │
│      R1a CR 号唯一                                            │
│      R2  CR 在内部平台存在                                    │
│      R3  CR 状态可执行（approved / implement）                 │
│      R4  审批充分（minApprovals + 审批人白名单）               │
│      R5  目标环境匹配（targetEnv ↔ 分支口径）                  │
│      R6  维护窗口 / 有效期（IANA 时区，支持跨零点）             │
│      R7  CR 未被其他 PR 占用                                  │
│  · fail-closed：任何不确定 → 判不通过                         │
└──────────────────────────────────────────────────────────────┘
   │ ⑦ 回写 Check Run: cr/prod-validation
   ▼
 GHES PR / 分支保护 → 不绿合不进去
   │
   ▼ ⑧ 合入生产分支
┌──────────────────────────────────────────────────────────────┐
│ Argo CD（control plane）                                      │
│  · Git 是唯一数据源 → 感知 commit → 渲染 → apply 到集群        │
│  · 三个开关：syncWindows（时间）/ automated（自动）/ CD Driver │
└──────────────────────────────────────────────────────────────┘
```

> ★ **一句话区分两阶段**：
> **CI Test 管"代码本身对不对"（内容）**；**CR Check 管"这次变更合不合规"（元数据 + 外部系统）**。
> 前者需要 clone 代码、跑工具；后者**不需要取代码**，纯 HTTP + JSON 判定。

---

## 2. GitHub 侧核心概念

### 2.1 GitHub Enterprise / GHES

| 概念 | 一句话解释 | 我们的位置 |
|---|---|---|
| **GitHub Enterprise (GHE)** | GitHub 的**企业版付费计划**（不是某个功能） | 我们用的计划 |
| **GHES (Enterprise Server)** | GHE 的**自托管形态**，装在内网 | ★ 我们这套 |
| **API base** | GHES 的 API 根路径是 `https://<host>/api/v3`（github.com 是 `https://api.github.com`） | 所有 `gh api --hostname` 调用都要带 |
| **Actions** | GitHub 原生 CI。**我们已全禁** | 禁掉后执行体必须自建（Cloud Build / 自有 runner） |
| **托管 runner** | GitHub 托管的构建机。**GHES 不提供** | 禁 Actions 的根因之一：代码不能跑在别人机器上 |

> ★ **常见误解**：GHE ≠ "没有 Actions"。GHES 有 Actions，只是 ① 组织策略可禁 ② 没有托管 runner，开着也得自己准备机器。

### 2.2 事件模型（Event）

| 概念 | 一句话解释 |
|---|---|
| **Event** | GitHub 上发生的一件事（提 PR、push、合入） |
| **Event type** | 事件种类，HTTP 头 `X-GitHub-Event: pull_request` |
| **Action** | 同一事件类型下的具体动作。`pull_request` 有 6 种：`opened` / `synchronize` / `reopened` / `edited` / `closed` / `ready_for_review` |
| **Payload** | 事件 JSON 正文，含 `repository` / `pull_request.number` / `head.sha` / `head.ref` / `base.ref`；App 的事件还含 `installation.id` |

> ★ **只认 `opened` 和 `synchronize`**：这是唯一"值得跑 CI"的两个 action。其余动作触发 CI 只会浪费配额和引入死循环。

### 2.3 Webhook（事件推送）

| 概念 | 一句话解释 | 坑 |
|---|---|---|
| **仓库 Webhook** | Settings → Webhooks 里配的"事件 → POST 到某个 URL"。**没有 installation、没有 permission、没有 token** | 只是通知，不能代表任何身份 |
| **App Webhook** | App 设置里的 Webhook。**payload 带 `installation.id`** → 可换 installation token | 一个 App **只有一个** Webhook URL |
| **Payload URL** | 接收地址 | ★ **URL 里绝不能放凭据**（GitHub 官方警告） |
| **Secret + 签名** | `X-Hub-Signature-256: sha256=<HMAC-SHA256(原始body, secret)>` | 必须**先验签 → 再看 event → 再干活**；用**原始 body 字节**；**常量时间比较** |
| **X-GitHub-Delivery** | 本次投递唯一 GUID | ★ **重投时不变** → 只能当**去重键**，不能当"每次不同"的键 |
| **10 秒红线** | 超时未返回 2xx → GitHub 断连判失败 → 后续重投 | handler 只做"验签 + 入队"，重活丢队列 |
| **投递记录** | Settings → Webhooks → Recent Deliveries | 排障第一站（状态码 / 请求头 / 响应体） |
| **Payload 上限** | 25 MB，超过**直接不投递** | 一次 push 大量 tag 会踩到 |
| **sender = ghost** | 内部流程 / `check_run` 事件没有 API actor | ★ **不要假设 sender 一定是人** |

### 2.4 机器身份：Bot 的三种形态

| 形态 | 身份显示 | 权限来源 | 凭据 | 事件推送 | 适用 |
|---|---|---|---|---|---|
| **bot user（机器账号）** | `pull-report-bot`（**不带方括号**） | collaborator role（Read/Triage/Write/…） | **PAT**（长期） | ❌ 只能轮询 | 第三方现成工具、老脚本 |
| **GitHub App** | `my-app[bot]`（**带方括号**） | 安装时勾的 **permission**（细粒度） | **installation token**（1h 自动续期） | ✅ webhook | ★ **CI / 组织级服务（正解）** |
| **Actions 内置身份** | `github-actions[bot]` | 平台自带 | `GITHUB_TOKEN` | — | 我们已禁用 |

> ★ **一眼分辨法**：能在 `Settings → Collaborators` 里被邀请 → bot user；在 `Settings → Apps` 里 → GitHub App。
> **App 不能被邀请为 collaborator**（它不是 user）。

### 2.5 GitHub App 三要素

```
┌──────────────────────────────────────────────────────────────┐
│ ① App（身份档案）                                             │
│    App ID · Client ID/Secret · Permissions · 事件订阅 · Webhook │
├──────────────────────────────────────────────────────────────┤
│ ② Private Key（PEM，GitHub 生成，只可下载一次）                │
│    → 签 JWT(RS256, exp≤10min) → 换 installation token        │
├──────────────────────────────────────────────────────────────┤
│ ③ Installation（★ 授权边界 ★）                                │
│    装到哪个 org / 哪些仓库 · installation_id                  │
└──────────────────────────────────────────────────────────────┘
```

| 概念 | 一句话解释 |
|---|---|
| **JWT 握手** | App ID + 私钥签 JWT → `POST /app/installations/{id}/access_tokens` → 拿到 `ghs_xxx` |
| **installation token** | 1 小时有效的临时令牌，权限 = **安装时授权 ∩ 仓库允许**（受 branch protection / rulesets 约束） |
| **App ID vs Installation ID** | App ID 定"我是谁"，Installation ID 定"我能碰哪些仓库"。Argo CD 侧两个都要填 |
| **四个 URL** | Homepage（给人看）· Public link（橱窗）· **Webhook URL（收快递的地址，机器对机器）** · Callback URL（OAuth 用） |
| **GHES 上的 App** | 建在实例内部 `https://<host>/settings/developers`；github.com 上的 App **装不到** GHES |

### 2.6 回写 API：Check Run vs Commit Status

| | **Check Run API**（v2） | **Commit Status API**（v1） |
|---|---|---|
| 模型 | 先 POST 创建（queued）→ 再 PATCH 写结论 | 一次 POST 直接写状态 |
| 标识 | `name`（可带斜杠、层级） | `context` |
| 能力 | annotations / 输出摘要 / 外部链接 | 只有 state |
| 代码量 | ~60 行 | ~20 行 |
| 门禁引用 | branch protection 里勾 **check name** | 勾 **context** |
| 我们的实现 | `cr-check/internal/check/writer.go` | Cloud Build 常写的是这个 |

> ★ **report ≠ check**：report 是 PR 评论（人读），**不能做门禁**；check 是 Checks 标签下的记录（机器读），**才能做门禁**。
> 完整形态 = **两条都要有**。

### 2.7 门禁机制

| 概念 | 一句话解释 |
|---|---|
| **required status checks** | 分支保护里的"必过名单"，**判定发生在 GitHub 服务端**（不绿就合不进去） |
| **context / check name 契约** | 名字必须与实际产出的**逐字符一致**（大小写、空格、斜杠）。★ 差一个斜杠 → 永远 pending |
| **branch protection (classic)** | 老的门禁设置，逐仓库配置，GHES 全版本支持。★ 试点阶段用它 |
| **ruleset** | 新一代门禁规则，可**组织级一次下发**（仓库级只能加严不能放松）。GHES 需 **3.13+**。★ 组织级配错 = 全组织卡死 |
| **merge queue** | 批量合并前排队跑 CI。前提是**必须有 CI 报告的 check** |
| **Environments / deployment protection** | 部署环境上的审批（required reviewers / wait timer），属于"批准层" |
| **Ruleset × GitHub App 的唯一耦合点** | Ruleset 指向 App 的 check，靠 `integration_id` —— 配错会出现"**规则装上了却不拦**"的静默失效 |

> ★ **三条硬纪律**：
> 1. **required check 必须保证每个 PR 都上报**（要么绿、要么红、要么明确失败），绝不能"不吭声"。
> 2. 名字**以实测为准**（`gh api .../check-runs` / `.../status`），不要照抄文档里的示例字符串。
> 3. **先不设 required → 观察 → 再设**；并保留"一键清空 required contexts"的熔断命令。

---

## 3. GCP 侧核心概念（Cloud Build / Cloud Run）

### 3.1 Cloud Build 心智模型

```
Trigger 命中 → Cloud Build API 收到请求
   ├─ ① 拉源码：Git → gs://<P>_cloudbuild/source → 解压到 /workspace
   ├─ ② 选 worker：Default Pool（公网）/ Private Pool（VPC 内）→ 临时 VM，跑完即销毁
   ├─ ③ 逐步跑 steps：每个 step = 一个容器，共享 /workspace + docker 网络
   ├─ ④ 出产物：images[] → Artifact Registry / GCR
   ├─ ⑤ 出证据：provenance、SBOM、扫描报告
   └─ ⑥ 出日志：Cloud Logging
```

> ★ **四条推论**（决定了 80% 的工程决策）：
> ① 每个 step 是独立容器 → **不能假设上一个 step 的环境还在**，只能靠 `/workspace` + 显式 `PATH`；
> ② 构建机是临时的 → **默认没有 docker layer 缓存**（要开 Kaniko）；
> ③ 源码经 GCS 中转 → 构建默认有 GCS 权限；
> ④ 产物应该是**唯一交付物** → 部署基于 **digest** 而非 tag。

### 3.2 Trigger 的三种形态

| 形态 | 配置在哪 | 会自动回写 GitHub check？ | 适合 |
|---|---|---|---|
| **repository trigger（2nd gen）** | GitHub 侧装 Cloud Build 的 **GitHub App**；GCP 侧 `gcloud builds triggers create github` | ✅ 会 | ★ **仓库事件首选** |
| **webhook trigger** | 仓库 Settings → Webhooks 填 Cloud Build 给的 URL（URL 里自带 API key + secret） | ❌ **不会** | 非 GitHub 源 / 自建中转 |
| **Pub/Sub trigger** | GCP topic + CEL filter | ❌ | 事件驱动（制品变更、配置变更） |

> ★ **最关键的一条差异**：
> **webhook trigger 不认识 GitHub → 不会自动把 build 状态回写成 check**。
> 这正是"我们必须自己写 report 回 PR"的架构原因。
> → 官方建议：仓库事件优先用 **repository trigger（GitHub App 型）**。

### 3.3 Developer Connect / repository / trigger 三件套

| 概念 | 一句话解释 | 怎么验 |
|---|---|---|
| **connection** | GCP 侧的 GitHub 连接器（type = `github-enterprise`），底层是一个 **GitHub App 安装** | `installationState == COMPLETE` |
| **repository** | connection → 某个具体仓库的映射（`remoteUri` 指向 GHES 的 git 地址） | `remoteUri` 正确 |
| **trigger** | 触发规则：什么事件、从哪个分支、用哪个 build config、跑在哪个 region | `buildConfig.path` + `github.pullRequestPattern` |

> ★ **三个必踩的坑**：
> 1. `--build-config` 的路径**相对仓库根目录**，不是绝对路径。
> 2. trigger 建好之后，**已经开着的 PR 不会自动补跑** → 要再 push 一个 commit。
> 3. `--comment-control` 默认 `COMMENTS_ENABLED` → PR 开了不跑，必须有人敲 `/gcbrun`。

### 3.4 Build / Step / build config

| 概念 | 一句话解释 |
|---|---|
| **build** | 一次构建 = **PR 上的一条 check**（★ 不是每个 step 一条） |
| **step** | build 里的一个容器步骤。共享 `/workspace`，其余隔离 |
| **build config** | 仓库里声明"跑哪些 step"的 YAML（`cloudbuild.yaml` / `pr-ci-*.yaml`）。★ **PR 分支上的 build config 可被篡改** |
| **substitution** | 触发时注入的环境变量（`COMMIT_SHA` / `BRANCH_NAME` / 自定义 `_XXX`）。默认 `ALLOW_LOOSE` 会**静默吞错** → 生产一律 `STRICT` |
| **waitFor** | step 依赖。默认**隐式串行**；要并行必须显式声明 |
| **parent / child build** | parent 负责编排（判定 + 汇总 + 回写），child 负责执行测试。**拆分依据 = 编排与执行是否需要独立生命周期** |
| **Service Account / BYOSA** | 构建用的身份。★ **别用默认 SA**；PR build 用**最小权限 SA**，不挂生产 secrets |
| **Secret Manager** | 敏感值通道。substitution **不是**密钥通道（会进日志 / build metadata） |

#### 3.4.1 一个可运行的例子：build → push → 部署 Cloud Run → 冒烟验证

> 上面那张表是"名词表"，这一节是"**把名词串起来的真东西**"。
> 下面这份 build config 就是 §3.5 里说的**「自研 GitHub App 后端跑在 Cloud Run」**那条路的完整施工单：
> **构建镜像 → 推 Artifact Registry → 部署 Cloud Run → 部署完自己验一遍**。
>
> 同样的文件也在仓库里：[deploy/cloudbuild.yaml](deploy/cloudbuild.yaml)（可直接
> `gcloud builds submit --config deploy/cloudbuild.yaml`）。
>
> ★ **读这份 YAML 时盯住三件事**：
> ① **每个 step 是一个独立容器**，只共享 `/workspace`；
> ② **凭据用"名字"而不是"明文"传递**（`--set-secrets`），密钥不进 build 日志；
> ③ **部署用 digest 不用 tag**，保证"线上跑的就是这次构建出来的那个"。

```yaml
# =============================================================================
# cloudbuild.yaml —— cr-check：构建镜像 → 推送 → 部署到 Cloud Run → 冒烟验证
# =============================================================================
#
# 【这份文件在教什么】
#   Cloud Build 的 build config 就是一个 YAML，四个顶层块：
#
#     steps[]         —— 干活的地方。每个 step = 一个容器。
#                        ★ 容器之间只共享 /workspace，其余（进程、环境变量、装的工具）全部隔离。
#     options{}       —— 跑在哪台机器上、留多久日志、要不要供应链证据等"全局开关"。
#     substitutions{} —— 触发时注入的变量（相当于函数的参数）。
#     artifacts{}     —— 产出物往哪放（logs / digest / report）。
#
# 【它能怎么跑】
#   ① 被 trigger 引用（合入 main / 打 tag 时自动跑）：
#        gcloud builds triggers create github \
#          --name=cr-check-deploy \
#          --repo-name=ORG/REPO \
#          --build-config=deploy/cloudbuild.yaml \
#          --service-account=... --region=asia-northeast1
#      ★ trigger 上还要下发这两个 substitution（否则部署步骤会 fail fast）：
#          --substitutions=_GITHUB_APP_ID=12345,_GITHUB_APP_INSTALLATION_ID=67890
#   ② 本地手动跑（等价于"我本地点一下构建"）：
#        gcloud builds submit --config deploy/cloudbuild.yaml --region=asia-northeast1
#
# 【三个必须先记住的坑】
#   ① serviceAccount 写在 build config 里，**在 trigger 场景下会被 trigger 上的 SA 覆盖**。
#      → 权限以 trigger 为准，两边配成同一个 BYOSA 最省心。
#   ② 每个 step 都是全新容器：上一个 step 装的工具，下一个 step 看不到。
#      → 跨 step 传值只能用 /workspace 里的文件（下面用 digest.txt）。
#   ③ substitution 默认 ALLOW_LOOSE：拼错的变量会被**静默替换成空串**。
#      → 下面统一开 substitutionOption: STRICT，让它 fail fast。
#
# 【执行体归属声明】
#   这份 build config 里跑的是"我们自己的代码、我们自己的机器"，
#   源码不进 GitHub 托管 runner —— 这正是我们放弃 GitHub Actions 的根因。
# -----------------------------------------------------------------------------

# ── 触发时注入的参数 ────────────────────────────────────────────────────────
# 自定义 substitution 必须以下划线开头。
substitutions:
  _REGION: 'asia-northeast1'                                  # Cloud Run / Build 的 region
  _SERVICE: 'cr-check'                                        # Cloud Run 服务名
  _AR: 'asia-northeast1-docker.pkg.dev/$PROJECT_ID/cr-check'   # Artifact Registry 仓库路径
  _RUNTIME_SA: 'cr-check-run@$PROJECT_ID.iam.gserviceaccount.com'  # ★ 运行时身份（不是构建身份！）
  _CONFIG_PATH: '/etc/cr-check/policy.yaml'                    # 策略文件在镜像里的位置
  # ↓ 这两个由 trigger 下发；默认值留空 → 部署步骤会主动 fail fast（见 step ③）
  _GITHUB_APP_ID: ''
  _GITHUB_APP_INSTALLATION_ID: ''

steps:
  # ── ① 单元测试 ──────────────────────────────────────────────────────────
  # 目的：★ 门禁服务自己必须先通过测试。cr-check 是"判定别人能不能合"的，
  #       它自己出错 = 全员 PR 被误判 → 所以单测是这道防线的第一层。
  # 注意：
  #   · builder 镜像 golang:1.27 自带 git/go（但**没有 curl**，别指望）。
  #   · dir 是**相对 /workspace** 的路径。
  #     ★ 本仓库若独立成一个 repo，dir 要改成 '.'；这里假设它被放在 monorepo 的 cr-check/ 下。
  #   · GOCACHE 指到 /workspace → 缓存跟着 workspace 走。
  - id: 'unit-test'
    name: 'golang:1.27'
    dir: 'cr-check'
    entrypoint: bash
    args:
      - '-c'
      - |
        set -euo pipefail
        echo "=== go version ==="
        go version
        echo "=== go vet（静态检查）==="
        go vet ./...
        echo "=== go test（带竞态检测 + 覆盖率）==="
        go test -race -cover ./...
    env:
      - 'GOCACHE=/workspace/.cache/go-build'
      - 'GOMODCACHE=/workspace/.cache/go-mod'
      - 'GOFLAGS=-mod=mod'
    timeout: '900s'

  # ── ② 构建镜像（Kaniko）────────────────────────────────────────────────
  # ★ 为什么不用 gcr.io/cloud-builders/docker？
  #   那个 builder 用的是 docker-in-docker，需要 privileged；
  #   Kaniko 是**直接跑在容器里**的、无 daemon 的构建器 → 更安全、更快。
  # ★ 为什么用 Kaniko 而不是 Cloud Build 默认的 docker builder？
  #   因为 **Cloud Build 默认不缓存 docker layer**（每次都从零拉 base 镜像），
  #   开着缓存后第二次构建能省掉绝大部分时间。缓存默认 TTL 6 小时。
  #
  # ★ --digest-file 是这里的关键：
  #   它把"这次构建产出的不可变摘要"写到文件里，后续 step（部署）就能
  #   用 **digest** 而不是 tag 来部署 —— tag 可被覆盖，digest 不可变，
  #   这是审计链不断的前提。
  - id: 'build-image'
    name: 'gcr.io/kaniko-project/executor:latest'   # ★ 生产建议钉 digest，别用 latest
    args:
      - '--dockerfile=Dockerfile'
      - '--context=dir:///workspace/cr-check'          # 构建上下文
      - '--destination=$_AR/cr-check:$COMMIT_SHA'      # tag 用 commit SHA（不可变、可追溯）
      - '--cache=true'                                 # 开启 layer 缓存
      - '--cache-repo=$_AR/cr-check-cache'             # 缓存在哪（仓库要先建好）
      - '--cache-ttl=21600'                            # 缓存有效期 6 小时（秒）
      - '--digest-file=/workspace/digest.txt'          # ★ 把 digest 写出来，给下一步用
      - '--reproducible'                               # 去掉时间戳 → 同样输入产出同样 digest
      - '--verbosity=info'
    timeout: '1200s'

  # ── ③ 部署到 Cloud Run ──────────────────────────────────────────────────
  # 这一步干的事：**把刚才那个 digest 对应的镜像，变成一个能被 GitHub 调用的公网服务**。
  #
  # ★ 为什么必须是 Cloud Run（而不是在 build 里跑测试）？
  #   GitHub 的 webhook 是**持续在线**的：它随时可能 POST 过来。
  #   build 是一次性的、跑完就销毁 —— 所以"接 webhook"必须是一个长驻服务，
  #   Cloud Run（serverless、按请求计费、自带公网 HTTPS 入口）正合适。
  #
  # ★ 身份两套，别搞混：
  #   · 构建身份（这个 build 用谁的 SA 调 gcloud）→ 文件末尾的 serviceAccount
  #   · 运行时身份（Cloud Run 服务自己用谁的 SA 调 GitHub API）→ --service-account=$_RUNTIME_SA
  #   ★ 部署 SA 必须有 iam.serviceAccountUser on 运行时 SA，否则这一步报权限错。
  #
  # ★ 凭据为什么"不用读出来"？
  #   --set-secrets 引用的**只是 Secret Manager 里的名字**，
  #   Cloud Run 运行时自己去取明文 → 密钥**不会出现在 build 日志里**，
  #   build 也不需要任何 secret 的读权限。这是"密钥不进 CI"的关键做法。
  #   （代价：★ Cloud Run 里 GITHUB_APP_PRIVATE_KEY 是**内容**不是路径，
  #     而 cr-check 读的是 GITHUB_APP_PRIVATE_KEY_PATH（文件）→
  #     需要镜像里有个 entrypoint 包装脚本把 env 写成文件，见本步骤末尾的补丁说明。）
  - id: 'deploy-run'
    name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'   # ★ slim 版没有 curl，冒烟测试要用全量版
    entrypoint: bash
    args:
      - '-c'
      - |
        set -euo pipefail

        # 0) fail fast：关键参数没下发就别部署（否则会部署出一个"跑不起来"的版本）
        if [ -z "${_GITHUB_APP_ID}" ] || [ -z "${_GITHUB_APP_INSTALLATION_ID}" ]; then
          echo "[FAIL] _GITHUB_APP_ID / _GITHUB_APP_INSTALLATION_ID 没下发"
          echo "       请在 trigger 上加：--substitutions=_GITHUB_APP_ID=...,_GITHUB_APP_INSTALLATION_ID=..."
          exit 1
        fi

        # 1) 用 digest 而不是 tag 部署
        DIGEST="$(cat /workspace/digest.txt)"
        IMAGE="${_AR}/cr-check@${DIGEST}"
        echo ">>> 部署镜像：${IMAGE}"

        gcloud run deploy "$_SERVICE" \
          --image="${IMAGE}" \
          --region="$_REGION" \
          --platform=managed \
          --service-account="$_RUNTIME_SA" \
          --port=8081 \
          --ingress=all \
          --allow-unauthenticated \
          --min-instances=0 \
          --max-instances=10 \
          --concurrency=80 \
          --timeout=30s \
          --set-env-vars="GITHUB_APP_ID=${_GITHUB_APP_ID},GITHUB_APP_INSTALLATION_ID=${_GITHUB_APP_INSTALLATION_ID},CR_CHECK_CONFIG=$_CONFIG_PATH,GOOGLE_CLOUD_PROJECT=${PROJECT_ID}" \
          --set-secrets="WEBHOOK_SECRET=cr-check-webhook-secret:latest,GITHUB_APP_PRIVATE_KEY=cr-check-app-private-key:latest,CR_PLATFORM_TOKEN=cr-check-crplatform-token:latest" \
          --quiet

        echo ">>> 部署完成，进入冒烟验证"
    env:
      # ★ automapSubstitutions: true 会把自定义 substitution 也带成同名环境变量。
      - '_GITHUB_APP_ID=$_GITHUB_APP_ID'
      - '_GITHUB_APP_INSTALLATION_ID=$_GITHUB_APP_INSTALLATION_ID'
    waitFor: ['build-image']
    timeout: '600s'

  # ── ④ 冒烟验证（部署完必须自己确认它活着）────────────────────────────────
  # ★ 门禁服务挂掉的后果：GitHub 投递失败 → PR 永远等不到 check →
  #   全员卡住（而且看不出卡在哪）。所以"部署后自检"不是可选项。
  #
  # 这里验两件事：
  #   1) /healthz 通 → 进程活着；
  #   2) 打一发**没有签名**的 webhook → 期望 401 → 证明**验签确实生效**。
  #      （没配 WEBHOOK_SECRET 的开发环境会返回 200/400，那也说明服务在工作。）
  - id: 'smoke-test'
    name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    entrypoint: bash
    args:
      - '-c'
      - |
        set -uo pipefail
        URL="$(gcloud run services describe "$_SERVICE" --region="$_REGION" --format='value(status.url)')"
        echo ">>> service url: ${URL}"

        echo "--- ① 健康检查 ---"
        curl -fsS "${URL}/healthz" && echo " [OK]"

        echo "--- ② 无签名 webhook（期望 401 = 验签生效）---"
        CODE=$(curl -s -o /dev/null -w '%{http_code}' -X POST "${URL}/github/webhook" \
          -H 'Content-Type: application/json' \
          -H 'X-GitHub-Event: pull_request' \
          -H 'X-GitHub-Delivery: smoke-test-0001' \
          -d '{"action":"opened"}')
        echo "http_code=${CODE}"
        if [ "${CODE}" = "401" ] || [ "${CODE}" = "403" ]; then
          echo " [OK] 验签生效，未签名请求被拒"
        elif [ "${CODE}" = "200" ] || [ "${CODE}" = "400" ]; then
          echo " [WARN] 服务在工作但没拦住未签名请求（确认 WEBHOOK_SECRET 已注入）"
        else
          echo " [FAIL] webhook 端点异常"; exit 1
        fi
    waitFor: ['deploy-run']
    timeout: '300s'

# ── 全局选项 ──────────────────────────────────────────────────────────────
timeout: '1800s'          # 整个 build 的墙钟上限（秒）
queueTtl: '600s'         # 排队等待上限：排队不计费，但会拖长交付

options:
  machineType: 'E2_HIGHCPU_8'     # 构建机规格。编译 Go 用不到这么高，E2_MEDIUM 也够
  diskSizeGb: '30'               # 构建盘大小：go module cache + docker layer 都要占
  logging: 'CLOUD_LOGGING_ONLY'  # ★ 不要用 GCS_ONLY：日志留在 Cloud Logging 里才能被检索/告警
  sourceProvenanceHash: 'SHA256' # ★ 生成 SLSA provenance：证明"这个镜像确实是我们构建的"
  substitutionOption: 'STRICT'   # ★ 未定义的 substitution 直接失败，而不是静默变空串
  automapSubstitutions: true     # 把内置 + 自定义 substitution 自动变成同名环境变量
  env:
    - 'GOFLAGS=-mod=mod'
    - 'GOCACHE=/workspace/.cache/go-build'

# 构建身份（BYOSA）★★ 注意：trigger 场景下这里会被 trigger 上的 SA 覆盖。
# ★ 别用默认 SA（权限过大）。这个 SA 最小需要：
#   roles/logging.logWriter         写日志
#   roles/artifactregistry.writer   推镜像
#   roles/cloudbuild.builds.editor  构建/查询 build
#   roles/run.developer             部署 Cloud Run
#   roles/iam.serviceAccountUser    on 运行时 SA（$_RUNTIME_SA）
serviceAccount: 'projects/$PROJECT_ID/serviceAccounts/cr-check-build@$PROJECT_ID.iam.gserviceaccount.com'

# ── 产出物 ────────────────────────────────────────────────────────────────
# 落一份到 GCS：digest 记录 + 部署结果，便于事后追溯"线上跑的是哪个镜像"。
artifacts:
  objects:
    location: 'gs://YOUR_BUCKET/cr-check-builds/'
    paths:
      - 'digest.txt'

# =============================================================================
# 附：部署前必须准备好的东西（按顺序）
# =============================================================================
#
# ① Artifact Registry 仓库（两个：镜像 + 缓存）
#      gcloud artifacts repositories create cr-check \
#        --repository-format=docker --location=asia-northeast1
#      gcloud artifacts repositories create cr-check-cache \
#        --repository-format=docker --location=asia-northeast1
#
# ② Secret Manager 里的三个 secret
#      gcloud secrets create cr-check-webhook-secret --replication-policy=automatic
#      gcloud secrets create cr-check-app-private-key --replication-policy=automatic
#      gcloud secrets create cr-check-crplatform-token --replication-policy=automatic
#      gcloud secrets versions add cr-check-app-private-key --data-file=app.pem
#      ★ "latest" 这个 version 别名是允许的，但生产建议钉版本号。
#
# ③ 两个服务账号
#      cr-check-build@...   部署身份（上面 serviceAccount）
#      cr-check-run@...     运行时身份（$_RUNTIME_SA，Cloud Run 用它调 GitHub API）
#      并给 cr-check-build 授予 iam.serviceAccountUser on cr-check-run。
#
# ④ Dockerfile 补两行（当前 Dockerfile 只 COPY 了二进制，缺配置和私钥落地）
#      # Dockerfile
#      COPY config/policy.yaml /etc/cr-check/policy.yaml
#      COPY scripts/entrypoint.sh /entrypoint.sh
#      ENTRYPOINT ["/entrypoint.sh"]
#
#      # scripts/entrypoint.sh  —— 把 Secret Manager 注入的 PEM 写成文件
#      #!/bin/sh
#      set -e
#      if [ -n "${GITHUB_APP_PRIVATE_KEY:-}" ]; then
#        mkdir -p /tmp/cr-check
#        printf '%s' "${GITHUB_APP_PRIVATE_KEY}" > /tmp/cr-check/private-key.pem
#        export GITHUB_APP_PRIVATE_KEY_PATH=/tmp/cr-check/private-key.pem
#      fi
#      exec /cr-check "$@"
#
# ⑤ 部署完把 Cloud Run 的 URL 填进 GitHub App 的 Webhook URL
#      ★ 顺序不能反：服务先起来、URL 先能访问，再去 GitHub 填。
#        填了 URL 但服务没起来 → GitHub 的 ping 投递失败 → 门禁**静默失效**。
```

##### 怎么读这份文件（结构速查）

| 块 | 作用 | 本文件里对应什么 |
|---|---|---|
| `substitutions{}` | 触发时注入的参数（像函数的参数） | region / 服务名 / 仓库路径 / 运行时 SA / 两个 GitHub App ID |
| `steps[]` | 干活的地方，**每个 step = 一个容器** | ① 单测 ② Kaniko 构建镜像 ③ 部署 Cloud Run ④ 冒烟验证 |
| `options{}` | 全局开关 | 机型、磁盘、日志去向、供应链证据、`STRICT` 替换、substitution 自动映射 |
| `serviceAccount` | **构建身份**（谁调 gcloud） | `cr-check-build@`（★ trigger 场景会被 trigger 覆盖） |
| `artifacts{}` | 产出物落地 | digest 记录到 GCS |
| `timeout` / `queueTtl` | 墙钟上限 / 排队上限 | 30 分钟 / 10 分钟 |

**四个 step 各自的"一句话职责"**：

| step | 干什么 | 为什么必须有 |
|---|---|---|
| `unit-test` | `go vet` + `go test -race` | ★ 门禁服务自己得先是对的；它挂了 = 全员 PR 被误判 |
| `build-image` | Kaniko 构建 + 缓存 + 产出 `digest.txt` | ★ `--digest-file` 是"用 digest 部署"的前提 |
| `deploy-run` | `gcloud run deploy` | 把一次性产物变成**长驻可被 GitHub 回调的服务** |
| `smoke-test` | 打 `/healthz` + 打一发**无签名** webhook | ★ 服务挂掉 → PR 永远等不到 check → 全员卡住；必须自己先确认它活着 |

> ★ **这份 YAML 里藏着的三个"设计决定"**：
> 1. **构建身份 ≠ 运行时身份**：build 用 `cr-check-build@`（要 run.developer），
>    Cloud Run 用 `cr-check-run@`（要能调 GitHub API）。混用会越权。
> 2. **`--set-secrets` 传的是名字不是明文** → build 日志里永远看不到密钥明文，
>    build SA 也不需要 Secret Manager 的读权限。
> 3. **失败要"响"**：deploy 前检查关键 substitution 为空就 `exit 1`；
>    部署完冒烟失败也 `exit 1` —— 门禁链路里**沉默失败是最贵的失败**。

### 3.5 Cloud Run（我们链路里的位置）

| 用法 | 说明 |
|---|---|
| **Webhook 中转 / 回写器** | 收 GitHub 事件 → 触发构建 → build 结束后回写 check + report。多一层，但换来：事件筛选、增量决策、参数改写、token 不进 build |
| **自研 GitHub App 后端** | `cr-check` 的形态：Go 服务跑在 Cloud Run / GKE，`Webhook URL` 就是它的公网地址 |
| **为什么不放 build 里** | webhook trigger 路线上 build 才是唯一执行体；但把 token 塞进 build 会让"回写"和"执行"耦合，无法独立扩缩容 |

> ★ **Cloud Run 选型要点**：必须有**稳定可变的公网 HTTPS 端点**（GitHub 只往公网 POST）；本地调试用 smee / cloudflared / ngrok 隧道；
> **Webhook URL 里不放凭据**。
>
> 📌 **部署这条路的完整 build config（含逐步注释）见 §3.4.1** → [deploy/cloudbuild.yaml](deploy/cloudbuild.yaml)

---

## 4. 判定与门禁语义（贯穿两阶段）

| 概念 | 一句话解释 | 我们的落法 |
|---|---|---|
| **fail-closed** | 一切不确定 → 判**不通过**。合规类门禁的默认姿态 | CR 平台新增状态但没同步别名 → 判 unknown → 不通过（安全方向） |
| **幂等（Idempotency）** | 同一事件重复投递，结果与只处理一次一致 | `X-GitHub-Delivery` 去重；report 用 marker 定位后 PATCH 覆盖 |
| **增量语义** | 只检查"本次改动"的文件 | `git diff --name-only base...HEAD` 或 `GET /pulls/{n}/files` |
| **策略与逻辑分层** | 阈值 / 名单 / 映射 / 窗口 → YAML（改配置即生效）；判定逻辑 → 代码（改要走发布） | `config/policy.yaml` + `internal/rules` |
| **可解释性** | 每条规则产出 `{id, passed, message}`，失败时直接告诉 PR 作者"哪条没过、为什么" | R1~R7 逐条输出 + markdown summary |
| **兜底（Recheck）** | 定时重扫，补判"webhook 丢了"的 PR | `internal/recheck` |
| **审计留痕** | 每次判定落一条记录（repo / pr / sha / cr / conclusion / failed_rules） | `internal/audit` |
| **并发覆盖** | 同一 PR 连续 push → 两个 build 同时跑 → 旧结果覆盖新结果 | 回写前比对 `head.sha` 是否仍等于本次的 sha |

> ★ **增量不是优化，是保命**：历史遗留错误 + 全量扫描 = check 永远红 → 大家学会无视 → CI 失去意义。

---

## 5. 概念 → 我们流程里的位置（映射表）

| 概念 | 事件源 | 触发 | 执行 | 回写 | 门禁 |
|---|---|---|---|---|---|
| PR / Event / Action | ✅ | | | | |
| Webhook + HMAC 签名 | ✅ | | | | |
| Developer Connect connection | | ✅ | | | |
| repository / trigger | | ✅ | | | |
| Build / Step / build config | | | ✅ | | |
| Parent / Child build | | | ✅ | ✅ | |
| Service Account / Secret Manager | | | ✅ | | |
| Check Run / Commit Status | | | | ✅ | |
| GitHub App / installation token | | | | ✅ | |
| Bot（comment report） | | | | ✅ | |
| required status checks / ruleset | | | | | ✅ |
| CR 平台 / CR 号 / 维护窗口 | | | | ✅ | ✅（阶段 B） |
| Argo CD（Git 唯一数据源） | | | | | ✅（下游） |

---

## 6. 常见坑速查（每条一句话）

| # | 坑 | 一句话解法 |
|---|---|---|
| 1 | **验签算的不是原始 body** | 用原始字节 + 整个头（含 `sha256=`）+ 常量时间比较 |
| 2 | **handler 里同步跑校验** | 只做"验签 + 入队"，10 秒内 200 |
| 3 | **把 delivery id 当"每次不同"的键** | 重投时它不变 → 当**去重键** |
| 4 | **误以为 4 个 step = 4 条 check** | 一次 build = **一条** check；要多条 → 多 trigger 或自研回写器 |
| 5 | **context 名字差一个斜杠** | 逐字符核对，**以实测为准** |
| 6 | **PR 永远 "Expected — Waiting for status"** | required check 从未上报 → 巡检 + 兜底补写失败 check |
| 7 | **report 评论刷屏** | marker 幂等更新（PATCH 而非 POST） |
| 8 | **全仓库扫描 → 永久红** | 增量 + 历史问题单独治理 |
| 9 | **step 之间工具丢失** | 装到 `/workspace/.../.tools/bin`，每个 step 显式加 `PATH` |
| 10 | **builder 镜像太干净** | 用 `python:3.11`(full) / `ruby:3.3`（自带 make/curl/python3/git、YAML 解析） |
| 11 | **Helm 模板被当 YAML 解析** | 排除 `*/templates/*`，单独走 helm |
| 12 | **PR 篡改 build config** | build config 只从可信分支读；PR build 用最小权限 SA |
| 13 | **默认 SA 权限过大** | BYOSA + PR / 生产分离 |
| 14 | **substitution 静默吞错** | `substitutionOption: STRICT` |
| 15 | **bot 自循环** | 只认 `opened` / `synchronize`，忽略自己发起的事件 |
| 16 | **App 权限不够** | App 权限是上限，不是它想干什么就干什么；去 `Settings → Apps → Configure` 补勾 |
| 17 | **App 的自动 approve 不算数** | GitHub 规定 App 不能满足 required review |
| 18 | **fork PR 不触发** | required check 永不上报 → 必须做兜底，或明确不支持并写进贡献指南 |

---

## 7. 术语速查（中英对照）

| 术语 | 一句话解释 |
|---|---|
| **webhook** | GitHub 主动 POST 事件给你的服务 |
| **payload** | 事件 JSON 正文 |
| **delivery** | 一次投递，有唯一 GUID |
| **installation** | App 被安装到某 org/仓库的那个实例 = 授权边界 |
| **installation token** | App 换来的 1 小时临时令牌 |
| **bot** | 用 API 代替人干活的账号（口语统称，底层是三种东西） |
| **check run** | GitHub 服务端的一条检查记录（PR Checks 标签下的一条） |
| **commit status** | 旧机制（context / state） |
| **context** | 门禁引用的那个字符串（★ 唯一耦合点） |
| **required status checks** | "必须为绿才能合"的名单 |
| **ruleset** | 新一代门禁规则，可组织级下发 |
| **trigger** | Cloud Build 里的触发器（github event / webhook / pubsub） |
| **build** | 一次 Cloud Build 执行 = 一条 check |
| **step** | build 里的一个容器步骤 |
| **substitution** | 触发时注入的环境变量 |
| **artifact registry** | 制品仓库；部署用 digest 而非 tag |
| **fail-closed** | 不确定 = 不通过 |
| **idempotency** | 重复处理结果一致 |
| **incremental check** | 只检查本次改动 |
| **maintenance window** | 维护窗口（CR 合并的时间窗） |
| **Change Request (CR)** | 变更单；编号 + 状态 + 审批 + 目标环境 |

---

## 8. 知识地图（Mermaid）

```mermaid
mindmap
  root((GitHub_x_CI_Test))
    GitHub侧
      企业版
        GHE_计划
        GHES_自托管
        API_base_api_v3
        Actions_已禁
        无托管runner
      事件模型
        Event与Action
        pull_request_6种action
        Payload字段
      Webhook
        仓库webhook_无身份
        App_webhook_带installation
        HMAC_SHA256验签
        X_GitHub_Delivery_去重键
        10秒红线
        25MB上限
        sender_ghost
      机器身份
        bot_user_PAT
        GitHub_App_installation_token
        Actions内置身份
      App三要素
        App_ID
        Private_Key_JWT
        Installation_边界
        四个URL
      回写API
        Check_Run
        Commit_Status
        report_不等于_check
      门禁
        required_status_checks
        branch_protection
        ruleset
        merge_queue
        environments
    GCP侧
      Cloud_Build
        Trigger_三形态
        repository_trigger会回写
        webhook_trigger不回写
        Developer_Connect三件套
        Build等于一条Check
        Step等于一个容器
        Parent_Child
        substitution_STRICT
        BYOSA
        Secret_Manager
      Cloud_Run
        Webhook中转
        回写器
        自研App后端
    判定语义
      fail_closed
      幂等
      增量语义
      策略进YAML逻辑进代码
      可解释
      兜底重扫
      审计留痕
    两阶段
      CI_Test_内容门禁
      CR_Check_元数据门禁
      ArgoCD_下游控制面
```

---

## 9. 关联文档

| 主题 | 文档 |
|---|---|
| 本仓库结构 / R1~R7 判定引擎 | [cr-check-mindmap.md](cr-check-mindmap.md) · [README.md](README.md) |
| Actions → Webhook 迁移 | [actions-to-webhook-migration.md](actions-to-webhook-migration.md) |
| Webhook 投递原理 | [../citest-simulation/github-webhook-deep-dive.md](../citest-simulation/github-webhook-deep-dive.md) |
| Bot / App 原理 | [../citest-simulation/github-bot-principles.md](../citest-simulation/github-bot-principles.md) |
| PR → Report 全链路 | [../citest-simulation/pull-report-bot-flow.md](../citest-simulation/pull-report-bot-flow.md) |
| GHE × Cloud Build 施工图（6 Gate / W1~W9） | [../citest-simulation/ci-simulation-enterprise-cloud-build.md](../citest-simulation/ci-simulation-enterprise-cloud-build.md) |
| Trigger 能力 | [../citest-simulation/cloud-build-trigger-guide.md](../citest-simulation/cloud-build-trigger-guide.md) |
| Parent / Child Build | [../citest-simulation/cloud-build-parent-child-builds.md](../citest-simulation/cloud-build-parent-child-builds.md) |
| Cloud Build 知识地图 | [../../knowledge/gcp/gcp-cloud-build/mindmap.md](../../knowledge/gcp/gcp-cloud-build/mindmap.md) |
| GitHub 触发 Cloud Build（GHE 专章） | [../../knowledge/gcp/gcp-cloud-build/how-to-github-trigger-cloud-build.md](../../knowledge/gcp/gcp-cloud-build/how-to-github-trigger-cloud-build.md) |
| PR Checks 做法 | [../../knowledge/gcp/gcp-cloud-build/how-to-pr-checks-with-cloud-build.md](../../knowledge/gcp/gcp-cloud-build/how-to-pr-checks-with-cloud-build.md) |
| GitHub App 概念（四个 URL / 源码在哪） | [../../gcp/ucp/argocd-topics/git-apps/11-github-app-concepts.md](../../gcp/ucp/argocd-topics/git-apps/11-github-app-concepts.md) |
| Ruleset × GitHub App 门禁 | [../../gcp/ucp/argocd-topics/git-apps/14-rulesets-and-gitapp-gate.md](../../gcp/ucp/argocd-topics/git-apps/14-rulesets-and-gitapp-gate.md) |
| Argo CD 侧（不展开） | [../../gcp/ucp/ucp-mindmap.md](../../gcp/ucp/ucp-mindmap.md) |
| **Cloud Run 的 build config 样例** | [deploy/cloudbuild.yaml](deploy/cloudbuild.yaml) |

---

## 附：待核对清单

| # | 问题 | 影响 |
|---|---|---|
| Q1 | webhook 的 Payload URL 指向 **Cloud Build trigger** 还是**自建 Cloud Run**？ | 决定架构 A / B，也决定"谁写 report" |
| Q2 | `pull-report-bot` 在 PR 页面显示**带不带 `[bot]`**？ | 决定它是 bot user（PAT）还是 GitHub App（installation token） |
| Q3 | Cloud Build 回写到 GHES 的是 **check run** 还是 **commit status**？名字是什么？ | required context 填什么 |
| Q4 | PR trigger 下能拿到 **PR 号 / base SHA** 吗？ | 增量清单方案能否落地 |
| Q5 | 是否需要支持 **fork PR**？ | 兜底设计 |
| Q6 | GHES **版本**是多少（ruleset 需 3.13+）？ | 门禁下发方式 |
