# Project-Harness

为项目提供统一的 Agent 协作规则和技能。

## Agent 自举入口

用户在新项目中单独发送 [本仓库地址](https://github.com/Dreams-Possible/Project-Harness/) 时，Agent 按以下步骤初始化当前项目。用户另有明确任务时，以该任务为准。

1. 确认当前项目根目录。将本仓库 `main` 分支的整个 [`.agents/`](./.agents/) 复制到该目录，保留原有层级。
2. 若目标已有 `.agents/`，只补缺失文件。保留已有文件，列出内容不同的同名文件。
3. 在项目根目录创建或复用 `temp/`。若项目使用 Git，在本地排除文件 `.git/info/exclude` 中分别补齐 `/.agents/` 和 `/temp/`。
4. 读取目标项目的 [`.agents/AGENTS.md`](./.agents/AGENTS.md)，按 `agent-read` 递归读取规则和技能，报告安装位置、读取结果及冲突。

## 规则与技能

| 目录 | 用途 |
| --- | --- |
| [`.agents/rules/`](./.agents/rules/) | 默认协作、注释、导入顺序和语言规范 |
| [`.agents/skills/`](./.agents/skills/) | 默认技能 |
| [`.agents/extensions/rules/`](./.agents/extensions/rules/) | 用户自行添加的项目级规则 |
| [`.agents/extensions/skills/`](./.agents/extensions/skills/) | 用户自行添加的项目级技能 |

添加或修改项目级扩展后，让 Agent 重新读取 `.agents/`。每次按实际目录递归发现内容，不依赖固定文件清单。

## 内置技能

| 技能 | 用途 |
|------|------|
| `agent-read` | 递归加载当前 Harness 中实际存在的通用配置、规则和技能。 |
| `git-commit` | 规范分支、同步、提交信息、推送与后续 amend 流程。 |
| `project-scan` | 仅根据目录结构生成项目模块和架构层次概览。 |
| `ssh-key-setup` | 生成或复用 SSH 密钥，配置 GitHub/GitLab 认证并验证连接。 |
| `zh-comment` | 按摘要或详细模式为代码补充中文注释。 |

## 延伸阅读（供人类阅读，Agent 可跳过）

[AI 时代，我们何去何从？](./AI时代，我们何去何从？.md)
