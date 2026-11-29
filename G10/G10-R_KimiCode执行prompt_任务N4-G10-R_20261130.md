# Kimi Code 执行 Prompt · 任务N4-G10-R · 2026-11-30

> 适用：Walter 本机 Good2Eat 仓库。现状：本地仅 Initial commit e4e7c4（与远端无共同祖先），miniprogram 嵌套 .git 已改名 .git_backup，G10 两处改动在工作区文件中，远端 main=b4a46b0。
> 硬约束：禁任何 --force；禁删/禁改/禁 add .git_backup；闸口触发即停并原文回传。

## 相0 诊断

1. 跑 `git remote -v`，确认远端是 WalterW3030/Good2Eat。
2. 跑 `git fetch origin`，回显原文。
3. 跑 `git diff origin/main --stat`，把输出原样记下。**闸口1：输出中只允许出现这两个文件**：
   - `miniprogram/pages/order/order.js`
   - `miniprogram/cloudfunctions/aiGateway/index.js`
   出现第三个文件、或两个文件缺任一个 → 立即停止，把 `git diff origin/main --stat` 完整原文贴出来，什么都别做。

## 相1 接合历史

4. 跑 `git reset --soft origin/main`。
5. 紧接着跑 `git reset`（不带参数）。这两步不动工作区文件，只动 HEAD 和索引。

## 相2 语义复核

6. 实证 order.js 含 `safeDecodeUrlParam`（定义 + onLoad 里调用）和注释 `[任务N4-G10]`。
7. 实证 aiGateway/index.js 的 taskSubmit 内含 `createCollection(TASK_COLLECTION)` 自愈块和注释 `[任务N4-G10]`。
   缺任一项 → 停，贴 grep 输出原文。
8. `node --check miniprogram/pages/order/order.js` 和 `node --check miniprogram/cloudfunctions/aiGateway/index.js` 都必须过。
9. 两个文件内 `?.` / `??` 零命中（grep 复查）。

## 相3 提交与推送

10. 只 add 这两个文件：
    `git add miniprogram/pages/order/order.js miniprogram/cloudfunctions/aiGateway/index.js`
11. **闸口2**：`git diff --cached origin/main --stat` 仍只许上面两个文件；`git status --short` 确认无其他暂存项。违者停，贴原文。
12. 提交：
    `git commit -m "[任务N4-G10] 首页拍照链fileID接收处安全解码（safeDecodeUrlParam）+ aiGateway taskSubmit对ai_tasks集合-502005自愈（createCollection+重试一次）"`
13. 推送（不带任何 force）：
    `git push origin HEAD:main`
14. 自报：`git rev-parse HEAD` 的 commit 号 + `git fetch && git log origin/main -1` 实证远端已到新 commit + 两文件 diff --stat 增删行数。

## 禁止清单

- 禁 `git push --force` / `--force-with-lease` / 任何历史重写。
- 禁删、禁改、禁提交 `.git_backup`（留保险，保持 untracked）。
- 禁 add 任何其他文件。
- 禁在闸口触发后继续尝试"绕过"。

## 异常处置

- push 被拒：贴完整输出原文停手（按流程推演不应发生）。
- 任何一步命令报错：贴完整报错原文停手，不自行换方案。

完成后回报：commit 号、push 回显、闸口两次输出、两文件 node --check 与可选链复查结果。
