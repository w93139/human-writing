# Human Writing

通用中文创作与改稿 Skill。它先帮助用户把选题、主旨和材料想清楚，再进入研究、写作和修改，重点保留中文长回答、长帖和叙事作品的具体感与自然节奏。

当前版本：`1.2.0`

## 适用场景

- 知乎回答、论坛长帖、公众号文章、博客与评论
- 人物故事、历史叙事、新闻和行业解读
- 科普、教程、评测与个人叙事
- 小说、故事、对白、口播和演讲稿
- 已有中文稿件的结构、节奏和表达修改

完整规则见 [`SKILL.md`](SKILL.md)。不支持 Skill 的聊天产品可以使用 [`dist/human-writing-lite.md`](dist/human-writing-lite.md) 中的蒸馏版提示词。

## 安装

### 安装到个人目录

适合希望在所有项目中使用本 Skill 的用户：

```bash
git clone https://github.com/w93139/human-writing.git "$HOME/.agents/skills/human-writing"
```

### 安装到当前项目

在目标 Git 仓库根目录执行：

```bash
git clone https://github.com/w93139/human-writing.git .agents/skills/human-writing
```

也可以在 Codex 中调用 `$skill-installer`，让它从本仓库地址安装。Codex 通常会自动发现新增或更新的 Skill；如果没有出现，请重启 Codex。目录约定参见 [OpenAI 官方 Skill 文档](https://learn.chatgpt.com/codex/build-skills)。

## 使用

在 Codex 中输入 `$` 选择 `human-writing`，或直接说：

```text
使用 $human-writing。如果我还没有想清选题，先和我共创主旨；确认材料和框架后再写。
```

已有明确任务时，可以直接附上题目、材料、目标读者和篇幅。现实题材需要可靠材料；个人经历不会由 Skill 替用户虚构。

更新个人安装：

```bash
git -C "$HOME/.agents/skills/human-writing" pull --ff-only
```

## 成稿检查器

仓库附带一个只读检查器，用来提示硬禁令和常见的模型化表达。它不会自动修改原稿，也不需要安装第三方 Python 包。

```bash
python3 scripts/check_prose.py path/to/article.md
```

也可以通过标准输入检查：

```bash
printf '待检查的中文稿件。\n' | python3 scripts/check_prose.py -
```

退出码：

- `0`：没有硬错误；仍可能包含需要人工判断的提醒。
- `1`：发现需要修改的硬错误。
- `2`：文件无法读取或没有检测到汉字。

## 目录

```text
human-writing/
├── LICENSE
├── README.md
├── SKILL.md
├── VERSION
├── agents/
│   └── openai.yaml
├── assets/
│   └── icon.svg
├── dist/
│   └── human-writing-lite.md
├── references/
└── scripts/
    └── check_prose.py
```

## 开源许可

本项目采用 [MIT License](LICENSE)。使用、复制、修改或分发时请保留许可证和版权声明。
