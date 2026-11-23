---
title: "npx skills 命令与操作"
---

`skills` 是 Vercel Labs 开源的 Agent Skills 包管理器，用来给 Claude Code、Codex、Cursor、Trae 等 AI 编程工具安装可复用的技能（Skill），技能市场在 [skills.sh](https://skills.sh)。

本文按本机 `skills 1.7.4` 的 `--help` 与随包文档整理，运行 `skills --help` 可随时核对。

## 目录

- [前置条件](#前置条件)
- [核心概念](#核心概念)
- [命令速查](#命令速查)
- [skills add](#skills-add)
- [skills list](#skills-list)
- [skills find](#skills-find)
- [skills use](#skills-use)
- [skills check 与 update](#skills-check-与-update)
- [skills remove](#skills-remove)
- [skills init](#skills-init)
- [实验性命令](#实验性命令)
- [常用 Agent 与路径](#常用-agent-与路径)
- [环境变量](#环境变量)
- [常见流程](#常见流程)
- [排错](#排错)

## 前置条件

- Node.js **22.20+**。
- 两种运行方式等价，任选其一：

```bash
# 不安装，直接跑最新版
npx skills --help

# 全局安装后使用 skills 命令
npm i -g skills
skills --version
```

下文统一写 `skills`，与 `npx skills` 可以互换。

## 核心概念

### Skill 的目录结构

一个 Skill 就是一个目录，目录里必须有 `SKILL.md`，文件头是 YAML frontmatter：

```markdown
---
name: my-skill
description: 这个 Skill 做什么、什么时候使用
---

# My Skill

Skill 被激活后，Agent 要遵循的具体步骤。
```

必填字段只有两个：

| 字段 | 说明 |
| --- | --- |
| `name` | 唯一标识，小写，允许连字符 |
| `description` | 能力说明，模型靠它判断何时触发 |

可选字段 `metadata.internal: true` 表示内部技能，默认不展示；需要 `INSTALL_INTERNAL_SKILLS=1` 才会被发现和安装。

### 作用域与安装位置

| 作用域 | 参数 | 位置 | 适用场景 |
| --- | --- | --- | --- |
| 项目级（默认） | 不加 `-g` | 项目内 `<agent>/skills/`，共享副本在 `.agents/skills/` | 随仓库提交，团队共用 |
| 全局 | `-g` | 用户目录 `~/<agent>/skills/` | 本机所有项目可用 |

安装时默认创建**软链接**：所有 Agent 目录都指向 `.agents/skills/` 里的同一份副本，升级一次即可全部生效；加 `--copy` 则给每个 Agent 复制独立文件，适合不支持软链接的环境。

### 仓库里怎么发现 Skill

CLI 会在仓库的这些位置查找 `SKILL.md`，容器目录最多向下三层（`skills/<name>/`、`skills/<分类>/<name>/`、两级分类），更浅层的 `SKILL.md` 会覆盖更深层的：

```text
SKILL.md                 # 仓库根目录
skills/                  # 通用
.agents/skills/          # 多个 Agent 的共享位置
.claude/skills/
.trae/skills/
...
```

默认只搜这些约定目录；加 `--full-depth` 才会搜 `examples/`、`tests/` 等任意子目录。

## 命令速查

| 命令 | 别名 | 作用 |
| --- | --- | --- |
| `skills add <package>` | `install`、`i`、`a` | 安装技能包 |
| `skills use <package>@<skill>` | —— | 不安装，生成该技能的提示词或直接启动 Agent |
| `skills list` | `ls` | 列出已安装技能 |
| `skills find [query]` | `search`、`f`、`s` | 交互式或按关键词搜索技能 |
| `skills check` | —— | 检查是否有更新 |
| `skills update [skills...]` | `upgrade` | 更新已安装技能 |
| `skills remove [skills...]` | `rm`、`r` | 卸载技能 |
| `skills init [name]` | —— | 生成 Skill 模板 |
| `skills experimental_install` | —— | 按 `skills-lock.json` 恢复项目技能 |
| `skills experimental_sync` | `sync` | 从 `node_modules` 同步技能（实验性） |

## skills add

### 支持的来源

```bash
# GitHub 简写（owner/repo）
skills add vercel-labs/agent-skills

# 完整 GitHub / GitLab / Azure 地址
skills add https://github.com/vercel-labs/agent-skills
skills add https://gitlab.com/org/repo
skills add https://dev.azure.com/org/project/_git/repo

# 仓库里某个 Skill 的直接路径
skills add https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines

# 任意 Git 地址
skills add git@github.com:vercel-labs/agent-skills.git

# 本地目录
skills add ./my-local-skills

# 直链：单个 SKILL.md 或 .zip / .tar / .tar.gz / .tgz
skills add https://example.com/download/my-skill
```

直链下载默认限制：单文件 10 MiB、解压后 25 MiB、压缩包 1000 个文件；可用 `SKILLS_DOWNLOAD_MAX_BYTES`、`SKILLS_EXTRACT_MAX_BYTES`、`SKILLS_EXTRACT_MAX_FILES` 调整。

私有仓库不需要额外参数：CLI 复用 Git 凭据，GitHub 简写 / HTTPS 失败后会尝试 `gh repo clone` 和 SSH；也可显式设置 `GITHUB_TOKEN` / `GH_TOKEN`。

### 常用选项

| 选项 | 说明 |
| --- | --- |
| `-g, --global` | 装到用户目录，而不是当前项目 |
| `-a, --agent <agents...>` | 指定 Agent，如 `trae-cn`、`claude-code`、`codex`；`'*'` 表示全部 |
| `-s, --skill <skills...>` | 只安装指定技能；`'*'` 表示全部 |
| `-l, --list` | 只列出仓库里的技能，不安装 |
| `-y, --yes` | 跳过所有确认 |
| `--copy` | 复制文件，不创建软链接 |
| `--all` | 等价于 `--skill '*' --agent '*' -y` |
| `--full-depth` | 搜索约定目录之外的所有子目录 |
| `--json` | 输出机器可读的 JSON（不含 ANSI 颜色） |
| `--metadata <json>` | 给安装遥测附加一段合法 JSON |
| `--subagent <names>` | 安装到 Eve 子 Agent，`root` 表示根 Agent |

### 示例

```bash
# 先看仓库里有什么
skills add vercel-labs/agent-skills --list

# 只装两个技能
skills add vercel-labs/agent-skills --skill frontend-design --skill skill-creator

# 指定 Agent（可写多次）
skills add vercel-labs/agent-skills -a claude-code -a opencode

# 全局 + 指定 Agent + 跳过确认（适合脚本 / CI）
skills add vuejs-ai/skills -g -a trae-cn -y

# 仓库所有技能装到所有 Agent
skills add vercel-labs/agent-skills --all

# 所有技能只装到 Claude Code
skills add vercel-labs/agent-skills --skill '*' -a claude-code

# 某个技能装到所有 Agent
skills add vercel-labs/agent-skills --agent '*' --skill frontend-design
```

项目级安装会把来源记录到项目根的 `skills-lock.json`，后续可用 `skills experimental_install` 恢复。团队协作时把技能目录和 `skills-lock.json` 一起提交。

## skills list

```bash
skills list                 # 当前项目已安装
skills ls -g                # 全局已安装
skills ls -a trae-cn        # 只看某个 Agent
skills ls --json            # JSON 输出
```

每条结果会显示技能路径、安装到哪些 Agent（`Agents:`）和来源（`Source:`）。验证是否装到 Trae CN：

```bash
skills ls -g -a trae-cn | grep -A1 vue
```

## skills find

```bash
skills find                        # 交互式搜索（fzf 风格）
skills find typescript             # 关键词搜索
skills find react --owner vercel   # 只搜某个 GitHub 组织 / 用户
```

## skills use

不安装，直接生成提示词；加 `--agent` 会启动对应 Agent：

```bash
# 打印提示词，通过管道交给任意 CLI
skills use vercel-labs/agent-skills@web-design-guidelines | claude

# 直接启动指定 Agent
skills use vercel-labs/agent-skills --skill web-design-guidelines --agent claude-code
```

## skills check 与 update

```bash
skills check                       # 检查更新
skills update                      # 交互式选择作用域后更新全部
skills update my-skill             # 更新单个
skills update frontend-design web-design-guidelines
skills update -g                   # 只更新全局
skills update -p                   # 只更新项目
skills update -y                   # 不询问，自动判断项目 / 全局
```

> 1.7.4 里 `check` 与 `update` 共用同一入口，实际都会进入更新流程；`update` 依赖 `skills-lock.json` 里记录的来源，手工放入的技能或缺少 `sourceUrl` 的普通 Git 来源无法自动更新。

## skills remove

```bash
skills remove                                # 交互式选择
skills remove web-design-guidelines          # 按名称卸载
skills remove frontend-design web-design-guidelines
skills remove -g my-skill                    # 从全局卸载
skills remove --agent claude-code my-skill   # 只从指定 Agent 卸载
skills remove my-skill --agent '*'           # 从所有 Agent 卸载该技能
skills remove --skill '*' -a cursor          # 清空某个 Agent 的全部技能
skills remove --all                          # 卸载全部（隐含 -y）
```

## skills init

```bash
skills init              # 在当前目录生成 SKILL.md
skills init my-skill     # 生成 my-skill/SKILL.md
```

生成后编辑 `name`、`description` 和正文步骤即可。写好后可用 `skills add ./my-skill` 在本机试装。

## 实验性命令

### experimental_sync

把 npm 依赖里自带的技能链接到项目中，依赖升级后技能同步更新：

```bash
npm install -D skills agent-browser
skills experimental_sync -y
```

CLI 会读取 `dependencies`、`devDependencies`、`optionalDependencies`、`peerDependencies`，在包里查找根 `SKILL.md`、`skills/<name>/SKILL.md`、`dist/skills/<name>/SKILL.md`，链接到 `.agents/skills/` 和目标 Agent 目录。

| 选项 | 说明 |
| --- | --- |
| `-a, --agent <agents...>` | 选择 Agent 目录 |
| `-y, --yes` | 跳过确认 |
| `--dry-run` | 只显示计划，不修改文件 |
| `--copy` | 复制而不是链接 |
| `--no-cleanup` | 保留包已不再提供的技能 |
| `--no-remote` | 跳过远程 Git 来源 |
| `-r, --recursive` | 同时处理 workspace 子包依赖 |
| `--include <patterns...>` | 只同步匹配的包 / 技能（`package#skill`） |
| `--exclude <patterns...>` | 跳过匹配的包 / 技能 |

也可以在 `package.json` 声明技能包：

```json
{
  "skills": ["npm:agent-browser", "vercel-labs/agent-skills@web-design-guidelines"]
}
```

需要每次安装依赖后自动同步，可加 `prepare` 脚本：`"prepare": "skills experimental_sync -y"`。

### experimental_install

按项目根的 `skills-lock.json` 恢复技能：

```bash
skills experimental_install
```

只恢复来源记录到 `.agents/skills/`，不安装 npm 包，也不创建 Agent 专属软链接；先确保依赖已安装。

## 常用 Agent 与路径

| Agent | `--agent` | 项目路径 | 全局路径 |
| --- | --- | --- | --- |
| Trae CN | `trae-cn` | `.trae/skills/` | `~/.trae-cn/skills/` |
| Trae | `trae` | `.trae/skills/` | `~/.trae/skills/` |
| Claude Code | `claude-code` | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `codex` | `.agents/skills/` | `~/.agents/skills/` |
| Cursor | `cursor` | `.agents/skills/` | `~/.cursor/skills/` |
| OpenCode | `opencode` | `.agents/skills/` | `~/.config/opencode/skills/` |
| Gemini CLI | `gemini-cli` | `.agents/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `github-copilot` | `.agents/skills/` | `~/.copilot/skills/` |
| Windsurf | `windsurf` | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| Universal | `universal` | `.agents/skills/` | `~/.config/agents/skills/` |

完整列表（70+ 个 Agent）见 `skills` 包内的 `docs/agents.md`，或安装时直接看交互提示。

## 环境变量

| 变量 | 作用 |
| --- | --- |
| `INSTALL_INTERNAL_SKILLS=1` | 展示并安装标记为 `internal: true` 的技能 |
| `DISABLE_TELEMETRY=1` | 关闭匿名遥测与安全审计请求 |
| `DO_NOT_TRACK=1` | 同上，另一种写法 |
| `GITHUB_TOKEN` / `GH_TOKEN` | GitHub API 显式令牌，用于私有仓库和更新检查 |
| `SKILLS_DOWNLOAD_MAX_BYTES` | 直链下载大小上限 |
| `SKILLS_EXTRACT_MAX_BYTES` | 解压后大小上限 |
| `SKILLS_EXTRACT_MAX_FILES` | 解压文件数上限 |

## 常见流程

### 给 Trae CN 全局安装 Vue 技能

```bash
npx skills add vuejs-ai/skills -g -a trae-cn -y
skills ls -g -a trae-cn | grep vue
```

对应的 Vue 技能说明见 [vue3-ai.md](vue3-ai.md)。

### 项目内固定一组技能

```bash
skills add vercel-labs/agent-skills --skill web-design-guidelines -a trae-cn -y
git add .agents .trae skills-lock.json
git commit -m "chore: [AI]固定项目技能"
```

项目级软链接使用相对路径，可以随仓库提交：共享副本在 `.agents/skills/`，各 Agent 目录（如 `.trae/skills/`）只是指向它的链接。换机器后执行 `skills experimental_install` 恢复共享副本；如果 Agent 目录里缺链接，再用同样的来源 `skills add` 一次即可。

### 更新与清理

```bash
skills check
skills update -g -y
skills remove my-skill -g -y
```

### 本地开发一个 Skill

```bash
skills init my-skill
# 编辑 my-skill/SKILL.md
skills add ./my-skill -a trae-cn
```

## 排错

| 现象 | 处理 |
| --- | --- |
| `No skills found` | 确认仓库里的 `SKILL.md` frontmatter 同时有 `name` 和 `description` |
| 安装了但 Agent 不加载 | 检查安装路径是否是该 Agent 的 `skills/` 目录，frontmatter 是否为合法 YAML |
| 权限错误 | 确认对目标目录有写权限；全局安装不要用 `sudo` 混装 |
| `update` 提示缺少 `sourceUrl` | 该来源是普通 Git 地址，`skills-lock.json` 无法定位，重新 `skills add` 一次 |
| 想彻底关闭数据上报 | `DISABLE_TELEMETRY=1` 或 `DO_NOT_TRACK=1` |

## 参考

- [skills.sh](https://skills.sh)：技能市场
- [vercel-labs/skills](https://github.com/vercel-labs/skills)：CLI 源码与文档
- [Agent Skills 规范](https://agentskills.io)
- [vuejs-ai/skills](https://github.com/vuejs-ai/skills)：Vue 3 技能包
