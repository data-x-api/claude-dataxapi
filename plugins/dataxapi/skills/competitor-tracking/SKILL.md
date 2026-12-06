---
name: competitor-tracking
description: Use when the user wants to track what competitor or benchmark accounts posted and how it performed - on Douyin, RedNote (Xiaohongshu), WeChat Official Accounts, WeChat Channels, TikTok, YouTube, Instagram or X - over a day, a week or a month, and which posts stood out. Fetches public posts through the DataXAPI MCP server.
---

# Competitor and benchmark account tracking

## Steps

1. **List the accounts.** For each, get the platform and its ID: from a profile link (`url`), or with `<platform>.users.search` / `wechat_mp.accounts.search`.
2. **Fetch recent posts** with the platform's account posts endpoint: `douyin.users.videos.list`, `xiaohongshu.users.notes.list`, `wechat_mp.accounts.articles.list`, `wechat_channels.users.videos.list`, `tiktok.users.videos.list`, `youtube.channels.videos.list`. One page usually covers the last 10-30 posts; stop paging once posts are older than the period asked about.
3. **State the cost first**: accounts x pages x price per page, from `describe`.
4. **Report** per account: number of posts in the period, the median and best engagement (likes, comments, shares, views or reads as the platform gives them), and the top 3 posts with links and a one-line note on why they worked. Then one cross-account section: topics or formats that worked for more than one account.

For a repeat check later, keep the table of post IDs already seen so only new posts are fetched next time.
