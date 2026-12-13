---
name: git-management
description: "管理本项目的 git 分支、worktree 与合并流程；用于开始改动前选工作位置、建分支或 worktree、提交、合并到 main，以及合并后清理分支和 worktree。"
---

# Git管理
- 在自己的独立 worktree 和分支中工作，不直接修改 main
  或用户正在使用的工作区，避免与用户手动修改冲突，并清楚区分各代理的改动。
- 动手前先看 `git status` 和 `git worktree list`
- 自己的 worktree 放在仓库根目录 `.worktrees/`
- don't change other agent's uncommitted works
- without user consent, don't push to remote

## 分支和 worktree 的命名
name your branch and worktree in `<agent name>/<model name>/<task name>` format. For example, `codex/astra6.3/update-ui` or `claude code/opus5.5/update-ui` or `antigravity/gemini-4-neon/update-ui`

## Commit Message
Format `[agent name/model name] a precise description of the change`
The language of the commit message is default to the main language of the conversation, unless the user explicitly specifies a language.

## 工作区位置与历史保存

- `.worktrees/` 存放持续使用的独立工作区，不是临时文件目录；
- `.tmp/` 只存预览、缓存、试玩数据等临时文件
- 主仓库的 `.gitignore` 保留 `/.worktrees/`
- usually, do not merge to main and keep the worktree and branch; However, if the change is so simple, it may be
  acceptable to merge to main automatically.
- push to remote必须单独授权。

## 合并（线性历史与 Squash Rebase）
保持主分支历史严格线性（无分叉、无 Merge Commit，每个任务合并后仅留一条清晰的提交记录）：

- **严禁使用 `git merge --no-ff`**。不得在 main 上生成合并提交。
- **合并到 main 一律采用「Squash Rebase + Fast-Forward（--ff-only）」**：
  1. 在自己的 worktree 分支中，确保改动已全部提交。
  2. 获取并 rebase 最新的 main：`git fetch origin main; git rebase main`（如有冲突在分支内解决并验证）。
  3. 将分支提交压缩（squash）为单一 commit。常用方法：
     - `git reset --soft main`
     - `git commit -m "【代理名】任务简述：详细说明"`
  4. 切换到 main（主工作区）执行快进合并：
     - `git merge <分支名> --ff-only`
  5. 此时 main 的指针直接前移，历史保持完全单一直线（`git log --graph --oneline`
     永远为直立单线），没有多余的合并分叉或重复 commit。

## 合并后必须清理
分支一旦合并进 main，就删掉该分支和它的 worktree:
1. 先确认已合并：`git branch --merged main` 里能看到它。
2. 先删 worktree：`git worktree remove <路径>`。里面还有未提交的改动时不要加 `--force`
3. 再删分支：`git branch -d <分支>`。用 `-d`，不用 `-D`；没合并就报错，说明还不该删。
4. `git worktree prune` 清掉残留记录。
