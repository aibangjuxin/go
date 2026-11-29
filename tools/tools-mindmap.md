# tools · kitty-draw（在 Rex 窗格里画图）· Mind Map

> 结构与命名对齐 [gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)；
> 总索引见 [go-mindmap.md](../go-mindmap.md)。

> **一句话结论**
> ★ 用 **Kitty 图形协议**把 PNG 直接画进终端窗格。
> Rex 终端内建 Ghostty，原生支持该协议，所以任何 Rex 窗格都能接收图片。

---

## 目录结构

```
tools/kitty-draw/
├── README.md
├── kitty-send.sh     把 PNG/JPEG 通过 Kitty 图形协议写到 stdout
├── word-card.sh      生成一张"已消音"词卡 PNG
└── rex-draw.sh       在当前窗格右边开分屏，把图片画进去并原地等待
```

---

## 知识点 MindMap

```mermaid
mindmap
  root((tools\nkitty-draw))
    为什么存在
      原词不进命令行
      原词不进对话
      只画消音卡片
    三个脚本
      kitty_send
        图形协议
        COLS_ROWS
        stdout即终端
      word_card
        TERM先消音
        NOTE与LABEL
        生成PNG
      rex_draw
        rex分屏
        原地等待
        CtrlC关闭
    还能画什么
      架构图
      报错截图
      ASCII渲染图
    依赖
      rsvg_convert
      magick
```

---

## 主要知识领域详解

### 1. 为什么需要它

代理经常要处理"**不能直接复述**"的内容：构建日志里的脏话、用户粘贴的冒犯性词、代码注释里的咒骂。
原词只要出现在命令行或对话里，就会被留在 **shell 历史、CI 日志、对话记录**中。

这套工具的思路：**原词不出现在任何命令行或对话里，只画一张消音后的卡片**，
让用户看到"大概在说什么"，同时保持记录干净。

### 2. 三个脚本的职责

| 脚本 | 作用 |
|---|---|
| `kitty-send.sh IMAGE.png [COLS] [ROWS]` | 把 PNG/JPEG 通过 Kitty 图形协议写到 stdout（stdout 就是终端） |
| `word-card.sh OUT.png TERM [NOTE] [LABEL]` | 生成"已消音"词卡 PNG。**TERM 由调用方先消音好，原词不进命令行** |
| `rex-draw.sh IMAGE.png [LABEL] [COLS]` | 在当前窗格右边开分屏，把图片画进去，然后原地等待 |

### 3. 快速上手

```bash
# 1. 画一张消音词卡
./tools/kitty-draw/word-card.sh /tmp/card.png "s**t" "语气: 愤怒 · 出自 build.log:42"

# 2. 在右边开一个分屏，把卡片画进去
./tools/kitty-draw/rex-draw.sh /tmp/card.png "draw" 46
```

分屏会停在 `while :; do sleep 3600; done`，用户看完 `Ctrl+C` 关掉即可。

### 4. 不止脏话

任何 PNG 都能画——架构图、报错截图、把命令输出渲染成图：

```bash
rsvg-convert -o /tmp/arch.svg.png /tmp/arch.svg   # 或 magick / 任何 PNG 生成器
./tools/kitty-draw/rex-draw.sh /tmp/arch.svg.png "arch" 60
```

---

## 结论

1. **"不写出来"比"写出来再遮"更安全**——遮字形仍可能被 OCR/日志还原，消音则从源头消失。
2. **终端能当画布**：Kitty 图形协议让"终端里的图"成为可能，Rex 分屏让它不影响当前对话流。
3. **画完即关**：分屏进程原地等待，不要留一堆空窗格。

---

## 关联文档

- 上级：[go-mindmap.md](../go-mindmap.md)
- 用法见仓库根 [README.md](../README.md)（"在 Rex 窗格里画图"一节）
- 样板来源：[knowledge/gcp/gcp-mindmap.md](file:///Users/lex/git/knowledge/gcp/gcp-mindmap.md)
