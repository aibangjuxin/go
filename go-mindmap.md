# Go 知识体系 · Mind Map

> **本文档结构与命名完全对齐** [knowledge/gcp/gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)：
> 一句话结论 → 文档体系分析 → Mermaid MindMap → 主要领域详解 → 阅读路线 → 结论 → 关联文档。
> 它是 `go/` 仓库的**总索引**，每个子目录另有一篇自己的 Mind Map。

本文档覆盖 `go/` 下的 **7 个子目录 / 54 篇 md / 31 个 Go 源文件**——
一个"从 Go 语言学到自研 GitHub App"的完整闭环仓库。

> **一句话结论**
> ★ 这个仓库本质在回答两个问题：**Go 这门语言怎么写工程代码**（`base/` + `daydayup/`），
> 以及**怎么用 Go 把一条"PR → Check → 硬门禁"的链路真正做出来**（`cr-check/` + `ci-simulation/` + `demo/`）。
> 前者是地基，后者是实战；两者共用同一个真实项目 `cr-check` 作为教具。

---

## 命名习惯（本文档体系的约定）

| 位置 | 命名规则 | 实例 |
|---|---|---|
| 仓库总索引 | `<repo>-mindmap.md`，放在仓库根 | `go-mindmap.md` · 参考 `gcp-mindmap.md` |
| 子目录 Mind Map | `<目录名>-mindmap.md`，**放在该目录内部** | `base/base-mindmap.md` · `mtls/mtls-mindmap.md` |
| 目录名风格 | kebab-case（代码目录保持原样） | `ci-simulation/` · `api_name/` → `api-name-mindmap.md` |
| 编号文档 | `NN-topic.md`，两位数字前缀保证排序 | `base/01-struct.md` · `daydayup/md/03-if-for.md` |
| 教程类文档 | `NN-topic.md`（大写单词） | `base/13-testing.md` |
| 正文结构 | 六段式：结论 → 体系 → MindMap → 详解 → 路线 → 结论/关联 | 所有 `*-mindmap.md` 一致 |
| 互相引用 | 用**相对路径**链接同级 Mind Map | `[base/base-mindmap.md](base/base-mindmap.md)` |

> ★ 约定：**目录名 = 文件名前缀**。这样在 Rex / GitHub 里搜 `mindmap` 就能列出全部子域，
> 不会出现"文档名和目录对不上"的情况。

---

## 目录结构

```
go/
├── base/                    Go 核心概念速查（19 篇 + practice/ + testing/）
├── daydayup/                每天 10 分钟的动手练习（d01~d04 + md/）
├── cr-check/                自研 GitHub App：CR 变更单门禁（Go 实现）
├── ci-simulation/           用 Cloud Build 给 PR 加 CI 门禁（可跑样例）
├── demo/                    PR Checks 演示（GitHub Actions 执行器）
├── tools/                   kitty-draw：在 Rex 窗格画图
├── api_name/                IP 名单 + 校验脚本
├── .github/workflows/       pr-checks.yml · validate-ip-list.yml
└── go-mindmap.md            ← 本文档
```

---

## 文档体系分析

按"**在学什么 / 在做什么**"重组，可得五个板块：

1. **语言地基** — `base/`（概念速查 + 工程实践）
2. **刻意练习** — `daydayup/`（每天 10 行代码 + 测试）
3. **真实项目** — `cr-check/`（GitHub App 后端服务）
4. **CI 门禁链路** — `ci-simulation/` `demo/`（PR → Check → required）
5. **周边工具与配置** — `tools/` `api_name/` `.github/`

---

## 知识点 MindMap

```mermaid
mindmap
  root((Go\n知识体系))
    语言地基
      base
        类型系统
          Struct与零值
          Method与接收者
          Interface隐式实现
          构造函数与DI
          Factory与单例
        运行时
          Context生命周期
          Goroutine与Channel
          sync与race
          defer_panic_recover
        工程化
          net_http与优雅关闭
          json与模型解耦
          testing表驱动
          slog结构化日志
          go.mod与构建
        practice
          本地调试
          配置与部署
          工具链
    刻意练习
      daydayup
        Day1基础语法
        Day2变量与零值
        Day3if_for
        Day4函数与返回值
        go.mod专题
        脚手架newday
    真实项目
      cr-check
        入口与组装
          cmd_server
          main依赖组装
        判定引擎
          R1解析CR号
          R2_R6状态与审批
          R7维护窗口
          fail_closed
        基础设施
          webhook验签幂等
          crplatform客户端
          check写入
          queue异步
          recheck定时重扫
          audit审计
          gh客户端工厂
          observability指标
        配置与部署
          policy_yaml分层
          Dockerfile
          kustomize
    CI门禁链路
      ci-simulation
        CloudBuild触发
          trigger_guide
          webhook深潜
          parent_child_builds
        企业版落地
          GHE两种形态
          W1_W9工作分解
          门禁下发
          不可信输入
        可跑样例
          Makefile同一条命令
          四步容器坑
          Helm最小chart
          report回填
      demo
        GitHubActions执行器
        三条Check
        增量检查
        分支保护ruleset
    周边工具
      tools
        kitty_draw
          图形协议
          消音词卡
          rex分屏
      api_name
        IP名单
        校验工作流
```

---

## 主要知识领域详解

### 1. 语言地基（base/）

| 子项 | 核心问题 | 关键结论 |
|---|---|---|
| `base/01~06` | Go 的"面向对象"怎么表达？ | **没有继承**；组合 + 接口。接口定义在**使用者**一侧，`NewXxx()` 返回指针、可能失败就返回 `(T, error)` |
| `base/07~09` | 并发怎么写对？ | `ctx` 永远是第一个参数；channel 负责"传数据"、mutex 负责"共享状态"；`go test -race` 是底线 |
| `base/10~15` | 错误与资源怎么管？ | 返回 error 不抛异常；`errors.Is/As` 判类型；`defer` 求值在声明处；`recover` 只在 defer 里有效 |
| `base/16~18` | 工程化怎么做？ | json tag 做模型解耦；`time` 用 **IANA 时区名**而不是 UTC 偏移；`slog` 出结构化日志，审计日志单独 sink |
| `base/practice/` | 每天怎么干活？ | Air 热重载、Delve 断点、`gotestsum`、`golangci-lint`；配置分层（YAML 放策略，env 放环境相关） |

### 2. 刻意练习（daydayup/）

- **`base/` 告诉你"Go 长这样"，`daydayup/` 逼你"自己写一遍"** —— 文档与代码目录一一对应（`dNN/` ↔ `md/NN-xxx.md`）。
- 每天 10 分钟：`make new slices` 一键生成下一天的骨架（代码 + 文档 + 自动更新索引）。
- 已完成 4 天：基础语法 → 变量与零值 → if/for → 函数与返回值；另有 `md/04-go-mod.md` 专题（依赖身份证、MVS、`GOPRIVATE`、`replace`）。

### 3. 真实项目（cr-check/）

需求一句话：**部署到 PRD 的每个 PR 必须带 CR 变更单号，且该 CR 处于可执行状态、合并落在维护窗口内，否则合不了。**

- **判定引擎 `internal/rules/`**：R1 解析 CR 号（label / 正文 `Change-Request:`）→ R1a 唯一性 → R2 存在 → R3 状态可执行 → R4 审批充分 → R5 目标环境匹配 → R6 维护窗口 → R7 分支/环境口径。
- **fail-closed 是硬要求**：未知状态一律判不通过（`allowedExecutableStatuses` 白名单 + `statusAliases` 映射）。
- **策略与逻辑分层**（`config/policy.yaml` 顶部就写明了）：阈值/名单/窗口 → YAML（走 PR + Argo CD，分钟级生效）；判定逻辑 → Go 代码（CI + 发版）。
- **配套基础设施**：webhook 验签 + 幂等、CR 平台客户端（HTTP/Mock）、Check Run 写入器、异步队列、定时重扫、审计留痕、GitHub App client 工厂、Prometheus 指标。

### 4. CI 门禁链路（ci-simulation/ + demo/）

- **两个执行器，一条链路**：GitHub Actions（`demo/`，每个 job 一条 Check，零依赖）与 Cloud Build（`ci-simulation/`，一次 build 一条 Check）。
- **Cloud Build 四个实测坑**：step 之间只共享 `/workspace`；builder 镜像太干净；curl 只在下载时需要；本地与 CI 抢同一个工具目录（要按 `.tools/<os>-<arch>/bin` 分平台）。
- **企业版（GHES）落地**：`ci-simulation-enterprise-cloud-build.md` 给出 **6 个 Gate + W1~W9 工作分解**，覆盖"一条 build 一条 check vs 三条 check"、硬门禁下发、兜底收场、增量语义、不可信输入安全。
- **`trigger/`**：在同一个 trigger 里加一层"加工"——收集每个 step 结果 → 结构化 JSON → 渲染 markdown report → 幂等贴回 PR，并附 Cloud Build 控制台链接。

### 5. 周边工具（tools/ + api_name/ + .github/）

- **`tools/kitty-draw/`**：用 Kitty 图形协议把 PNG 直接画进 Rex 窗格；`word-card.sh` 生成"已消音"词卡（**原词不进命令行、不进对话**），`rex-draw.sh` 在右侧开分屏并原地等待。
- **`api_name/`**：IP 名单（CIDR 列表）+ `ip_validator.py` + `.github/workflows/validate-ip-list.yml` 自动校验。

---

## 三条阅读路线

```
路线 A · 零基础入门（3~5 天）
  base/00-index.md → base/01-struct.md → base/03-interface.md
  → daydayup/md/01-go-basics.md → daydayup/md/03-if-for.md

路线 B · 读懂 cr-check（半天）
  cr-check/README.md（0. 30 秒跑起来）
  → cr-check/internal/rules/engine.go（R1~R7）
  → base/07-context.md → base/10-error.md → base/11-http.md

路线 C · 搞懂 PR 门禁（半天）
  demo/pr-check-actions/README.md（门禁本身）
  → ci-simulation/README.md（Cloud Build 执行器）
  → ci-simulation/trigger/README.md（report 回填闭环）
  → ci-simulation/ci-simulation-enterprise-cloud-build.md（GHES 落地）
```

---

## 结论

1. **`base/` 是"字典"，`daydayup/` 是"健身房"，`cr-check/` 是"战场"** —— 三者共用同一个真实项目，所以笔记不会过期。
2. **仓库里最值钱的是"踩坑记录"而不是语法**：Cloud Build 四个坑、fail-closed、维护窗口跨零点、`nil` 接口陷阱，都是踩过一次就记住的东西。
3. **"本地和 CI 跑同一条命令"** 是 `ci-simulation/` 最重要的设计（Makefile 作为解耦层），评审结果与 Check 结果必须一致。
4. **策略与逻辑必须分层**：YAML 管数据（分钟级生效）、Go 管逻辑（发版生效），这是所有生产配置都适用的套路。

---

## 关联文档

- 子域：[base/base-mindmap.md](base/base-mindmap.md) · [cr-check/cr-check-mindmap.md](cr-check/cr-check-mindmap.md) ·
  [ci-simulation/ci-simulation-mindmap.md](ci-simulation/ci-simulation-mindmap.md) ·
  [daydayup/daydayup-mindmap.md](daydayup/daydayup-mindmap.md) · [demo/demo-mindmap.md](demo/demo-mindmap.md) ·
  [tools/tools-mindmap.md](tools/tools-mindmap.md) · [api_name/api-name-mindmap.md](api_name/api-name-mindmap.md)
- 参考：[knowledge/gcp/gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)（命名与结构的样板来源）
- 上级：`knowledge/` 知识库见 [knowledge-mindmap.md](file:///Users/lex/git/knowledge/knowledge-mindmap.md)
