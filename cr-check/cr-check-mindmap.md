# cr-check · 自研 GitHub App（CR 变更单门禁）· Mind Map

> 结构与命名对齐 [gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)；
> 总索引见 [go-mindmap.md](../go-mindmap.md)。
>
> **切换方案**（Actions → Webhook）：[actions-to-webhook-migration.md](actions-to-webhook-migration.md)

> **需求（一句话）**
> 部署到 **PRD 环境** 的每一个 PR，必须携带一个**变更单（CR）编号**；
> 该 CR 必须在内部 CR 平台上处于**可执行（Implement / Approved）**状态；
> 且合并必须落在 **Maintenance Window（维护窗口）**内。
> 不满足 → **PR 合不了**。

> **一句话结论**
> ★ 这是一个**"Webhook → 判定 → 回写 Check Run"**的三段式服务：
> 判定逻辑（R1~R7）与策略数据（`policy.yaml`）严格分层，**一切不确定都 fail-closed**。

---

## 目录结构

```
cr-check/
├── cmd/server/main.go       程序入口 + 依赖组装 + 优雅关闭
├── internal/
│   ├── webhook/             接收 + HMAC 验签 + 幂等 + 事件解析
│   ├── rules/               判定引擎 engine.go / extract.go / window.go
│   ├── crplatform/          CR 平台客户端（接口 + HTTP 实现 + Mock 实现）
│   ├── check/               Check Run 写入器（GitHub / 日志两种 writer）
│   ├── queue/               幂等存储 + 异步队列（worker pool）
│   ├── recheck/             定时重扫（兜底：漏掉的 PR 补判）
│   ├── audit/               审计留痕 sink
│   ├── gh/                  GitHub App client 工厂（按 installation_id 缓存）
│   ├── config/              policy.yaml 加载与默认值
│   └── observability/       Prometheus 指标
├── config/policy.yaml       策略数据（阈值 / 名单 / 映射 / 窗口）
├── deploy/                  Kustomize：deployment.yaml + ingress.yaml
├── testdata/pr-event.json   真实 webhook 样例
└── scripts/send-test-event.sh
```

---

## 知识点 MindMap

```mermaid
mindmap
  root((cr-check\nCR门禁))
    入口与组装
      cmd_server
        依赖组装段
        模式选择mock与real
        优雅关闭
    判定引擎
      R1
        解析CR号
        label载体
        正文Change-Request
      R1a
        CR号唯一
      R2
        CR存在
      R3
        状态可执行
      R4
        审批充分
      R5
        目标环境匹配
      R6
        维护窗口
      R7
        分支与环境口径
      原则
        fail_closed
        未知状态即不通过
    策略配置
      policy_yaml
        分层原则
        checkName逐字符一致
        IANA时区名
        allowedExecutableStatuses
        statusAliases
        minApprovals
        审批人白名单
        CR号三载体
    基础设施
      webhook
        HMAC验签
        delivery幂等
        事件解析
      crplatform
        接口定义
        HTTP实现
        Mock实现
      check
        GitHub_CheckRun
        日志writer
      queue
        幂等存储
        异步worker
      recheck
        定时重扫
        兜底补判
      audit
        判定留痕
      gh
        client工厂
        installation缓存
      observability
        Prometheus指标
    交付
      Dockerfile
        多阶段构建
      deploy
        kustomize
        deployment
        ingress
      Makefile
        run_test_vet
```

---

## 主要知识领域详解

### 1. 判定引擎（R1~R7）

| 规则 | 检查什么 | 关键结论 |
|---|---|---|
| R1 | 从 PR 里解析出 CR 号 | 三个载体：label `cr/<id>`、正文 `Change-Request:` 标记、标题前缀 |
| R1a | CR 号唯一 | 多个来源解析出不同号 → 判不通过 |
| R2 | CR 在平台存在 | 不存在 → 不通过 |
| R3 | CR 状态可执行 | 白名单 `allowedExecutableStatuses: [approved, implement]`；**其余一律不通过** |
| R4 | 审批充分 | `minApprovals` + `forbidSelfApproval` + 审批人白名单 |
| R5 | 目标环境匹配 | CR 的 targetEnv 必须与分支映射出的环境一致（prd/prod/dev 口径） |
| R6 | 维护窗口 | 按 **IANA 时区名** 判断，支持跨零点；窗口外 → 不通过 |
| R7 | 分支/环境口径 | 只有 `managedBranches` 里的分支才需要 CR Check |

> ★ **fail-closed 是整个服务的默认姿态**：平台新增一个状态但没同步 `statusAliases`，
> 结果是"判为 unknown = 不通过"——这是**安全**的失败方向。

### 2. 策略与逻辑分层（`config/policy.yaml`）

- **规则数据（阈值 / 名单 / 映射表 / 窗口）→ YAML**：改这里走 PR + Argo CD sync，**分钟级生效**。
- **判定逻辑（怎么算"审批充分"）→ Go 代码**：改这里要 CI + 发版。
- ★ 把逻辑写死在 YAML 里 → 复杂规则没法表达；把阈值写死在代码里 → 改一个数要发版。
- ★ `checkName: cr/prod-validation` 必须与 GitHub 分支保护里 required status check 的名字**逐字符一致**（含斜杠）。

### 3. 配套基础设施

- **webhook**：HMAC 验签 + `delivery_id` 幂等 + 事件解析（`pull_requestEvent`）。
- **crplatform**：**接口定义在使用者侧**，提供 HTTP 实现与 Mock 实现两种——mock 模式让本地无需平台即可跑通全链路。
- **check**：两种 writer——真实写 GitHub Check Run，或只打日志（本地 mock 模式）。
- **queue**：幂等存储 + 异步 worker；**recheck**：定时重扫，兜底"webhook 丢了"的 PR。
- **audit**：每次判定落一条审计记录（repo / pr / sha / cr / conclusion / failed_rules / system_error）。
- **gh**：client 工厂，按 `installation_id` 缓存，避免每次请求都新建。

### 4. 本地怎么跑

```bash
make run          # = go run ./cmd/server -config config/policy.yaml -mode mock -addr :8081 -sync-eval
./scripts/send-test-event.sh
```

★ 调试神器：`-now "2025-01-06T03:00:00+08:00"` **固定"当前时间"**，
不用改代码就能复现维护窗口相关的 case。

---

## 结论

1. **"一条 build = 一条 check" vs "一条 PR = 多条 check"** 是门禁设计的第一道选择题。
2. **判定引擎必须可解释**：每条规则都产出 `{id, passed, message}`，失败时能直接告诉 PR 作者"哪条没过、为什么"。
3. **不确定 = 不通过**（fail-closed）在合规类门禁里永远是正确默认值。
4. **策略进配置、逻辑进代码**是所有生产门禁都适用的分层套路。

---

## 关联文档

- 上级：[go-mindmap.md](../go-mindmap.md)
- 教学配套：[base/base-mindmap.md](../base/base-mindmap.md)（本项目是 base/ 全部例子的来源）
- CI 侧：[ci-simulation/ci-simulation-mindmap.md](../ci-simulation/ci-simulation-mindmap.md) · [demo/demo-mindmap.md](../demo/demo-mindmap.md)
- 上游知识：[knowledge/gcp/gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)
