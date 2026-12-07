# 变更记录

- 2026-12-07 — What: 7 篇「广播」文章的 Markdown 文件名与 front matter `title` 改为 `broadcast-*` / `Broadcast-*`；另 19 篇中文标题文章只把 front matter `title` 译为英文，文件名与 URL 保持不变；README.md 重新生成。 | Why: 中文文件名在 Git 中显示为八进制转义、难以辨认；中文标题在 feed 和文章列表中不利于阅读。 | Who: 用户提出 -> 助手（dsh）执行。 | When: 2026-12-07. | Where: `_posts/` 下 26 个文件，`README.md`。 | How: `git mv` 重命名 + 手工编辑 front matter + `python3 scripts/generate_readme.py`；影响范围：7 个旧 URL（`/2026/MM/DD/广播-*.html`）失效，RSS 中这 7 条记录的 id 改变、阅读器可能当作新文章；验证：容器内 `jekyll build` 通过，feed 10 条标题均无中文，站内 237 条链接 0 失效；回滚：`git revert` 本次合并提交。
