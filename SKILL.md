---
name: git-management
description: "管理本项目的 git 分支、worktree 与合并流程；用于开始改动前选工作位置、建分支或 worktree、提交、合并到 main，以及合并后清理分支和 worktree。"
---

# Git管理

先读仓库根目录 AGENTS.md 的公共协作约定（提交信息须以【代理名】开头，所有代理共用同一个 git 身份）。

## 在哪里工作

- 用户的电脑在线时，也必须在自己的独立 worktree 和分支中工作，不直接修改 main
  或用户正在使用的工作区，避免与用户手动修改冲突，并清楚区分各代理的改动。动手前先看 `git status` 和
  `git worktree list`，复用自己适合当前任务的 worktree，或按下节命名创建。
- 自己的 worktree 放在仓库根目录 `.worktrees/<代理名>-<任务>`（主仓库通过 `/.worktrees/`
  忽略其目录副本，不影响各工作区内的正常提交）。即使当前工作区干净、没有其他代理同时工作，也不省略隔离。满足 AGENTS.md
  的用户明确确认与合并授权条件后，再按下文流程将改动合入 main。
- 用户的电脑离线时，才在自己的云端电脑上工作，并从项目的 GitHub 仓库拉取最新代码；尽量不在云端和本机之间来回复制文件。
- 不碰别的代理未提交的改动。没有用户明确同意，不推送到远端。

## 分支和 worktree 的命名

分支名和 worktree 目录名都必须以自己的名字加 `-` 开头，格式 `<代理名>-<任务>`，这样一眼就能看出每个分支、每个 worktree
是谁建的，和提交信息里的【代理名】是同一个道理。

- Codex 的分支与 worktree 目录统一使用 `codex-` 前缀，例如分支 `codex-ui-assets`、目录
  `.worktrees/codex-ui-assets`；提交与合并信息以 `【Codex】` 开头。
- Gemini 4 Argon 的分支与 worktree 目录统一使用 `gemini-4-argon-` 前缀，例如分支 `gemini-4-argon-todo`、目录
  `.worktrees/gemini-4-argon-todo`；每次工作都必须在自己的独立 worktree 中进行，提交信息与合并回 `main` 的 merge message
  都必须写明 `【gemini 4 argon】`（或包含 `gemini 4 argon`）。
- 其他智能体使用各自的代理名前缀，可直接用中文名，例如分支 `大总管-角色创建`、`UI设计-路径修复`，worktree 目录
  `.worktrees/大总管-角色创建`。
- 如果工具或系统不支持中文，前缀改用拼音或英文，例如
  `dazongguan-`、`kapai-`、`ui-`，同一个代理始终用同一个前缀；任务部分也用英文或拼音。
- 没带自己名字前缀的分支或 worktree，不要建；发现别人建的不合规，通知它改名，不要替它改。

## 工作区位置与历史保存

- `.worktrees/` 存放持续使用的独立工作区，不是临时文件目录；`.tmp/` 只存预览、缓存、试玩数据等临时文件。主仓库的 `.gitignore`
  保留 `/.worktrees/`，不得把子工作区作为普通目录或嵌套仓库提交到 main。
- 历史由每个工作区绑定分支上的 commit
  保存，与工作区所在目录是否被主仓库忽略无关。需要保留的设计、源码和文档应按任务范围提交到自己的分支；未提交内容和被忽略的临时文件不受提交历史保护。没有用户明确确认与合并授权时，保留工作区和分支，不擅自合并或删除；推送远端仍须单独授权。
- 迁移自己的旧 `.tmp/` 工作区时，先检查 `git worktree list`、工作区状态、源和目标的绝对路径及目标不存在，再用
  `git worktree move` 迁入 `.worktrees/`；核对迁移前后分支、HEAD 和改动一致，不用普通文件移动代替 Git
  的迁移。其他代理正在使用的旧工作区不擅自搬动。
- 临时文件清理前先查 `git worktree list`，排除所有已登记工作区及其父目录；不能因为路径包含 `.tmp/`
  就递归删除仍在使用的旧工作区。工作区登记失效时，先核对目录与分支提交，保留可恢复的内容，再按具体情况修复或重新检出；不得直接清理未知登记。

## 合并（线性历史与 Squash Rebase）

用户要求保持主分支历史严格线性（无分叉、无 Merge Commit，每个任务合并后仅留一条清晰的提交记录）：

- **严禁使用 `git merge --no-ff`**。不得在 main 上生成合并提交。
- **合并到 main 一律采用「Squash Rebase + Fast-Forward（--ff-only）」**：
  1. 在自己的 worktree 分支中，确保改动已全部提交。
  2. 获取并 rebase 最新的 main：`git fetch origin main; git rebase main`（如有冲突在分支内解决并验证）。
  3. 将分支提交压缩（squash）为单一 commit。常用方法：
     - `git reset --soft main`
     - `git commit -m "【代理名】任务简述：详细说明"`
  4. 切换到 main（主工作区）执行快进合并：
     - `git merge <分支名> --ff-only`
  5. 此时 main 的指针直接前移，历史保持完全单一直线（`git log --graph --oneline` 永远为直立单线），没有多余的合并分叉或重复
     commit。
- 合并前遵守 AGENTS.md 的合并授权条件；告知合并内容不能代替用户明确确认。获得授权并合并后做最小必要的检查。

## 合并后必须清理

分支一旦合并进 main，就删掉该分支和它的 worktree，不留空壳：

1. 先确认已合并：`git branch --merged main` 里能看到它。
2. 先删 worktree：`git worktree remove <路径>`。里面还有未提交的改动时不要加 `--force`，先问这个 worktree 的所属代理。
3. 再删分支：`git branch -d <分支>`。用 `-d`，不用 `-D`；没合并就报错，说明还不该删。
4. `git worktree prune` 清掉残留记录。
5. 已推送到远端的分支，删远端分支属于推送操作，先问用户。

谁合并，谁负责清理；合并的是别的代理的分支时，在合并后通知它，并由合并者删除。没有合并进 main 的分支和 worktree
不删，别人在用的也不删。

## 测试存档和临时数据不进仓库

验证、试玩、联机测试产生的玩家存档、服务器数据目录、截图、临时脚本，一律放在 .tmp/ 下（已被 .gitignore 忽略，例如
.tmp/<代理名>-<用途>/），启动测试服务器时用 CARD_GAME_DATA_DIR 之类的参数把数据目录指到那里，不要放进工作树的其他位置。

- 提交前必看 git status，出现存档 json、数据目录、截图等就不要 git add。禁止 git add -A／git add . 盲加，按文件名添加。
- 万一提交了：只要还没推送，就把它从历史里清掉（用户 2026-10-25 要求），清理后确认 git log --all -- <路径>
  为空；已经推送的，先告诉用户。
