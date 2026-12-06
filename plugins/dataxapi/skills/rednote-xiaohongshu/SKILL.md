---
name: rednote-xiaohongshu
description: Use when the user asks about RedNote / Xiaohongshu (小红书) content - searching notes by keyword, reading a note and its comments, a creator's notes and followers, trending topics, keyword popularity, or PGY (蒲公英) creator figures - for market research, product feedback or competitor checks. Fetches public data through the DataXAPI MCP server.
---

# RedNote (Xiaohongshu) research

Xiaohongshu has no public API for this. Through DataXAPI the user needs no Xiaohongshu account, cookie or login, only a DataXAPI sign-in.

## Endpoints to start from

Confirm price and parameters with `describe` before the first `call`:

- `xiaohongshu.notes.search` - notes for a keyword (Chinese keywords give far better results: translate "camping gear" to "露营装备")
- `xiaohongshu.notes.get` - one note's full text, images, likes, saves, comments count; takes an ID or a share link
- `xiaohongshu.notes.comments.list` and `xiaohongshu.comments.replies.list` - comments under a note and replies under a comment
- `xiaohongshu.users.get`, `xiaohongshu.users.notes.list` - a creator's profile and posts
- `xiaohongshu.trends.list`, `xiaohongshu.keywords.related` - what is trending and related search words
- `xiaohongshu.pgy.creators.search` and other `xiaohongshu.pgy.*` - PGY creator figures for influencer selection

If none fits, use `find` with the need in plain words.

## Typical flows

- **What do people say about a product?** `notes.search` for the product name -> pick the 5-10 notes with the most comments -> `notes.comments.list` on each -> group comments into praise, complaints, questions and buying intent, quoting a few in Chinese with an English gloss.
- **Is a topic growing?** `trends.list` and `keywords.related`, then `notes.search` sorted by newest to see recent volume.
- **Check a creator.** `users.get` -> `users.notes.list` -> likes and comments per note over time.

Tell the user the expected number of calls and the most it can cost before starting. Results are public posts; leave personal details out of summaries unless the user needs the account name.
