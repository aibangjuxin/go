# demo · PR Checks 演示（不接 Cloud Build）· Mind Map

> 结构与命名对齐 [gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)；
> 总索引见 [go-mindmap.md](../go-mindmap.md)。

> **一句话结论**
> ★ 这个目录演示的是**"PR 门禁这件事本身"**，而不是 Cloud Build：
> PR 开了 → Actions 自动跑 → 每个 job 在 PR 的 Checks 标签下变成一条记录 →
> 设成 required status check → 不绿就不让合并。

---

## 目录结构

```
demo/pr-check-actions/
├── README.md
├── yaml-samples/                    被校验的示例清单
│   ├── k8s-deployment.yaml
│   ├── helm-values.yaml
│   └── github-workflow.yml
├── branch-protection-main.json       分支保护配置
├── branch-protection-main.restore.json
├── branch-protection-main.restore-legacy.json
└── ruleset-ip_verify.json           ruleset 示例

.github/workflows/pr-checks.yml      三个 job = PR 上的三条 Check
```

---

## 知识点 MindMap

```mermaid
mindmap
  root((demo\nPR门禁))
    两种执行器
      GitHub_Actions
        原生触发
        托管runner
        每个job一条check
      Cloud_Build
        trigger触发
        临时VM
        一次build一条check
    三条Check
      YAML语法校验
        ruby标准库
        增量
      Shell_Python校验
        bash_n
        py_compile
      清单结构自检
        apiVersion_kind_name
    设计要点
      零第三方依赖
      增量检查
      故意搞红验证
    分支保护
      classic
        required_contexts
      ruleset
        ruleset_json
      配置备份
        restore_json
        restore_legacy
```

---

## 主要知识领域详解

### 1. 两个执行器，一条链路

| | GitHub Actions（本目录） | Cloud Build（`ci-simulation/`） |
| :--- | :--- | :--- |
| 谁来触发 | Actions（GitHub 原生） | Cloud Build trigger（pull_request 事件） |
| 在哪跑 | GitHub 托管 runner | GCP 的临时 VM |
| **PR 上产生几条 Check** | **每个 job 一条**（这里 3 条） | **一次 build 一条** |
| 失败怎么变红 | job 退出码非 0 | build 状态 FAILURE |
| 要不要连 GCP | **不要** | 要（装 GitHub App + 建 trigger） |

★ 在 PR 页面上，两者产生的东西**长得一模一样**（都是一条 Check）——
所以**换执行器不换门禁模型**，这是本目录存在的意义。

### 2. 三个 job 分别干什么

| Job | Check 名字 | 检查什么 | 用到什么工具 |
| :--- | :--- | :--- | :--- |
| ① | YAML 语法校验 | **本次改动里**的 `*.yml` / `*.yaml` 能否被解析 | ruby 标准库（runner 自带） |
| ② | Shell / Python 语法校验 | `bash -n` 检 shell、`py_compile` 检 python | bash / python3（runner 自带） |
| ③ | 示例清单结构自检 | 示例 K8s 清单有没有 apiVersion / kind / metadata.name | ruby 标准库 |

★ **全程零第三方依赖**：不装 marketplace action、不起容器、不连 GCP、不下载任何东西。
需要装东西的场景（要 helm、要 python 依赖）才用 Cloud Build 那种"自己装依赖"的执行器。

### 3. 为什么是"增量检查"

只检查**本次 PR 改动的文件**，不去翻历史文件的旧账。
原因很实在：本仓库 `base/git.sh` 里就有一个**真实的 bash 语法错误**——
全量检查会永远红着，增量检查才能让"这次改动"负责。

### 4. 分支保护与 ruleset

- **classic**（`branch-protection-main.json`）：`required_status_checks.contexts` 列出 check 名字。
- **ruleset**（`ruleset-ip_verify.json`）：新一代规则集，粒度更细、可按 workflow 绑定。
- 仓库里同时保留 `restore.json` 与 `restore-legacy.json`——**改门禁前先备份，回滚靠它**。

---

## 结论

1. **门禁模型与执行器解耦**：先用 Actions 把"PR → Check → required"跑通，再换执行器。
2. **增量 + 零依赖**是最容易落地的组合：不装东西、不连 GCP、评审人本地也能复现。
3. **改分支保护前一定先存 restore 文件**——这是唯一能在几分钟内回滚的手段。

---

## 关联文档

- 上级：[go-mindmap.md](../go-mindmap.md)
- 另一个执行器：[ci-simulation/ci-simulation-mindmap.md](../ci-simulation/ci-simulation-mindmap.md)
- 自研门禁：[cr-check/cr-check-mindmap.md](../cr-check/cr-check-mindmap.md)
- 样板来源：[knowledge/gcp/gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)
