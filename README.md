# job-research：岗位调研 Skill

给 Claude 用的 Skill。发一个 JD 链接（可以附简历），它会做岗位调研，产出一份中文面试准备文档。

## 文档包含什么

1. 公司是做什么的，近期有哪些相关新闻
2. 岗位概览
3. 5 个核心调研问题
4. 简历和 JD 的逐项对照（附简历时才有）
5. JD 逐行解读
6. To do：要查什么、怎么回答、问面试官什么

## 安装

**Claude 网页版或桌面版**：点这个页面的 Code → Download ZIP，然后在 Claude 的 Skills 设置里上传这个 ZIP。

**Claude Code**：

```
git clone https://github.com/wilsonleechen/job-research-skill ~/.claude/skills/job-research
```

## 使用

把 JD 链接和简历发给 Claude，然后说：

> 用 job-research 帮我准备这个岗位的 HR Call

写明是哪一轮（HR Call、Hiring Manager、技术面、Final），重点会更准。

需要 Claude 能联网搜索，并能创建 Claude Doc。
