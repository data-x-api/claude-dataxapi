---
name: wechat-articles
description: Use when the user wants WeChat data - an Official Account's (公众号) article history, an article's full text, read and like counts, comments, searching articles or accounts by keyword, trending articles, or WeChat Channels (视频号) videos and comments. No WeChat login or QR scan needed. Fetches public data through the DataXAPI MCP server.
---

# WeChat Official Accounts and Channels

WeChat content is not reachable by normal web search. DataXAPI returns it without a WeChat login or QR scan.

## Endpoints to start from

- `wechat_mp.accounts.search`, `wechat_mp.accounts.get` - find an Official Account
- `wechat_mp.accounts.articles.list` - an account's published articles, newest first
- `wechat_mp.articles.get` and `wechat_mp.articles.full.get` - one article; the full text version returns the body
- `wechat_mp.articles.metrics` - reads, likes and shares of an article
- `wechat_mp.articles.comments.list` - comments under an article
- `wechat.posts.search` - search articles by keyword across accounts
- `wechat_mp.articles.trending` - trending articles
- `wechat_channels.videos.search`, `wechat_channels.users.videos.list`, `wechat_channels.videos.comments.list` - WeChat Channels

Confirm parameters and price with `describe`; use `find` for anything else.

## Typical flows

- **Export an account's history.** `accounts.search` -> `accounts.articles.list` page by page -> for each article, `articles.full.get` if the user wants the text. Offer a Markdown or CSV file with title, date, link and figures. Count the pages first and state the most it can cost.
- **Which articles did well?** `accounts.articles.list` -> `articles.metrics` for each -> sort by reads.
- **Topic research.** `wechat.posts.search` with Chinese keywords -> read the top articles -> summarise with links.
