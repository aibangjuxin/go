# base · Go 核心概念速查 · Mind Map

> 结构与命名对齐 [gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)；
> 总索引见 [go-mindmap.md](../go-mindmap.md)。

本目录是 `go/` 的**语言地基**：19 篇核心概念 + 4 篇工程实践，
**所有例子都来自真实项目 `cr-check/`**，所以每读一个概念都能立刻打开对应文件对照看。

> **一句话结论**
> ★ Go 的工程骨架 = **类型系统（struct/method/interface）+ 显式装配（constructor/DI/factory）**
> `+ 运行时原语（context/goroutine/sync）` + **返回 error 而不是抛异常**。

---

## 文档体系分析

| # | 文档 | 主题 | 在 `cr-check/` 里的对应物 |
|---|---|---|---|
| 00 | [00-index.md](00-index.md) | 学习地图 · 项目结构 · Go vs Java | — |
| 01 | [01-struct.md](01-struct.md) | Struct / 零值 / tag | `crplatform.ChangeRequest` |
| 02 | [02-method.md](02-method.md) | 值接收者 vs 指针接收者 · 方法集 | `(e *Engine) Evaluate()` |
| 03 | [03-interface.md](03-interface.md) | 隐式实现 · 窄接口 · 类型断言 | `crplatform.Client`、`queue.Store` |
| 04 | [04-constructor.md](04-constructor.md) | `NewXxx()` 三种职责 | `NewHTTPClient`、`NewEngine` |
| 05 | [05-dependency-injection.md](05-dependency-injection.md) | 无框架的手动 DI | `main.go` 依赖组装段 |
| 06 | [06-factory.md](06-factory.md) | 选择型工厂 vs 带缓存工厂 | `gh.Factory` |
| 07 | [07-context.md](07-context.md) | 取消 / 超时 / 传值 | `ctx` 穿透 handler → HTTP |
| 08 | [08-goroutine-channel.md](08-goroutine-channel.md) | worker pool · select | `queue.Start` |
| 09 | [09-sync.md](09-sync.md) | Mutex / WaitGroup / atomic / race | `Usage.Claim` |
| 10 | [10-error.md](10-error.md) | 包装 · `errors.Is/As` · fail-closed | `(nil,nil)` vs `(nil,err)` |
| 11 | [11-http.md](11-http.md) | 路由 · 中间件 · 超时 · 优雅关闭 | `mux.Handle`、`srv.Shutdown` |
| 12 | [12-json.md](12-json.md) | tag · omitempty · 模型解耦 | `pullRequestEvent` |
| 13 | [13-testing.md](13-testing.md) | 表驱动 · httptest · fake | `rules_test.go` |
| 14 | [14-time.md](14-time.md) | Duration · 时区 · 维护窗口 | `rules.Window.Contains` |
| 15 | [15-defer-panic-recover.md](15-defer-panic-recover.md) | 资源释放 · 崩溃处理 | `defer resp.Body.Close()` |
| 16 | [16-slice-map-stdlib.md](16-slice-map-stdlib.md) | Slice/Map 与常用库 | `strings.Builder` |
| 17 | [17-modules-build.md](17-modules-build.md) | go.mod · Makefile · Dockerfile | `go.mod`、`Makefile` |
| 18 | [18-logging-slog.md](18-logging-slog.md) | 结构化日志 · 审计日志 | `audit.Sink.Record` |
| — | [newclient.md](newclient.md) | 构造函数模式通用介绍 | — |
| — | [practice/](practice/README.md) | 本地调试 / 配置部署 / 工具链 | — |
| — | [testing/](testing/hello.md) | 独立小模块练手 | — |

---

## 知识点 MindMap

```mermaid
mindmap
  root((base\nGo核心概念))
    类型系统
      struct
        零值可用
        tag与模型解耦
        含Mutex必须用指针
      method
        值接收者vs指针
        方法集决定接口
        与包级函数互换
      interface
        隐式实现
        定义在使用者侧
        窄接口原则
        nil接口陷阱
    工程惯例
      constructor
        NewXxx三职责
        返回指针
        失败返回error
      dependency_injection
        字段声明为接口
        构造函数传依赖
        main依赖组装
      factory
        选择型工厂
        带缓存工厂
        与单例的区别
    运行时
      context
        黄金法则
        取消与超时
        传值而非传配置
      goroutine_channel
        worker_pool
        select多路
        非阻塞投递
      sync
        Mutex_RWMutex
        WaitGroup
        atomic
        race_detector
      defer_panic_recover
        求值时机
        资源释放
        recover边界
    错误与IO
      error
        包装与哨兵
        errors_Is_As
        fail_closed
      net_http
        路由与中间件
        超时控制
        优雅关闭
        探针
      encoding_json
        tag与omitempty
        外部模型与内部模型分离
    工程化
      testing
        表驱动
        httptest
        fake
        可注入时间
      time
        Duration
        IANA时区名
        维护窗口跨零点
        Ticker
      stdlib
        strings_Builder
        regexp
      modules_build
        go_mod语义化版本
        MVS
        Makefile
        多阶段Dockerfile
      logging_slog
        级别与结构化
        审计日志独立sink
    practice
      本地调试
        Air热重载
        Delve断点
        mock复现
      配置与部署
        YAML还是env
        GKE部署
        不可写死项
      工具链
        gotestsum
        golangci_lint
```

---

## 主要知识领域详解

### 1. 类型系统：三篇地基

- **Struct**：Go 的零值永远可用（不用构造也能用）；**tag 最常见的用途是 JSON**；
  外部原始格式（`platformResponse`）与内部规范格式（`ChangeRequest`）**分开放**——这是本目录最值得抄的模型解耦思路。
  坑：结构体含 `sync.Mutex` 必须用指针；结构体赋值是**浅拷贝**。
- **Method**：值接收者 vs 指针接收者，决定**方法集**，进而决定"能不能赋给接口"；
  只读用值接收者，有状态用指针接收者；`_` 是"忽略返回值"不是占位。
- **Interface**：隐式实现（不需要 `implements`）；**接口定义在使用者一侧**；一个接口只描述**一种角色**；
  大坑：`nil` 接口 ≠ "装着 nil 指针的接口"。

### 2. 工程惯例：Go 没有框架，所以要自己搭骨架

- **Constructor**：`NewXxx()` 承担三种职责——初始化状态、填默认值、做校验（可能失败 → 返回 `(T, error)`）。
- **DI**：Go **没有 DI 框架**，DI = 字段声明成接口 + 构造函数把依赖传进来；
  好处是可替换（mock）、编译期检查、依赖关系一目了然。
- **Factory**：需要"运行时才知道用哪个实现"时才用；`gh.Factory` 按 `installation_id` 缓存 client；
  **工厂 ≠ 单例**，不用全局变量是为了可测试。

### 3. 运行时与错误

- **Context**：黄金法则——`ctx` 永远是第一个参数、永远不存进结构体、永远不传 nil。
- **Goroutine/Channel**：channel 传数据、mutex 保护共享状态；worker pool + `select` 是标准形态。
- **Error**：**返回 error，不抛异常**；`errors.Is/As` 做类型判定；
  **fail-closed**：判定不出来就判不通过，而不是"先放过"。
- **defer/panic/recover**：`defer` 的**参数在声明处求值**；`recover` 只在 defer 栈帧里有效。

### 4. 工程化与实践

- **时间**：用 **IANA 时区名**（`Asia/Shanghai`）而不是 UTC 偏移，否则 DST 规则被写死；
  维护窗口要处理**跨零点**。
- **测试**：表驱动 + `httptest` + fake + `-race`；把"当前时间"做成可注入参数。
- **日志**：`slog` 出结构化日志；**审计日志单独 sink**，不要和普通日志混。
- **practice/**：Air 热重载（`air ↔ go run ↔ make run` 等价关系）、Delve 断点、
  配置分层（策略进 YAML、环境相关进 env）、GKE 部署注意项。

---

## 阅读路线

```
路线 A · 第一次读（2 小时）
  00-index.md → 01-struct.md → 02-method.md → 03-interface.md
  → 04-constructor.md → 05-dependency-injection.md → 06-factory.md → 07-context.md

路线 B · 读运行时代码（2 小时）
  08-goroutine-channel.md → 09-sync.md → 10-error.md → 11-http.md → 12-json.md

路线 C · 干活时翻（按需）
  13-testing.md → 14-time.md → 15-defer-panic-recover.md → 16-slice-map-stdlib.md
  → 17-modules-build.md → 18-logging-slog.md → practice/README.md
```

---

## 结论

1. **Go 没有继承**：想要"复用 + 多态"，套路是**结构体组合（嵌入）+ 接口**。
2. **可见性只靠首字母大小写**：大写 = 导出，小写 = 包内私有，没有 `public/private` 修饰符。
3. **接口越窄越好**：一个接口只描述一种角色，方便替换与测试。
4. **"未知即不通过"**（fail-closed）是本目录判定逻辑的默认姿态。

---

## 关联文档

- 上级：[go-mindmap.md](../go-mindmap.md)
- 配套项目：[cr-check/cr-check-mindmap.md](../cr-check/cr-check-mindmap.md)
- 动手练习：[daydayup/daydayup-mindmap.md](../daydayup/daydayup-mindmap.md)
- 样板来源：[knowledge/gcp/gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)
