# daydayup · 每天学一点 Go · Mind Map

> 结构与命名对齐 [gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)；
> 总索引见 [go-mindmap.md](../go-mindmap.md)。

> **目标**
> 每天 10 分钟，掌握一个 Go 小技巧。攒够 30 天之后，能独立读懂
> [`cr-check/`](../cr-check) 的代码，并且敢自己改。

> **一句话结论**
> ★ `base/` 告诉你"Go 长这样"，`daydayup/` 逼你"自己写一遍"——
> **文档目录与代码目录一一对应**（`dNN/` ↔ `md/NN-xxx.md`），学完立刻有代码和测试可跑。

---

## 目录结构

```
daydayup/
├── README.md              使用说明
├── go.mod                 独立模块（module daydayup）
├── Makefile               把常用命令固化成 make xxx
├── .air.test.toml         Air：保存即重跑测试
├── md/                    笔记与速查
│   ├── README.md          学习地图 / 进度索引（自动更新）
│   ├── 01-go-basics.md    Day 1
│   ├── 02-variables.md    Day 2
│   ├── 03-if-for.md       Day 3
│   ├── 04-functions-returns.md  Day 4
│   └── 04-go-mod.md       专题：go.mod / go.sum
├── d01/ d02/ d03/ d04/    每天的代码（main.go + main_test.go）
└── scripts/newday.sh      一键生成下一天的骨架
```

---

## 知识点 MindMap

```mermaid
mindmap
  root((daydayup\n每天10分钟))
    Day1
      package_import
      func_main
      贴近cr_check
    Day2
      var声明三种写法
      零值
      命名与短声明
    Day3
      if多分支
      早返回风格
      for三段式
      for_range
      break_continue
    Day4
      先看签名
      多返回值
      具名返回值
      函数是值
      匿名函数
    专题
      go_mod
        module路径
        语义化版本
        大版本后缀
        go_sum防伪
        MVS冲突
        GOPRIVATE
        replace
    工具链
      make_list
      make_stats
      make_run
      make_test
      make_watch
      make_new
      newday脚本
```

---

## 主要知识领域详解

### 1. 每天四步的固定结构

每篇笔记都长一样：**目标 → 讲解 → 代码（`dNN/main.go`）→ 自测**，
每个 `dNN/` 里同时有 `main_test.go`，练习完立刻能验证。

| # | 文档 | 主题 | 代码 |
|---|---|---|---|
| 01 | [md/01-go-basics.md](md/01-go-basics.md) | Go 长什么样：package / import / func main | [d01/](d01/) |
| 02 | [md/02-variables.md](md/02-variables.md) | 变量声明的三种方式 + 零值 | [d02/](d02/) |
| 03 | [md/03-if-for.md](md/03-if-for.md) | if / for：判断 + 循环 | [d03/](d03/) |
| 04 | [md/04-functions-returns.md](md/04-functions-returns.md) | 函数和返回值：输入 → 输出 | [d04/](d04/) |
| 专题 | [md/04-go-mod.md](md/04-go-mod.md) | go.mod / go.sum：依赖声明、版本语义化、MVS、缓存 | — |

### 2. ★ 值得单独记住的结论

- **零值**：所有变量声明后都立刻有值（`0` / `""` / `nil` / `false`），Go 不需要"未初始化"状态。
- **早返回**：Go 风格偏向"先处理异常并 return"，避免深嵌套。
- **`for range`**：遍历 slice / map / 数组；**map 遍历顺序随机**。
- **具名返回值**：忘了赋值就返回零值——这是常见坑。
- **函数是值**：可以赋值、可以当参数传、可以有匿名函数。
- **go.mod 是"依赖身份证"**：module 路径不必在公网真实存在（自己的项目不要求），
  只有被 `go get` 拉取时才要求存在；私有仓库用 `GOPRIVATE`，多仓库联动用 `replace`；
  依赖冲突由 **MVS（最小版本选择）**解决。

### 3. 工具链（Makefile）

```bash
make list               # 看已经学了几天
make stats              # 天数 / 测试数 / 代码量
make run DAY=d01        # 跑第 1 天的示例程序
make test               # 跑全部测试
make watch              # 保存文件自动重跑测试（Air）
make new slices         # 生成下一天：代码 + 文档 + 自动更新索引
```

★ `scripts/newday.sh` 是这个目录的"复利装置"：它负责建 `dNN/`、建 `md/NN-xxx.md`、
并在 `md/README.md` 的 `<!-- AUTO-INDEX -->` 标记处插入新行——**索引永远不用手工维护**。

---

## 结论

1. **输入（base/）→ 输出（daydayup/）→ 实战（cr-check/）** 是这个仓库的学习闭环。
2. **每个概念都必须配测试**：只看文档学不会写代码。
3. **脚手架自动化**（`make new`）比"坚持"更可靠——降低每天开始的成本。

---

## 关联文档

- 上级：[go-mindmap.md](../go-mindmap.md)
- 理论来源：[base/base-mindmap.md](../base/base-mindmap.md)
- 目标项目：[cr-check/cr-check-mindmap.md](../cr-check/cr-check-mindmap.md)
- 样板来源：[knowledge/gcp/gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)
