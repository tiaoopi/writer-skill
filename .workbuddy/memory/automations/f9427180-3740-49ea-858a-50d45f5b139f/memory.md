# Automation Sync Memory (f9427180)

## 2026-10-14 06:00
- 运行 sync_skills.py 同步 4 个技能（image-tweet-writer, tweet-rewriter, tweet-writer, wechat-article-to-poster）。
- 结果：全部无变化，仓库无改动，跳过 commit/push。成功，无需补推。

## 2026-10-15 06:37
- 运行 sync_skills.py 同步 4 个技能（image-tweet-writer, tweet-rewriter, tweet-writer, wechat-article-to-poster）。
- 结果：全部无变化，仓库无改动，跳过 commit/push。成功，无需补推。

## 2026-10-16 07:57
- 发现新技能 reverse-engineer-anything（本地共 5 个技能）。
- GitHub：5 个技能全部有变化，commit f9cc40b（16 files, +1145）已成功推送到 origin/main（tiaoopi/writer-skill）。
- 资料库：sync_library.py 的 SYNC_SKILLS 白名单原本只含 4 个技能，已把 reverse-engineer-anything 加入白名单（脚本已修改）；4 个旧技能无变化跳过，新技能新建上传成功（节点 kI8vDHhh47jHIHdbqJWB2M）。
- 两步均一次成功，无需补推/沙箱外重跑。

## 2026-10-17 06:34
- sync_skills.py：5 个技能全部无变化，仓库无改动，跳过 commit/push。成功。
- sync_library.py：tweet-writer、tweet-rewriter、image-tweet-writer 3 个覆盖更新成功；wechat-article-to-poster、reverse-engineer-anything 无变化跳过。沙箱内一次成功。

## 2026-10-18 09:26
- sync_skills.py：image-tweet-writer 有变化，其余 4 个无变化。commit c4d9e89（3 files, +8/-3）已成功推送到 origin/main（tiaoopi/writer-skill）。
- sync_library.py：image-tweet-writer 覆盖更新成功（节点 O4fvjn2BdBF30i3lgYMmav），其余 4 个无变化跳过。沙箱内一次成功。

## 2026-10-19 06:33
- sync_skills.py：5 个技能内容均无变化，但 README 生成时间戳导致仓库有改动，commit cfdca3d 创建成功；沙箱内 git push 卡死 10+ 分钟（连代理可达但仍挂起），手动停止。
- 补推教训：`-c credential.helper=helper-selector` 会挂起（非有效 helper）；直接用仓库默认配置（GCM + 7890 代理）+ `GIT_TERMINAL_PROMPT=0 GCM_INTERACTIVE=Never`，沙箱外一次成功（c4d9e89..cfdca3d main -> main）。
- sync_library.py：5 个技能全部无变化跳过。沙箱外一次成功。

## 2026-10-20 07:29
- sync_skills.py：5 个技能均无变化，但 README 时间戳 + 新增 .workbuddy/memory/2026-10-19.md 导致仓库有改动，commit 745c30f 创建成功；沙箱内 push 再次挂起 10 分钟，手动停止。
- 按昨日教训沙箱外直接 `git push origin main`（默认 GCM + 7890 代理）一次成功（cfdca3d..745c30f main -> main）。
- sync_library.py：5 个技能全部无变化跳过。沙箱内一次成功。
- 结论固化：沙箱内 git push 必挂起，本自动化后续遇 push 直接走沙箱外补推，无需等待。

## 2026-10-23 08:13
- sync_skills.py：5 个技能均无变化，仅 README 时间戳改动，commit c0da096 创建成功；脚本内置 push 失败（代理 127.0.0.1:7890 连不上）。
- 新情况：本机代理软件（7890）未运行，但 github.com 直连可通（curl 200）。代理配置在 ~/.gitconfig 的 `http.https://github.com.proxy`（URL 作用域），普通 `-c http.proxy=` 覆盖不掉，须用 `git -c http.https://github.com.proxy= push origin main`。沙箱外一次推送成功（745c30f..c0da096）。
- sync_library.py：5 个技能全部无变化跳过。沙箱内一次成功。

## 2026-10-24 06:43
- sync_skills.py：5 个技能内容均无变化（README 表内容未变），仅记忆文件改动，commit a5536cd 创建成功；沙箱内 push 照例挂起（1m49s 后手动停止）。
- 沙箱外 `git push origin main` 一次成功（c0da096..a5536cd main -> main）。
- sync_library.py：5 个技能全部无变化跳过，沙箱内一次成功。
- 经验延续：沙箱内 push 必挂起，遇到直接停止并在沙箱外补推，不要等待。

## 2026-12-08 22:45
- sync_skills.py：5 个技能内容均无变化（README 表未变），仅遗留记忆文件改动触发 commit c9daae4（2 files, +11）；内置 push 因代理 7890 未运行快速失败（2s，未挂起，好于历史挂起）。
- 补推：沙箱外探测 proxy7890=000 / direct=200；默认配置 push 失败后，用 `git -c http.https://github.com.proxy= push origin main`（清空 URL 作用域代理走直连）+ `GIT_TERMINAL_PROMPT=0 GCM_INTERACTIVE=Never` 一次成功（a5536cd..c9daae4 main -> main）。最终 worktree clean，main 与 origin/main 一致。
- sync_library.py：5 个技能全部无变化跳过，沙箱内一次成功（LIB_EXIT=0），无需沙箱外重跑。
- 新经验：代理软件未运行时，沙箱内全网不可达（curl 000），沙箱外直连 200；补推最稳做法是「先探测 → 默认 push → 失败则清空 `http.https://github.com.proxy` 走直连」，用 `timeout 90` 包裹脚本可避免内置 push 无限挂起。

## 2026-12-09 07:12
- sync_skills.py：5 个技能内容均无变化，仅新增 .workbuddy/memory/2026-12-08.md（+ README）触发 commit 1a08dda（2 files, +13）；内置 push 因代理 7890 未运行快速失败（约 6s，未挂起）。
- 补推：沙箱外探测 proxy7890=000 / direct=200；用 `GIT_TERMINAL_PROMPT=0 GCM_INTERACTIVE=Never git -c http.https://github.com.proxy= push origin main` 一次成功（c9daae4..1a08dda main -> main）；校验 worktree clean、main 与 origin/main 一致。
- sync_library.py：5 个技能全部无变化跳过，沙箱内一次成功（LIB_EXIT=0），无需沙箱外重跑。
- 可直接沿用上次固化的补推流程，无需 extra 探测之外的额外尝试。

## 2026-12-11 06:07
- sync_skills.py：5 个技能内容均无变化，仅新增 .workbuddy/memory/2026-12-09.md + memory.md 改动触发 commit c2d3576（2 files, +11）；内置 push 因代理 7890 未运行快速失败（约 3s，未挂起）。
- 补推：沙箱外探测 proxy7890=000 / direct=200；清空 URL 作用域代理直连。首次 push 遇 21s 超时 / Connection reset（瞬时抖动），`git ls-remote` 直连正常（remote HEAD 仍 1a08dda）；重试一次后 push 成功（1a08dda..c2d3576 main -> main）。校验 worktree clean、local==origin/main==c2d3576。
- 新经验：直连 push 偶发瞬时超时/reset，勿急着重试多次；先用 `git -c http.https://github.com.proxy= -c http.proxy= ls-remote origin HEAD` 验证读通道正常，再重试 push 通常即成功。
- sync_library.py：5 个技能全部无变化跳过，沙箱内一次成功（LIB_EXIT=0），无需沙箱外重跑。

## 2026-12-12 08:05
- sync_skills.py：5 个技能内容均无变化，仅新增 .workbuddy/memory/2026-12-11.md 触发 commit a662898（2 files, +11）；内置 push 因代理 7890 未运行快速失败（约 3s，未挂起）。
- 补推：沙箱外 proxy7890=000 / direct 抖动（时 200 时 000）；`ls-remote` 读通道正常（remote HEAD c2d3576），直连 push 前两次连接 21s 超时，第 3 次成功（c2d3576..a662898 main -> main）。校验 worktree clean、local==origin/main==a662898。
- sync_library.py：5 个技能全部无变化跳过，沙箱内一次成功（LIB_EXIT=0），无需沙箱外重跑。
- 新经验：本机直连极不稳定时 write 通道会连续超时，`ls-remote` 通不代表 push 立即通；清空 URL 作用域代理后循环重试约 3 次通常成功。代理 7890 持续未运行，继续走直连。
