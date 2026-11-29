下面是这段流程的 SVG 图，后面有逻辑细化和可直接使用的 Mermaid 源码。
- ![flow](./ghes_cloud_build_pr_ci_gate.svg)
图里用灰色表示 GHES 侧，紫色表示 Cloud Build 侧，①–⑤ 对应你原文的步骤编号。

## 逻辑细化

### 1. 问题分析

这条链路是一个"外部 CI 门禁"，职责拆成三层：

| 层 | 角色 | 关键点 |
|---|---|---|
| GHES | 事件源 + 门禁裁判 | 只认 commit status / check run 的名字和状态 |
| Parent build | 编排层，持有写权限 | 占位、读配置、轮询、汇总 |
| Child build | 执行层，只读代码 | 跑 lint、单测、断言，不碰写 token |

拆成 parent 和 child 的核心价值是**权限隔离**：执行用户代码的 child 拿不到回写 GHES 的 token。

### 2. 需要补强的几个点

1. **`ci-tests.yaml` 的读取来源（最重要）**
   - 现在是 `GET ci-tests.yaml @ head SHA`，也就是读 PR 分支上的文件。
   - PR 作者可以在同一个 PR 里改这个文件，删掉检查项，让门禁自己放行。
   - 建议改为从 **base 分支** 读取，或用 CODEOWNERS 加 ruleset 保护该文件。

2. **pending 必须有终态**
   - 先 POST `pending` 占位是对的，但 parent build 超时、被取消或崩溃时，状态会一直停在 pending，PR 被永久卡住。
   - 最后一个 step 用无条件执行（失败也跑）回写 `success` 或 `failure`，并给 build 设置 `timeout`。

3. **新 commit 与并发**
   - `synchronize` 事件会让旧 build 和新 build 同时存在。
   - status 要绑定 head SHA，新 push 时取消同一 PR 的旧 build，避免旧结果误报。

4. **status context 名称要固定**
   - required status checks 按 context 名字匹配，名字变了门禁就失效，且不会报错。

5. **Check Run 与 Commit Status 的权限不同**
   - Check Run 需要 GitHub App 的 installation token。
   - Commit Status 用有 `repo:status` 权限的 token 即可。
   - 凭据建议放 Secret Manager，由 `prepare-credentials` 在运行时取短期 token。

6. **PR 评论**
   - 用固定 marker 找到并更新同一条评论，不要每次新建。
   - 注意单条评论长度上限，报告过长要截断并附 build 日志链接。

7. **fork PR**
   - 外部 fork 的 PR 不应自动拿到凭据，建议用 comment-control 做人工放行（如 `/gcbrun`）。

### 3. Mermaid 源码

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant GHES as GHES
    participant Trig as CB trigger
    participant Parent as Parent build
    participant Child as Child build

    Dev->>GHES: push / 提 PR
    GHES->>Trig: ① webhook + HMAC-SHA256
    Trig->>Parent: ② 创建 parent build
    Parent->>GHES: POST status: pending
    Parent->>GHES: GET ci-tests.yaml
    Parent->>Child: ③ 创建 child build
    loop 轮询 child build API
        Parent->>Child: 查询 step 结果
    end
    Child-->>Parent: lint / 单测 / 断言结果
    Parent->>GHES: ④ 回写 Check Run + Status + 评论
    GHES->>GHES: ⑤ required status checks 判定
    Note over GHES: 全绿可合并，不绿阻断
```

### 4. 注意事项

- 上线前先在测试仓库验证：故意让一个检查失败，确认 PR 确实无法合并。
- 再模拟一次 parent build 超时，确认状态不会停在 pending。
- 如果你想要，我可以接着画**阶段 B（合并后的 CD 流程）**，或者把 parent build 的 step 展开成 `cloudbuild.yaml` 骨架。



先把 parent build 的 `cloudbuild.yaml` 骨架补上，它落实了上一轮提到的几个补强点：从 base 分支读配置、pending 必有终态、固定 status context、更新同一条评论。阶段 B（合并后的 CD）可以下一步再画。

## 问题分析

Cloud Build 的 step 一旦失败，后面的 step 默认不会执行。如果 `run-tests` 直接以非零退出，最后的 `report-result` 就跑不到，PR 会一直停在 pending。

解决思路：

- 中间的 step 一律"吞掉"退出码，把结果写进 `/workspace/result.env`。
- 最后一个 step 读取结果、回写 GHES，再决定整个 build 的退出码。

## parent build 骨架

```yaml
# parent-cloudbuild.yaml
# 内置变量请对照 2nd-gen trigger 实际可用的 substitutions 核对
substitutions:
  _GHES_HOST: ghes.example.com
  _REPO: org/repo                     # owner/repo
  _STATUS_CONTEXT: ci/pr-gate         # 必须和 required status checks 完全一致
  _TOKEN_SECRET: ghes-ci-token
  _CHILD_TIMEOUT_SEC: "1200"

timeout: 1800s                        # parent 整体超时，必须大于 child

options:
  logging: CLOUD_LOGGING_ONLY
  substitution_option: ALLOW_LOOSE

steps:
  # 1. 校验输入
  - id: validate-input
    name: gcr.io/cloud-builders/gcloud
    entrypoint: bash
    args:
      - -c
      - |
        set -euo pipefail
        : "${_PR_NUMBER:?missing}" "${_HEAD_SHA:?missing}" "${_BASE_BRANCH:?missing}"

  # 2. 取短期凭据（写权限只在 parent）
  - id: prepare-credentials
    name: gcr.io/cloud-builders/gcloud
    entrypoint: bash
    args:
      - -c
      - |
        set -euo pipefail
        gcloud secrets versions access latest --secret="${_TOKEN_SECRET}" > /workspace/token
        chmod 600 /workspace/token

  # 3. 先占位 pending
  - id: post-pending
    name: gcr.io/cloud-builders/curl
    entrypoint: bash
    args:
      - -c
      - |
        set -euo pipefail
        curl -sS -X POST \
          -H "Authorization: Bearer $$(cat /workspace/token)" \
          "https://${_GHES_HOST}/api/v3/repos/${_REPO}/statuses/${_HEAD_SHA}" \
          -d '{"state":"pending","context":"${_STATUS_CONTEXT}","description":"CI running","target_url":"https://console.cloud.google.com/cloud-build/builds/${BUILD_ID}?project=${PROJECT_ID}"}'

  # 4. 读检查清单：从 BASE 分支读，防止 PR 作者改配置绕过门禁
  - id: fetch-config
    name: gcr.io/cloud-builders/curl
    entrypoint: bash
    args:
      - -c
      - |
        set +e
        curl -sS -f \
          -H "Authorization: Bearer $$(cat /workspace/token)" \
          -H "Accept: application/vnd.github.raw" \
          "https://${_GHES_HOST}/api/v3/repos/${_REPO}/contents/ci-tests.yaml?ref=${_BASE_BRANCH}" \
          -o /workspace/ci-tests.yaml
        echo "CONFIG_RC=$$?" >> /workspace/result.env
        exit 0

  # 5. 创建 child build 并轮询（不论成败都 exit 0，结果落盘）
  - id: run-tests
    name: gcr.io/cloud-builders/gcloud
    entrypoint: bash
    args:
      - -c
      - |
        set +e
        . /workspace/result.env
        if [ "$$CONFIG_RC" != "0" ]; then
          echo "CHILD_STATE=CONFIG_ERROR" >> /workspace/result.env; exit 0
        fi

        # 根据 ci-tests.yaml 生成 child 的 cloudbuild 配置（自行实现 generate.sh）
        bash scripts/generate-child.sh /workspace/ci-tests.yaml > /workspace/child.yaml

        CHILD_ID=$$(gcloud builds submit --no-source \
          --config=/workspace/child.yaml \
          --substitutions=_HEAD_SHA=${_HEAD_SHA},_REPO=${_REPO} \
          --async --format='value(id)')
        echo "CHILD_ID=$$CHILD_ID" >> /workspace/result.env

        DEADLINE=$$(( $$(date +%s) + ${_CHILD_TIMEOUT_SEC} ))
        while [ $$(date +%s) -lt $$DEADLINE ]; do
          STATE=$$(gcloud builds describe "$$CHILD_ID" --format='value(status)')
          case "$$STATE" in
            SUCCESS|FAILURE|CANCELLED|TIMEOUT|INTERNAL_ERROR) break ;;
          esac
          sleep 10
        done
        echo "CHILD_STATE=$${STATE:-TIMEOUT}" >> /workspace/result.env
        gcloud builds describe "$$CHILD_ID" --format=json > /workspace/child.json
        exit 0

  # 6. 汇总 + 终态回写（必须是最后一步，且是唯一决定退出码的地方）
  - id: report-result
    name: gcr.io/cloud-builders/curl
    entrypoint: bash
    args:
      - -c
      - |
        set +e
        . /workspace/result.env
        TOKEN=$$(cat /workspace/token)
        API="https://${_GHES_HOST}/api/v3/repos/${_REPO}"

        if [ "$$CHILD_STATE" = "SUCCESS" ]; then STATE=success; DESC="All checks passed"
        else STATE=failure; DESC="Checks failed: $$CHILD_STATE"; fi

        # 6.1 生成 markdown 报告（自行实现 render-report.sh，注意截断）
        bash scripts/render-report.sh /workspace/child.json > /workspace/report.md

        # 6.2 更新同一条评论（用 marker 查找），找不到再新建
        MARKER='<!-- ci-pr-gate -->'
        CID=$$(curl -sS -H "Authorization: Bearer $$TOKEN" \
          "$$API/issues/${_PR_NUMBER}/comments?per_page=100" \
          | grep -B1 -F "$$MARKER" | grep -o '"id": *[0-9]*' | head -1 | grep -o '[0-9]*')
        BODY=$$(printf '%s\n%s' "$$MARKER" "$$(cat /workspace/report.md)" | head -c 60000 | python3 -c 'import sys,json;print(json.dumps({"body":sys.stdin.read()}))')
        if [ -n "$$CID" ]; then
          curl -sS -X PATCH -H "Authorization: Bearer $$TOKEN" "$$API/issues/comments/$$CID" -d "$$BODY"
        else
          curl -sS -X POST  -H "Authorization: Bearer $$TOKEN" "$$API/issues/${_PR_NUMBER}/comments" -d "$$BODY"
        fi

        # 6.3 终态 status：门禁真正依赖的就是这一步
        curl -sS -X POST -H "Authorization: Bearer $$TOKEN" \
          "$$API/statuses/${_HEAD_SHA}" \
          -d "{\"state\":\"$$STATE\",\"context\":\"${_STATUS_CONTEXT}\",\"description\":\"$$DESC\"}"

        [ "$$STATE" = "success" ]
```

## 流程图

下面是这份骨架里 step 的执行与失败收敛关系：

```mermaid
graph TD
    A[validate-input] --> B[prepare-credentials]
    B --> C[post-pending]
    C --> D[fetch-config 从 base 读]
    D --> E[run-tests 创建并轮询 child]
    E --> F[report-result]
    F --> G{CHILD_STATE}
    G -->|SUCCESS| H[status success]
    G -->|其他| I[status failure]
```

## 注意事项

- **前三步失败的兜底**：`validate-input`、`prepare-credentials`、`post-pending` 用的是 `set -e`，它们失败时 `report-result` 不会执行。因为此时通常还没有 pending，PR 缺少 required check 会显示 "Expected"，本身就合不进去，风险可接受。如果想更严格，可以给 `report-result` 加 `waitFor` 并对前序 step 做容错。
- **child 的权限**：child build 的服务账号只给 clone 只读和工具下载的权限，不要授予 Secret Manager 访问和 GHES 写权限，这是拆分两层的意义所在。
- **取消旧 build**：在 `run-tests` 之前可以加一步，用 `gcloud builds list --filter` 找到同一 PR 的旧 parent build 并 `cancel`。注意旧 build 被取消时也不会执行 `report-result`，这没问题，因为新 SHA 会有自己的 status。
- **YAML 转义**：Cloud Build 里 shell 变量必须写成 `$$VAR`，单个 `$` 会被当作 substitution，这是最常见的坑。
- **部署前验证**：先用 `gcloud builds submit --config parent-cloudbuild.yaml --no-source --substitutions=...` 在测试仓库手动跑一遍，再接到 trigger 上。

需要的话，我下一步可以展开 `generate-child.sh` 和 child 的 `cloudbuild.yaml`（helm lint、python 单测、bash 断言分组），或者画阶段 B 的 CD 流程图。