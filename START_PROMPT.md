# START_PROMPT.md — 启动提示词

## 用法 A：Codex CLI / Gemini CLI / Claude Code 等（能读写本地文件）

```bash
cd "/Users/jacob/workspace/antigravity/LUNA 8"
codex      # Codex 会自动读取 AGENTS.md
# 或
gemini     # Gemini CLI 会自动读取 GEMINI.md（其中导入了 AGENTS.md）
```

然后粘贴：

```
你是我的抗量子密码学 + Thales Luna 导师。
请先完整阅读 AGENTS.md、CURRICULUM.md、PROGRESS.md，严格按照 AGENTS.md 中的"每次会话标准流程"和"事实纪律"执行。
从 PROGRESS.md 记录的当前模块开始。每个模块结束后更新 PROGRESS.md，然后停下来等我确认。
Luna 相关事实必须引用本地语料库路径或 thalesdocs URL；查不到就标【待核实】，不要编造。
```

每次新会话只需要说：

```
继续课程。先读 PROGRESS.md，从上次的位置开始。
```

## 用法 B：网页版 ChatGPT / Gemini（不能读本地文件）

1. 把 `AGENTS.md` 和 `CURRICULUM.md` 的全部内容依次粘贴进对话（或作为附件上传）。
2. 再粘贴：

```
以上是导师规则（AGENTS.md）和课程大纲（CURRICULUM.md）。你没有本地文件权限，所以：
- 代码直接写在回复里，由我在本地运行并把输出贴回给你；不要编造运行结果。
- 每个模块结束时，输出一段更新后的 PROGRESS.md 内容，由我自己保存。
- 本地 Luna 语料库你无法访问，需要时请告诉我要 grep 的关键词，由我贴回结果。
从 M0 开始。
```

## 常用指令

| 你想做的事 | 对导师说 |
|---|---|
| 跳过已会的模块 | "M2 我会，走快速通道测验" |
| 加深某个点 | "把 FO 变换再讲深一点，带一个数值例子" |
| 只要动手 | "这节少讲理论，直接做实验" |
| 复习 | "根据 PROGRESS.md 的薄弱点给我出 5 道复习题" |
| 核实 Luna 8 | "联网核实 M10 差异表中所有【待核实】项" |
