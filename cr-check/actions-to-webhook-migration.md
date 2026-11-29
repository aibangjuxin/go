# 从 GitHub Actions 切换到 Webhook —— 迁移方案与准备清单

> 这份文档回答一个问题：**把"GitHub Actions 免费提供的门禁能力"换成"自己写的 Webhook 服务"，到底要准备什么？**
>
> 交叉阅读：
> · [cr-check-mindmap.md](cr-check-mindmap.md) —— 本项目（Webhook → 判定 → 回写 Check Run）的整体结构
> · [README.md](README.md) —— cr-check 的完整运行手册（本地验证 / 部署 / 配置）
> · [../citest-simulation/github-webhook-deep-dive.md](../citest-simulation/github-webhook-deep-dive.md) —— Webhook 投递原理、签名算法、安全清单、架构 A/B 对比
> · [../citest-simulation/pull-report-bot-flow.md](../citest-simulation/pull-report-bot-flow.md) —— 企业内部 PR → webhook → 构建 → report 全链路
> · [../citest-simulation/trigger/README.md](../citest-simulation/trigger/README.md) —— 可复用的"校验 + report"脚手架

---

## 0. TL;DR

1. **个人用户完全可以自己写 webhook**，GitHub 仓库级 Webhook 不需要企业账号、不需要备案域名。
2. 但**不是"把 yaml 校验逻辑搬进 webhook"**这么简单：
   Actions 免费替你做了 **4 件事**（事件源 / 取代码 / 执行环境 / 回写 Check），换成 webhook 后，
   **其中 3 件半要自己实现**。
3. **真正可迁移的是"校验逻辑本体"**（shell / python / ruby 脚本），
   本仓库 [../citest-simulation/trigger/scripts/checks/](../citest-simulation/trigger/scripts/checks/) 已经有一份可直接复用的。
4. 最容易卡住的不是代码，是 **① 公网 HTTPS 端点** 和 **② 回写用的 token 权限**。
5. **cr-check 已经把 3.5 件事全部实现了一遍**（验签 / 幂等 / 异步队列 / Check Run 回写 / 兜底重扫）——
   要做"个人版最小实验"，最好的路径是**复用 cr-check 的骨架，只换判定逻辑**。
6. ★ **根本动因**：Actions 的执行体是 **GitHub 托管的 runner** → 源码和测试跑在别人的机器上，
   企业合规通常不允许。**自建 webhook 的真正价值是"把执行体收回自己掌控"**（详见 §1.1）。

---

## 1. ★ 先摆正：Actions 免费给了你什么

以 [../.github/workflows/pr-checks.yml](../.github/workflows/pr-checks.yml) 为例——
那个 yaml 只是**"描述"**，不是"逻辑本体"。真正的执行体是 GitHub 的 runner，它替你包了 4 层：

| # | Actions 免费提供 | 换成 webhook 后谁来做 | cr-check 里对应件 |
| :-- | :--- | :--- | :--- |
| ① | **事件源**：`on: pull_request` → runner 被唤醒 | 你在仓库 Settings → Webhooks 里订阅 `pull_request`，GitHub POST 到你的 URL | `internal/webhook/handler.go` |
| ② | **取代码**：`actions/checkout@v4`（含 `fetch-depth: 0`） | ❗**自己来**：clone / 下载 tarball / Contents API | ❌ **未实现**（cr-check 不需要代码） |
| ③ | **执行环境**：ubuntu runner，自带 ruby/python3/bash/git | ❗**自己来**：本地机器或容器（`python:3.11` / `golang` 镜像都自带大部分） | ❌ **未实现** |
| ④ | **回写结果**：每个 job 结束自动变成 PR 上的一条 Check | ❗**自己来**：调 Checks API 或 Commit Status API | `internal/check/writer.go` |
| ⑤ | 触发编排 / 并发取消 / 日志 UI / 矩阵 / cache | ❗自己来（用队列 + worker 替代） | `internal/queue/queue.go` |
| ⑥ | 失败重投可见（Recent Deliveries） | 自己留痕 | `internal/audit/` |

★ 所以准确的说法不是"yaml 校验转到 webhook"，而是：

> **校验逻辑（脚本）原样复用；
> 把 Actions 提供的"取代码 / 跑环境 / 回写 Check"这三件事自己实现出来；
> 再把"事件编排"从 runner 换成队列 + worker。**

### 1.1 ★ 根本动因：执行体在别人家 —— 这才是"自建 webhook"的真正理由

上面的对照表讲的是"怎么做"，但**为什么要做**才是关键。

**Actions 的执行体是 GitHub 提供的 runner**（`runs-on: ubuntu-latest` 就是 GitHub 托管的一台虚拟机）。
也就是说：**你的源码被 checkout 到 GitHub 的机器上，在 GitHub 的网络、磁盘、镜像、账号体系里执行测试**。

| 维度 | GitHub Actions（托管 runner） | 自建 Webhook + 自有执行机 |
| :--- | :--- | :--- |
| 代码在哪跑 | **GitHub 的机器** | 你的机器 / 你的集群 |
| 源码经过谁 | GitHub（组织之外） | 只有你自己（自己 clone） |
| 依赖下载出口 | GitHub 的出口 IP | 你的出口 IP（可白名单、可审计） |
| 执行环境 | GitHub 镜像（不可改） | 自己的镜像（可钉版本、可离线、可定制工具链） |
| 日志与制品留存 | GitHub（按套餐与策略） | 自己的存储（保留期自定、可脱敏） |
| 可审计性 | 只能看 Actions 日志 | 自己的审计日志（本仓库 `internal/audit`） |
| 触达外网的能力 | 受 GitHub 出站策略限制 | 你说了算 |

企业合规里最常见的红线正是这一条：
**"源码与构建产物不得离开组织可控的环境"**（不出内网 / 不出境、依赖下载不得走公网、执行环境必须可审计、制品必须自有留存）。
一旦 CI 跑在 GitHub 托管 runner 上，**你的测试数据、依赖清单、甚至内网探测型测试的流量都发生在别人的环境里**。

★ 所以"自建 webhook"的真正价值**不是"省钱"，也不是"不想写 yaml"**，而是：**把"执行体"收回自己的掌控。**
Webhook 服务本身只是**入口**：它把事件（PR 号、分支、sha）翻译成一次"由你决定在哪里执行"的任务。

**⚠️ 一个必须诚实的澄清**（别把话说满）：

- Webhook 方案解决的是 **"执行体归属"**（谁跑测试）；
- 它**不能**让源码不出 GitHub —— 除非代码压根不在 GitHub 上（那就得 GHES + 内网 CI）；
- 代码是从 GitHub 拉到你自己的机器上执行的（**拉取动作发生在你这边**）；
  如果连"拉取"都不允许，那就是**另一类方案**（GHES / 内网 Git 镜像 / 离线包分发）。

企业版的三条路线（本仓库另有专文）：

| 路线 | 做法 | 改动力 | 代价 |
| :--- | :--- | :--- | :--- |
| **A · 执行体自控（最短路径）** | Actions **self-hosted runner** 装在自己机器上，`runs-on` 改一行 | yaml、逻辑、Check 回写全不动，GitHub 继续帮 | 要自己维护 runner 机器 |
| **B · 连 GitHub 都自建** | GHES + Prow / OpenShift CI + 自建 runner | 事件、代码、执行体全在组织内 | 成本最高 |
| **C · 保留 GitHub + 自建中转** | 仓库 Webhook → 你的服务 → 你的执行机 | 事件与执行体自控，GitHub 只当代码托管 | **本仓库 cr-check 就是形态 C** |

> 📌 另见：[../citest-simulation/openshift-ci-prow-enterprise.md](../citest-simulation/openshift-ci-prow-enterprise.md)（GHES 路线）与
> [../citest-simulation/ci-simulation-enterprise.md](../citest-simulation/ci-simulation-enterprise.md)（企业版路线图）。

★ **个人用户视角**：这条路的收益不是合规，而是"**不被 GitHub 的配额、镜像、策略绑住**"，
以及"**能顺便写点自己的代码**"——这就是 cr-check 这个仓库存在的意义。

---

## 2. 两种切换形态（先想清楚你要哪一种）

| | **形态 A：CI 检查搬运** | **形态 B：门禁整体自研** |
| :--- | :--- | :--- |
| 目标 | 把 `pr-checks.yml` 的语法校验搬到 webhook | 把"PR 能不能合"的判定从 Actions/分支保护搬到自己的服务 |
| 判定对象 | **代码内容**（YAML 能不能解析、shell 能不能 `bash -n`） | **元数据 + 外部系统**（CR 单状态、维护窗口、审批人数） |
| 需要取代码？ | ✅ 必须 | ❌ 不需要（只看 PR 标题/正文/label） |
| 需要执行环境？ | ✅ 必须（要 ruby/python3/bash/helm） | ❌ 不需要（纯 HTTP + JSON） |
| 难点 | 取代码、跑脚本、回写多状态 | 幂等、状态机、fail-closed、误判责任 |
| 谁在做 | 个人用户练手 | **cr-check**（就是本项目） |

★ **重要提醒**：形态 A **并没有减少工作量**——
Actions 的 runner 免费给你一个干净的、装好工具的、有网络有缓存的执行环境。
搬走之后，你要自己解决"在哪跑、装什么、跑多久、失败怎么重试"。**个人用户的公开仓库用 Actions 是完全免费的。**

→ **建议**：形态 A 当**技术预研 / 学习**做（理解 webhook 链路），真正要落地的门禁走形态 B（= cr-check）。

---

## 3. ★ 需要准备的清单（6 项 + 自有域名方案）

### 3.1 一个公网可达的 HTTPS 地址（最容易卡住）

GitHub 只往**公网** POST，`localhost` 不行。核心需求只有一个：**一个 GitHub 能访问到的、固定不变的 HTTPS 地址。**
下面按"临时调试 → 长期运行"排开：

#### ① `cloudflared tunnel --url http://localhost:8081`（Cloudflare 临时隧道，30 秒上手）

**它做了什么**：

1. 在你本机启动一个 `cloudflared` 客户端，它向 Cloudflare 边缘发起**出站**连接（不需要你开入站端口）；
2. Cloudflare 随机分配一个公网域名（形如 `https://random-words.trycloudflare.com`）；
3. 之后**任何到这个域名的 HTTPS 请求，都被反向代理回你本机的 `http://localhost:8081`**。

**特点**：不需要公网 IP、不需要备案、不需要域名、不需要 TLS 证书（Cloudflare 边缘已经终结 TLS）。

**⚠️ 代价**：这是 **Quick Tunnel（快速隧道）**，域名**跟进程走** —— 进程一停、域名就作废，重启后又是另一个域名。
→ 填进 GitHub 的 Payload URL 后**随时会失效**，所以它只适合**调试**；要长期跑必须换成 ③（命名隧道）。

```bash
# 本地跑 webhook 服务（监听 8081），另开一个终端起隧道
go run ./cmd/server -addr :8081
cloudflared tunnel --url http://localhost:8081
# 终端会打印一行：Your quick Tunnel has been created! Visit it at https://xxx-yyy.trycloudflare.com
# 把这个 https://xxx-yyy.trycloudflare.com/webhook 填进 GitHub 仓库的 Payload URL
```

#### ② `ngrok http 8081`（同类工具，换个厂商）

**它做了什么**：和 ① 是同一类东西 —— 在本地开一条**出站隧道**，把 `localhost:8081` 暴露成一个公网 HTTPS 地址
（免费版形如 `https://xxxx.ngrok-free.app`）。

**特点**：

- 上手一样快，还自带一个**网页流量检查器**（能看到完整请求头 / 请求体 / 响应码），**调 webhook 事件特别顺手**；
- 免费版需要注册拿一个 **authtoken**（`ngrok config add-authtoken <TOKEN>`）；
- 免费版**每次重启地址会变**（付费版才能固定域名）→ 同样只适合调试。

```bash
ngrok config add-authtoken <TOKEN>
ngrok http 8081          # 打印出 Forwarding https://xxx.ngrok-free.app → http://localhost:8081
ngrok http 8081 --domain webhook.caep.uk   # 付费/自有域名绑定能力（视其套餐而定）
```

#### ③ 命名隧道 + 自己的域名（长期方案，见 §3.7）

`cloudflared tunnel run <TUNNEL_NAME>`：隧道在 Cloudflare 侧**有名字、有固定域名**，URL 永不改变，
→ **可以安全地长期填进 GitHub 的 Payload URL**。

#### ④ `smee`（只做"事件转发"，不暴露端口）

**它做了什么**：`smee --port 8081 --url https://<id>.smee.io` 建立一条**由本地主动外连**的通道；
smee.io 的服务器收到 GitHub 的投递后，通过这条通道把请求**原样转给你本地 8081**。

**特点**：

- **GitHub 官方文档推荐的 webhook 调试方式**；本地服务甚至可以只是 `http://localhost`，不需要证书；
- **payload 会经过第三方（smee.io）** → 只用于调试，别拿生产 secret；
- 它不是"暴露服务"，而是"**代理投递**"——本地端口仍然只对本机可见。

**五种方式对比**：

| 方式 | 公网地址稳定性 | 要账号吗 | 本地要开端口/证书 | 适合 |
| :--- | :--- | :--- | :--- | :--- |
| ① `cloudflared tunnel --url`（Quick Tunnel） | ❌ 重启就变 | 否 | 否 | 临时调试 |
| ② `ngrok http 8081` | ❌ 免费版重启就变 | 要（免费 token） | 否 | 临时调试（有流量检查 UI） |
| ③ 命名隧道 + 自有子域 | ✅ **永久固定** | 要（CF 账号） | 否 | **长期 / 生产** |
| ④ `smee` | ⚠️ 通道固定，但 payload 过第三方 | 要（smee id） | 否 | 调试真实事件 |
| ⑤ 自有 VPS + Caddy/Let's Encrypt | ✅ 固定 | — | 要（开 443） | 不想依赖 CF |

| 场景 | 方案 |
| :--- | :--- |
| 本地开发 / 调试 | **smee.io**（GitHub 官方推荐）、`cloudflared tunnel --url http://localhost:8081`、`ngrok http 8081` |
| 长期运行 | Cloud Run / Fly.io / 一台 VPS / GKE Ingress（本仓库 `deploy/` 就是这套） |
| 企业内网 | 反向代理 + TLS 证书 + **静态 IP / 固定域名**（webhook URL 不能变） |

> ⚠️ **Payload URL 里不要放任何凭据**（GitHub 官方明确警告：URL 会进日志、进 Referer、进代理记录）。

| 场景 | 方案 |
| :--- | :--- |
| 本地开发 / 调试 | **smee.io**（GitHub 官方文档推荐）、`cloudflared tunnel --url http://localhost:8081`、`ngrok http 8081` |
| 长期运行 | Cloud Run / Fly.io / 一台 VPS / GKE Ingress（本仓库 `deploy/` 就是这套） |
| 企业内网 | 反向代理 + TLS 证书 + **静态 IP / 固定域名**（webhook URL 不能变） |

> ⚠️ **Payload URL 里不要放任何凭据**（GitHub 官方明确警告：URL 会进日志、进 Referer、进代理记录）。

### 3.2 一个 secret（高熵随机串）

填进仓库 webhook 的 **Secret** 字段 → GitHub 每次投递带 `X-Hub-Signature-256: sha256=<HMAC-SHA256(原始 body, secret)>`。

你的服务**必须先验签、再看事件、再干活**。顺序反了 = 任何人都能伪造投递触发你的构建。
→ cr-check 实现：`internal/webhook/signature.go`（常量时间比较）。

### 3.3 一个能回写 PR 的 token

公开仓库**读**代码不需要 token；**写**需要：

| 方案 | 权限 | 适用 |
| :--- | :--- | :--- |
| fine-grained PAT（推荐） | 选具体仓库 → `Checks: Read & write`、`Pull requests: Read & write`、`Contents: Read-only` | 个人用户、细粒度 |
| 经典 PAT | `repo` scope | 个人用户最省事 |
| GitHub App installation token | App 授权范围内的 permission | **cr-check 用的就是这个**（`internal/gh/client.go`，按 `installation_id` 缓存） |
| fine-grained PAT（形态 A 专用） | `Commit statuses: Read & write` | 只用 Commit Status API 时 |

### 3.4 事件订阅（最小订阅原则）

只勾 **"Pull requests"**，action 认 `opened` / `synchronize` / `reopened`；忽略 `closed` / `edited`。

★ 仓库级 webhook **不支持 `schedule`**（定时跑要靠外部调度器或 App）。
★ `sender.login` 可能是 `ghost`（内部流程触发的事件），**不要假设 sender 一定是人**。

### 3.5 取代码的方式（形态 A 必需，形态 B 不需要）

| 方案 | 做法 | 优点 | 坑 |
| :--- | :--- | :--- | :--- |
| **A. tarball（最省事）** | `GET /repos/{owner}/{repo}/tarball/{head_sha}` → 解压到临时目录 | 公开仓库免 token，一次 HTTP 拿到完整树 | 无历史 → **做不了增量 diff** |
| **B. git clone** | `git clone --depth 1` + `git fetch origin {base_sha}` | 能算 `git diff base...head`（增量检查） | 要装 git；要处理鉴权 |
| **C. Contents API + PR files API** | `GET /pulls/{n}/files` 拿改动列表 → `GET /contents/{path}?ref={sha}` 取内容 | 不用 clone，流量小 | 大文件有大小限制（1MB / 100MB 阈值） |

★ **为什么必须增量**：`../.github/workflows/pr-checks.yml` 注释里已经写明原因——
仓库里 `base/git.sh` 有**真实的 bash 语法错误**，全量扫描会永远红，久而久之大家学会无视它。
**CI 最常见的死法就是"历史遗留错误 + 全量扫描"。**
现成的增量实现：`../citest-simulation/trigger/scripts/lib_changed.sh`（拿不到 base 时退化成全量，宁可多查也不静默跳过）。

### 3.6 执行环境（形态 A 必需）

| 需要什么 | 怎么来 |
| :--- | :--- |
| `bash` / `python3` / `git` | 本机就有；容器用 `python:3.11`（full，自带 make/curl/python3/git/tar）或 `golang:1.22` |
| `ruby`（YAML 解析） | macOS/Linux 常自带；容器里要 `apt-get install -y ruby`，或改用 python 的 yaml 模块 |
| `helm` | 见 `../citest-simulation/trigger/scripts/install_deps.sh`（幂等装到 `.tools/<os>-<arch>/bin`） |
| 临时目录 | 每次事件一个独立目录，结束即删（避免并发互相污染） |

### 3.7 用自有域名 `caep.uk` + Cloudflare 免费方案（方向性探索）

**前提**：`caep.uk` 已经托管在 Cloudflare（DNS 在 CF 手里）→ 天然具备做这件事的条件，**而且不用花钱**。
以下是四条可行路线（只讲方向与代价，不做实施）：

| 方案 | 大致做法 | 免费额度 / 成本 | 适合 |
| :--- | :--- | :--- | :--- |
| **A · Cloudflare 命名隧道（最推荐）** | CF Zero Trust → Networks → Tunnels 建一个 tunnel；在你的机器上常驻 `cloudflared tunnel run`；DNS 加一条 `webhook.caep.uk → <tunnel-id>.cfargotunnel.com` 的 CNAME（面板点一下） | Tunnel 本身免费；域名与证书用 CF 免费版即可 | **长期跑 webhook 服务**：URL 固定、TLS 证书自动续期、**不需要公网 IP、不需要备案、源站零入站端口** |
| **B · Cloudflare Workers 路由** | 把 `caep.uk/gh-webhook` 的请求交给一个 Worker：Worker 里做**验签 + 限流 + 入队**，再 `fetch` 到源站或写进 Queues / KV | 免费版有每日请求量额度（具体以 CF 控制台为准） | 想把"验签 / 脱敏 / 限流"放到边缘；**不适合**直接跑校验脚本（Worker 是短时限执行） |
| **C · 只用 CF 做 DNS + 橙云代理** | 源站自己有公网 IP（VPS）+ Caddy/Nginx 申请 Let's Encrypt 证书，DNS 指向源站并开橙云 | CF 免费版代理可用 | 已有服务器、想要最简单可控的链路 |
| **D · Actions self-hosted runner（最省事的一档）** | **不动 webhook**：把 `runs-on: ubuntu-latest` 改成 `runs-on: [self-hosted, linux]`，runner 装在你自己机器上 | runner 免费 | **"执行体自控"的最短路径**：yaml、逻辑、Check 回写全都还是 GitHub 帮的，**只换执行环境** |

★ **给个人用户的推荐顺序**：

- **只想跑通链路** → ④ smee 或 ① Quick Tunnel（调试）+ fine-grained PAT 回写 status；
- **要长期稳定、零运维** → **方案 A**：命名隧道 + `webhook.caep.uk`（URL 永久固定，GitHub 里填一次就不用再管）；
- **如果你的真实目的其实是"执行体自控"** → 直接上 **方案 D**（self-hosted runner），
  比自建 webhook 少写 90% 的代码，而且 PR 上的 Check、日志、重跑按钮全都是现成的。

⚠️ **免费方案要留意的坑**：

- Cloudflare 免费版**不含** Argo Smart Routing / 高级 WAF 规则 / 大陆网络优化；
  如果 `caep.uk` 的访问者主要在境内，免费线路的稳定性要**实测**（备选：把源站放在离用户近的地域，或加一层备用投递源）。
- **隧道客户端必须常驻**（systemd / launchd / Docker `restart=always`），否则 GitHub 投递直接失败。
- **CF 边缘终结 TLS** → 回源可以走 `http://localhost:8081`（隧道内部），但**应用层仍然必须自己验签**（HMAC secret 才是真秘密，域名不是）。
- 免费额度是**有限**的：Worker 有每日请求上限、Tunnel 本身不限但受你源站带宽影响 —— 具体数字以 CF 控制台为准。
- GitHub 的 Payload URL **必须是公网可访问 + 证书有效**，自签证书不行（GitHub 侧 SSL verification 建议保持开启）。

---

## 4. 回写用哪个 API（关键选择）

| | **Commit Status API**（v1 推荐起步） | **Check Runs API**（v2 高级） |
| :--- | :--- | :--- |
| 调用 | 一次 `POST /repos/{o}/{r}/statuses/{sha}` | 先 `POST` 创建（`queued`）→ 再 `PATCH` 写结论 |
| 多项检查 | 多个 `context`（如 `yaml-syntax` / `script-syntax`） | 多个 `name`（如 `PR Checks / YAML 语法校验`） |
| PR 上显示 | Checks 标签里能看到多条 status | 原生 Check，带 annotations / 输出 / 外部链接 |
| 代码量 | ~20 行 | ~60 行 |
| 门禁 | Branch protection 里勾 **context 名** | 勾 **check name**（★ 逐字符一致） |
| 本仓库对应 | — | `internal/check/writer.go`（写的就是 Check Run） |

★ **个人用户做形态 A，用 Commit Status API 最省事**：
你 yaml 里的 3 个 job 就对应 3 个 `context`，PR 上一样是 3 条记录，一样能设成 required。

> ⚠️ **一个必踩的坑**：`checkName` / `context` **必须与分支保护里 required status check 逐字符一致**，
> 差一个斜杠就永远 pending。

---

## 5. 最小骨架（Go，`net/http`，与本仓库同语言）

```go
// 形态 A 最小骨架：验签 → 过滤事件 → 丢队列 → 立刻 200
package main

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
	"encoding/json"
	"io"
	"net/http"
	"os"
)

func secret() []byte { return []byte(os.Getenv("WEBHOOK_SECRET")) }

func verify(body []byte, header string) bool {
	mac := hmac.New(sha256.New, secret())
	mac.Write(body)
	want := "sha256=" + hex.EncodeToString(mac.Sum(nil))
	return hmac.Equal([]byte(want), []byte(header)) // ★ 常量时间比较
}

func main() {
	http.HandleFunc("/webhook", func(w http.ResponseWriter, r *http.Request) {
		body, _ := io.ReadAll(r.Body)

		// ① 先验签（用原始 body 字节，不是解析后重新序列化）
		if !verify(body, r.Header.Get("X-Hub-Signature-256")) {
			w.WriteHeader(http.StatusUnauthorized)
			return
		}

		// ② 再看事件类型
		switch r.Header.Get("X-GitHub-Event") {
		case "ping":
			w.WriteHeader(http.StatusOK) // ping 必须能 2xx
			return
		case "pull_request":
		default:
			w.WriteHeader(http.StatusOK)
			return
		}

		var p struct {
			Action string `json:"action"`
			PR     struct {
				Number int `json:"number"`
				Head   struct {
					SHA string `json:"sha"`
					Ref string `json:"ref"`
				} `json:"head"`
				Base struct {
					Ref string `json:"ref"`
				} `json:"base"`
			} `json:"pull_request"`
		}
		_ = json.Unmarshal(body, &p)

		// ③ 只认 opened / synchronize / reopened
		switch p.Action {
		case "opened", "synchronize", "reopened":
		default:
			w.WriteHeader(http.StatusOK)
			return
		}

		// ④ 立刻 ACK（★ 10 秒红线），重活丢队列
		go func(n int, sha string) {
			// download tarball → 跑 checks → POST /statuses/{sha}
		}(p.PR.Number, p.PR.Head.SHA)

		w.WriteHeader(http.StatusOK) // ← 必须在 10 秒内
	})
	http.ListenAndServe(":8081", nil)
}
```

★ **10 秒红线**：GitHub 10 秒内没收到 2xx 就**断连判失败**，并可能在后续重投。
所以 handler 只做"验签 + 落队列"，**绝不能在里面同步跑校验**。
cr-check 的对应设计：`server.syncEval`（生产必须 `false`）+ `internal/queue` 的 worker pool。

---

## 6. GitHub 侧配置步骤

### 6.1 建 webhook（UI）

仓库 → **Settings → Webhooks → Add webhook → Add new webhook → Webhook**

| 字段 | 填什么 |
| :--- | :--- |
| Payload URL | `https://<你的域名>/webhook`（**不放凭据**） |
| Content type | `application/json`（用 form-urlencoded 时 body 是 `payload=<urlencoded json>`，**验签要算在原始 body 上**） |
| Secret | 高熵随机串（和 `WEBHOOK_SECRET` 环境变量一致） |
| SSL verification | 保持开启 |
| Which events | **Individual events → Pull requests**（★ 不要选 "Send me everything"） |
| Active | 勾上 |

### 6.2 用 CLI 建（更快）

```bash
gh api --method POST repos/aibangjuxin/go/hooks \
  -f config='{"url":"https://<你的域名>/webhook","content_type":"json","secret":"<SECRET>","insecure_ssl":"0"}' \
  -f events='["pull_request"]' -f active=true
```

### 6.3 验证

```bash
# 看有没有投递成功、状态码多少
gh api repos/aibangjuxin/go/hooks --jq '.[] | {id, active, events, url: .config.url}'
gh api repos/aibangjuxin/go/hooks/HOOK_ID/deliveries --jq '.[] | {id, event, status_code, delivered_at}'

# 本地没公网地址时，用 smee 转发
smee --port 8081 --url https://<smee-id>.smee.io
```

---

## 7. ★ 五个必踩的坑

1. **验签用原始 body 字节**（不是"解析 JSON 再序列化"）；比较的是**整个头**（含 `sha256=` 前缀）；用**常量时间比较**。
2. **10 秒超时**：handler 只做"验签 + 落队列"，立刻 200。慢 = GitHub 断连 = 判失败 = 重复投递。
3. **幂等**：`X-GitHub-Delivery` 在**重投时不变** → 不能当"每次不同"的键，要当**去重键**。
   （cr-check 的 `internal/queue` 就是这么做的，日志里会看到 `duplicate`。）
4. **别全量扫仓库**：历史遗留错误会让 CI 永远红。增量优先（`lib_changed.sh`）。
5. **bot 自循环**：`pull_request` 事件如果由自己触发（`sender` 是 bot），要防死循环；
   `check_run` / `check_suite` 这类事件 `sender.login == "ghost"`。

---

## 8. 切换执行清单（分三阶段）

### 阶段 ① · 本地 mock 跑通（不需要公网、不需要 GitHub）

- [ ] `cr-check` 已经能跑：`make run`（mock 模式，内置假 CR 平台 + 日志型 check writer）
- [ ] 用 `scripts/send-test-event.sh` 发构造事件，看判定 / 幂等 / 审计日志
- [ ] 想验 HMAC：加 `WEBHOOK_SECRET` 环境变量后再发一次

### 阶段 ② · 接真 webhook

- [ ] 准备公网 HTTPS 端点（smee / cloudflared / Cloud Run / GKE Ingress）
- [ ] 仓库 Settings → Webhooks 填 URL + Secret + 订阅 `pull_request`
- [ ] 提一个 PR → 看 Recent Deliveries 的状态码是 2xx
- [ ] 确认 Check Run 真的出现在 PR 的 Checks 标签里（**这一步是"回写"的验收点**）
- [ ] `checkName` 与分支保护里的 required check **逐字符核对**

### 阶段 ③ · 接门禁

- [ ] 分支保护规则里把 `checkName` 勾成 required
- [ ] 故意搞红一次（比如 `base/git.sh` 写坏）→ 确认 PR 真的合不进去
- [ ] 配 `recheck` 兜底（`server.recheckIntervalSeconds`）：补判漏掉的 PR
- [ ] 审计留痕（`internal/audit`）+ Prometheus 指标（`internal/observability`）上线

---

## 9. 与 cr-check 现有实现的对照（哪些已经有、哪些要新写）

| 需要的能力 | cr-check 现状 | 形态 A 还要补什么 |
| :--- | :--- | :--- |
| HMAC 验签 | ✅ `internal/webhook/signature.go` | — |
| 事件解析 / action 过滤 | ✅ `internal/webhook/handler.go` | — |
| 幂等去重（delivery id） | ✅ `internal/queue` | — |
| 异步队列 / 10 秒 ACK | ✅ `internal/queue` + `server.syncEval=false` | — |
| Check Run 回写 | ✅ `internal/check/writer.go` | — |
| 兜底重扫 | ✅ `internal/recheck` | — |
| 审计 / 指标 | ✅ `internal/audit` / `internal/observability` | — |
| 取代码 | ❌ | ★ 新增（tarball / clone） |
| 执行脚本的环境 | ❌ | ★ 新增（容器 / 工具链） |
| 判定逻辑 | ✅ R1~R7（CR 门禁） | ★ 换成"语法校验" |

★ **结论**：形态 A 不用从零写，**在 cr-check 骨架上加一个"取代码 + 跑脚本 + 回写多状态"的判定器**即可；
或者更省事——**直接用形态 B 的 cr-check**（它本来就不需要取代码）。

---

## 10. 相关文档

| 文档 | 讲什么 |
| :--- | :--- |
| [cr-check-mindmap.md](cr-check-mindmap.md) | 本项目结构导览 + R1~R7 判定引擎详解 |
| [README.md](README.md) | cr-check 完整运行手册（本地验证 / 部署 GKE / 配置分层 / 未实现清单） |
| [../citest-simulation/github-webhook-deep-dive.md](../citest-simulation/github-webhook-deep-dive.md) | Webhook 投递原理、签名算法、安全清单、架构 A/B、排障表 |
| [../citest-simulation/pull-report-bot-flow.md](../citest-simulation/pull-report-bot-flow.md) | 企业内部 PR → webhook → 构建 → report 全链路 |
| [../citest-simulation/trigger/README.md](../citest-simulation/trigger/README.md) | 可复用的校验 + report 脚手架（marker 幂等 / 失败不中断） |
| [../.github/workflows/pr-checks.yml](../.github/workflows/pr-checks.yml) | 要被"搬运"的那个 Actions 样例 |
