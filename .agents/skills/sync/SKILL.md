---
name: sync
description: 把本站博客迁移到上游 AstroPaper 的新版本并恢复本站全部定制。用户要求「同步上游」「升级 AstroPaper」「sync upstream」时使用；日常改动不用。
---

# 同步上游

日常改动只做在 `main` 上，不需要考虑上游。只有用户明确要求同步上游时才执行本流程。

`sync` 分支只装上游代码，不带本站任何定制；`main` 是本站分支。两者没有共同历史，所以不能 merge，只能整体替换再重写特性。

## 1. 选目标版本

```sh
git fetch upstream --tags
git tag --list 'v*' --sort=-v:refname | head
```

默认取最新 tag，用户指定就用指定的。

## 2. 前进 `sync`

```sh
git branch -f sync <target-tag>
git diff --quiet sync <target-tag> && echo ok   # sync 必须等于该 tag
```

只能前进：旧 `sync` 必须是新 `sync` 的祖先，否则停下来问用户。

## 3. 用 `sync` 覆盖 `main`

```sh
git switch main
git branch -f backup-main          # 回滚点，最后删掉
git reset --hard sync
git checkout backup-main -- src/content src/assets docs .agents
git status --short
```

`main` 的代码先等于上游；本站独有的内容目录、`docs/features/` 与 `.agents/` 从
`backup-main` 恢复。其余本站定制此刻全部消失，靠下一步按文档重写。

## 4. 建 `SYNC.md`

在 `main` 根目录建 `SYNC.md`，列出 `docs/features/` 每篇文档与迁移状态（待迁移
/ 完成 / 废弃）。每完成一篇就更新它；这是中断后继续的唯一依据。

## 5. 按文档重写特性

先对照 `docs/features/` 确认每篇文档对应哪些文件、和上游新版有无冲突，再划分任务：
互不重叠的篇目并行分给 `worker` subagent，每篇一个任务，按文档把特性重新写在
`main` 上并跑通 `pnpm lint`、`pnpm format:check`、`pnpm build`。

- 需要拍板的点立刻停下来问用户：上游新能力与本站特性冲突、文档写得不清、上游删了
  本站依赖的文件。不要自己选。

## 6. 收尾

- 核对 `git diff sync main` 只剩 `docs/features/` 描述过的改动、`src/content/`、
  `src/assets/`、`docs/`、`.agents/`。
- 删掉 `SYNC.md` 和 `backup-main` 分支。
- 跑一遍完整 `pnpm build`。
- 向用户报告结果并请求确认，得到许可后才提交并推送 `main`。
