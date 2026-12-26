# English Flashcards（英语闪卡）

Leon 的个人英语闪卡，词库每日自动同步自他的 `english-plan` 学习计划笔记。

- **在线地址**: https://sddzyxcbs.github.io/english-flashcards/
- 一次一张大卡片：点按翻面看释义，右滑「认识」/ 左滑「不认识」（也可点按钮），不认识的卡会插回队里重练，结尾有结算和"只练待巩固"。
- 牌组：🔥 今日复习（按 SRS 到期日筛，打开页面时实时计算）、📚 全部已学、以及每一天的 5 词。
- `data.js` 由 `tools/build_data.py` 从 `~/.hermes/notes/english-plan/` 的 words.json + state.json 生成，每天 21:00 课程存档 cron 顺带重建并推送。**不要手改 data.js**。
- 网页练习是只读的：不会回写 Telegram 学习计划里的 SRS 进度（那份进度以 Telegram 复习为准）。