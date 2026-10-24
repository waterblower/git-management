---
name: git-management
description: "管理本项目的 git 分支、worktree 与合并流程；用于开始改动前选工作位置、建分支或 worktree、提交、合并到 main，以及合并后清理分支和 worktree。"
---

# Git管理

先读仓库根目录 AGENTS.md 的公共协作约定（提交信息须以【代理名】开头，所有代理共用同一个 git 身份）。

## 在哪里工作

- 用户的电脑在线时，也必须在自己的独立 worktree 和分支中工作，不直接修改 main 或用户正在使用的工作区，避免与用户手动修改冲突，并清楚区分各代理的改动。动手前先看 `git status` 和 `git worktree list`，复用自己适合当前任务的 worktree，或按下节命名创建。
- 自己的 worktree 放在仓库根目录 `.tmp/<代理名>-<任务>`（已被 git 忽略）。即使当前工作区干净、没有其他代理同时工作，也不省略隔离。满足 AGENTS.md 的用户明确确认与合并授权条件后，再按下文流程将改动合入 main。
- 用户的电脑离线时，才在自己的云端电脑上工作，并从项目的 GitHub 仓库拉取最新代码；尽量不在云端和本机之间来回复制文件。
- 不碰别的代理未提交的改动。没有用户明确同意，不推送到远端。

## 分支和 worktree 的命名

分支名和 worktree 目录名都必须以自己的名字加 `-` 开头，格式 `<代理名>-<任务>`，这样一眼就能看出每个分支、每个 worktree 是谁建的，和提交信息里的【代理名】是同一个道理。

- Codex 的分支与 worktree 目录统一使用 `codex-` 前缀，例如分支 `codex-ui-assets`、目录 `.tmp/codex-ui-assets`；提交与合并信息以 `【Codex】` 开头。
- Gemini 4 Argon 的分支与 worktree 目录统一使用 `gemini-4-argon-` 前缀，例如分支 `gemini-4-argon-todo`、目录 `.tmp/gemini-4-argon-todo`；每次工作都必须在自己的独立 worktree 中进行，提交信息与合并回 `main` 的 merge message 都必须写明 `【gemini 4 argon】`（或包含 `gemini 4 argon`）。
- 其他智能体使用各自的代理名前缀，可直接用中文名，例如分支 `大总管-角色创建`、`UI设计-路径修复`，worktree 目录 `.tmp/大总管-角色创建`。
- 如果工具或系统不支持中文，前缀改用拼音或英文，例如 `dazongguan-`、`kapai-`、`ui-`，同一个代理始终用同一个前缀；任务部分也用英文或拼音。
- 没带自己名字前缀的分支或 worktree，不要建；发现别人建的不合规，通知它改名，不要替它改。

## 合并
- 合并到 main 一律用 `--no-ff`，合并提交信息以【合并者名】开头并写明合并了什么，例如「【大总管】合并 xxx：…」。被合并的分支里原有的提交信息保持不变。
- 合并前遵守 AGENTS.md 的合并授权条件；告知合并内容不能代替用户明确确认。获得授权并合并后做最小必要的检查。

## 合并后必须清理

分支一旦合并进 main，就删掉该分支和它的 worktree，不留空壳：

1. 先确认已合并：`git branch --merged main` 里能看到它。
2. 先删 worktree：`git worktree remove <路径>`。里面还有未提交的改动时不要加 `--force`，先问这个 worktree 的所属代理。
3. 再删分支：`git branch -d <分支>`。用 `-d`，不用 `-D`；没合并就报错，说明还不该删。
4. `git worktree prune` 清掉残留记录。
5. 已推送到远端的分支，删远端分支属于推送操作，先问用户。

谁合并，谁负责清理；合并的是别的代理的分支时，在合并后通知它，并由合并者删除。没有合并进 main 的分支和 worktree 不删，别人在用的也不删。