# 活人感写作 human-writing

一个面向中文写作的 Agent Skill，涵盖选题共创、材料核验、初稿写作与修改。支持非虚构文章、产品分析、个人叙事和虚构创作；不同文体使用各自的事实或叙事边界。

## 使用

将本仓库作为一个完整 Skill 目录放入支持 `SKILL.md` 的工具所使用的技能目录，保留 `references/` 和 `scripts/` 的相对结构。具体加载方式以所用工具为准。

使用时指定这个 Skill，并提供题目、材料、目标读者和文体。例如：

> 使用 human-writing，根据这些访谈记录写一篇面向产品经理的中文长帖。只使用材料里可核验的事实。

写作流程见 [SKILL.md](SKILL.md)，专题规则位于 [references/](references/)。该 Skill 不会自动收集个人经历，也不把虚构材料写成事实。

## 文稿检查

需要 Python 3。从仓库根目录检查已保存的文稿：

```sh
python3 scripts/check_prose.py /path/to/draft.md
```

脚本检查已定义的表达规则，不能代替事实核验与人工审稿。

## 许可

[MIT License](LICENSE)。
