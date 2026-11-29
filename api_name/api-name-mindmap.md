# api_name · IP 名单与校验 · Mind Map

> 结构与命名对齐 [gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)；
> 总索引见 [go-mindmap.md](../go-mindmap.md)。
> ★ 命名说明：目录名 `api_name/` 保持代码原样，Mind Map 文件统一用 kebab-case → `api-name-mindmap.md`。

> **一句话结论**
> ★ 一个**极小的配置目录**：一份 CIDR 名单 + 一个校验脚本 + 一条 GitHub Actions 工作流，
> 目的是让"IP 名单"这类容易手改错的文件**出错就被挡下**。

---

## 目录结构

```
api_name/
└── api_list.yaml     IP 名单（CIDR，每行一条）
（相关文件在仓库根）
├── api_list.yaml     同名副本（根目录）
├── ip_validator.py   校验脚本
├── ip_validator.md   校验说明文档
└── .github/workflows/validate-ip-list.yml   自动校验工作流
```

---

## 知识点 MindMap

```mermaid
mindmap
  root((api_name\nIP名单))
    名单
      api_list_yaml
      CIDR格式
      每行一条
    校验
      ip_validator_py
      语法检查
      重复检测
      ip_validator_md
    自动化
      validate_ip_list_yml
      提交即校验
      失败即挡下
```

---

## 主要知识领域详解

### 1. 名单本身

`api_list.yaml` 是一条 CIDR 清单（当前 4 条：`8.8.8.8/32`、`4.4.4.4/32`、
`205.188.53.8/32`、`183.83.83.83/32`）——
既可以当白名单，也可以当"允许访问的公网出口"。

### 2. 校验脚本

`ip_validator.py` 做两件事：**语法是否合法**（是不是合法 CIDR）、**是否重复**（同一网段写两遍是常见手误）。
`ip_validator.md` 记录用法与判定规则。

### 3. 自动化

`.github/workflows/validate-ip-list.yml` 在**每次改动名单时自动跑校验**，失败即挡下——
典型的"**配置也要有门禁**"实践，和本仓库的 PR 门禁主题一脉相承。

---

## 结论

1. **越小的目录越容易守住**：这份名单只有几行，但"行数少"不等于"不会写错"。
2. **配置进版本库 = 配置需要校验**：语法校验 + 去重 + CI 挡下，是最低成本的保险。

---

## 关联文档

- 上级：[go-mindmap.md](../go-mindmap.md)
- 校验说明：[ip_validator.md](../ip_validator.md)
- 样板来源：[knowledge/gcp/gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)
