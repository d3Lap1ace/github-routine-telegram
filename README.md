# github-routine-telegram

每日定时抓取 GitHub 近 7 天新晋高星仓库 Top 10,翻译成中文后推送到 Telegram。

由 GitHub Actions 调度,纯 Python 标准库实现(翻译可选,依赖 `anthropic`)。

## 工作原理

- 每天 **北京时间 08:30**(UTC 00:30,cron `30 0 * * *`)自动运行,也可在 Actions 页手动触发。
- 通过 GitHub Search API 查询「最近 7 天创建、star 最多」的前 10 个仓库。
- 若配置了 `ANTHROPIC_API_KEY`,用 Claude 把仓库描述批量翻译成简体中文(一次 API 调用);未配置则保留英文原文。
- 通过 Telegram Bot `sendMessage` 推送到指定 chat。

## 消息样例

```
📈 GitHub 每日热点 · 2026-06-13
近 7 天新晋高星仓库 Top 10

1. owner/repo  ⭐ 3,210  · Python
   一句话描述…
2. ...
```

## 配置

在仓库 `Settings → Secrets and variables → Actions → New repository secret` 添加:

| Secret | 必需 | 说明 |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | ✅ | BotFather 给出的 bot token |
| `TELEGRAM_CHAT_ID` | ✅ | 目标 chat / 频道的数字 ID |
| `ANTHROPIC_API_KEY` | ⬜️ | 设置后启用中文翻译;缺失则推送英文原文 |

`GITHUB_TOKEN` 使用 Actions 内置 token,无需手动配置。

配好后到 **Actions → Daily GitHub Trending → Run workflow** 手动触发一次即可验证。

## 本地运行

```bash
export TELEGRAM_BOT_TOKEN=...   # 必需
export TELEGRAM_CHAT_ID=...     # 必需
export ANTHROPIC_API_KEY=...    # 可选,启用翻译需先 pip install anthropic
python scripts/fetch_trending.py
```

## 测试

```bash
python scripts/test_fetch_trending.py
```

## 结构

| 文件 | 作用 |
|---|---|
| `scripts/fetch_trending.py` | 抓取 → 翻译 → 推送 |
| `scripts/test_fetch_trending.py` | 消息格式化单元测试 |
| `.github/workflows/daily-trending.yml` | 定时调度 |
