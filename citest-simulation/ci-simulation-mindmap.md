# ci-simulation · 用 Cloud Build 给 PR 加 CI 门禁 · Mind Map

> 结构与命名对齐 [gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)；
> 总索引见 [go-mindmap.md](../go-mindmap.md)。

> **一句话结论**
> ★ 这是**一整套可运行的演示**：GitHub 提 PR → Cloud Build 自动跑检查 → PR 上出现一条 Check →
> 设成 required 之后，红了就合不进去。
> 最重要的设计只有一句：**本地和 CI 跑的是同一条命令**。

---

## 目录结构

```
ci-simulation/
├── Makefile                        统一入口：本地和 CI 跑同一条命令
├── ci-test.yaml                    Cloud Build build config（trigger 指向它）
├── charts/ci-demo/                 最小 Helm chart（helm lint / template）
├── cluster/cluster-spec.json       集群规格（onboarding 测试用）
├── scripts/
│   ├── utils/                      幂等装 helm、生成 foundation-apps.json + 单测
│   ├── 01-aoa-onboarding/          bash 断言组
│   └── 02-cluster-onboarding/       集群规格校验单测
├── trigger/                        可落地模板：PR 校验 + 自动回填 report
│   ├── cloudbuild.yaml             6 个 step：装依赖 → 4 个校验 → report
│   ├── trigger-github-pr.yaml      2nd gen GitHub App trigger
│   ├── trigger-webhook.yaml        Webhook trigger（自建中转）
│   └── scripts/                    ci_step.sh / ci_result.py / render_report.py
└── *.md                            8 篇概念与落地文档
```

---

## 知识点 MindMap

```mermaid
mindmap
  root((ci-simulation\nPR门禁))
    基础概念
      cloud_build_trigger_guide
        trigger能做什么
        2nd_gen与旧版
      github_webhook_deep_dive
        投递与重试
        hooks到CloudBuild
      parent_child_builds
        拆分依据
        适用场景
      github_bot_principles
        Bot与GitHub_App
        背后原理
      pull_report_bot_flow
        PR到report全链路
      openshift_ci_prow
        GitHub_App剖解
        GHES门禁
    企业版落地
      ci_simulation_enterprise
        四层事实澄清
        Actions开关_runner_权限
        路线A自研App
      ci_simulation_enterprise_cloud_build
        六个Gate
        W1_W9分解
        一条build对多条check
        硬门禁下发
        兜底收场
        增量语义
        不可信输入
        灰度与回滚
    可跑样例
      本地与CI同命令
      四个容器坑
        只共享workspace
        镜像太干净
        curl只在下载时
        工具目录分平台
      Helm最小chart
      report回填
        ci_step包装器
        结果JSON
        markdown渲染
        幂等贴回
```

---

## 主要知识领域详解

### 1. 概念层（8 篇 md）

| 文档 | 回答什么问题 |
|---|---|
| `cloud-build-trigger-guide.md` | Cloud Build Trigger 到底能做什么（PR / push / webhook 三种） |
| `github-webhook-deep-dive.md` | 投递原理 + 仓库 hooks → Cloud Build 的真实链路 |
| `cloud-build-parent-child-builds.md` | Parent / Child Build 是什么、你们的场景要不要拆 |
| `github-bot-principles.md` | Bot 与 GitHub App 到底是什么、怎么加、背后原理 |
| `pull-report-bot-flow.md` | 企业内部 pull-report-bot 全链路：PR → webhook → Cloud Build → report |
| `openshift-ci-prow-enterprise.md` | GitHub App 剖解 + GHES 上的 PR 门禁 |
| `ci-simulation-enterprise.md` | 事实澄清：四条 check 分别依赖 Actions 的哪一层；路线 A/B/C |
| `ci-simulation-enterprise-cloud-build.md` | GHE × Cloud Build 打通"PR → Check → 硬门禁"的完整施工图 |

### 2. ★ 实测踩过的 4 个坑（不照做，Cloud Build 上必挂）

| # | 坑 | 现象 | 本仓库的解法 |
| :-- | :-- | :-- | :-- |
| 1 | **step 之间只有 `/workspace` 共享** | step1 装的 `make`，step2 里 `command not found` | 工具装进 `.tools`，每个 step 显式把 `.tools/bin` 放进 `PATH` |
| 2 | **builder 镜像太干净** | `ubuntu:22.04` 里 make / curl / python3 一个都没有 | 改用 `python:3.11`（full），自带 make/curl/python3/git/tar |
| 3 | **curl 只在下载时需要** | 后续 step 因"没有 curl"直接失败 | 安装脚本只在真的要下载 helm 时才检查 curl |
| 4 | **本地与 CI 抢同一个工具目录** | 本地 mac 的 helm 被当 linux 版执行 → exec format error | 工具目录按平台分：`.tools/<os>-<arch>/bin`；CI 用 `TOOLS_BIN_DIR` 固定 |

### 3. ★ 建 trigger 的三个坑

1. `--comment-control` **默认 `COMMENTS_ENABLED`**——不显式写 `COMMENTS_DISABLED`，PR 开了也不会跑，必须有人敲 `/gcbrun`。
2. `--build-config` 的路径**相对仓库根目录**（`ci-simulation/ci-test.yaml`）。
3. trigger 建好之后，**已经开着的 PR 不会自动补跑**——要再 push 一个 commit。

### 4. 企业版（GHES）施工图

- **先分清 GHE 两种形态**：GitHub Enterprise Cloud（github.com）vs Enterprise Server（自托管，API base 要加 `/api/v3`）。
- **6 个 Gate**：从"已经打通"翻译成 6 个可验证事实，再逐个建 Gate。
- **W1~W9 工作分解**：CI 配置层 → 一条 build vs 多条 check → 硬门禁 → 兜底 → 增量语义 → 安全 → 观测 → 清账 → 灰度。
- **兜底最容易被漏**：临时停掉 trigger 再提 PR，不能无限等待——巡检要在 N 分钟内告警或补写失败 check。

### 5. trigger/ —— report 回填闭环

同一个 trigger 里加一层"加工"：每个 step 的结果收集成结构化数据 → 渲染成 markdown report →
**幂等地**贴回 PR → report 里附 Cloud Build 控制台链接。核心是 `scripts/ci_step.sh` 这个统一包装器。

---

## 结论

1. **"本地和 CI 跑同一条命令"**（Makefile 作为解耦层）是这个样例最值钱的设计。
2. **Cloud Build 的行为必须照着容器模型理解**：每个 step 一个全新容器，只共享 `/workspace`。
3. **门禁真正的难点不在"跑起来"，而在"跑挂了怎么收场"**（兜底 check / 巡检告警）。
4. **"一条 build = 一条 check"** 是默认形态；要三条 check 就得拆 trigger 或改回写层。

---

## 关联文档

- 上级：[go-mindmap.md](../go-mindmap.md)
- 同链路的另一个执行器：[demo/demo-mindmap.md](../demo/demo-mindmap.md)
- 自研实现：[cr-check/cr-check-mindmap.md](../cr-check/cr-check-mindmap.md)
- 上游知识：[knowledge/gcp/gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)（`gcp-cloud-build/` 目录）
