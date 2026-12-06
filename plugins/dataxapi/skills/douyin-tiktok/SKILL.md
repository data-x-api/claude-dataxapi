---
name: douyin-tiktok
description: Use when the user asks about Douyin (抖音, China's TikTok) or TikTok data - video search, video details and play counts, comments, creator profiles and their videos, hashtags, trending lists, Douyin keyword index (巨量算数), Xingtu (星图) creator rates - or asks how Douyin and TikTok differ. Fetches public data through the DataXAPI MCP server.
---

# Douyin and TikTok data

Douyin and TikTok are separate apps with separate content, accounts and IDs: Douyin serves mainland China, TikTok the rest of the world. A Douyin ID never works on a TikTok endpoint or the other way round. Pick the platform from the user's link or market, and ask if unclear.

## Endpoints to start from

Douyin (`douyin.*`):
- `douyin.videos.search`, `douyin.videos.get`, `douyin.videos.comments.list`, `douyin.comments.replies.list`
- `douyin.users.search`, `douyin.users.get`, `douyin.users.videos.list`
- `douyin.trends.list`, `douyin.videos.trending`, `douyin.hashtags.videos.list`
- `douyin.index.keywords.history` - keyword popularity over time (巨量算数)
- `douyin.xingtu.creators.search`, `douyin.xingtu.creators.rates.get` - creators and their listed rates on Xingtu

TikTok (`tiktok.*`):
- `tiktok.videos.search`, `tiktok.videos.get`, `tiktok.videos.comments.list`
- `tiktok.users.get`, `tiktok.users.videos.list`, `tiktok.hashtags.videos.list`, `tiktok.trends.list`
- `tiktok.creative_center.ads.top.list` and `tiktok.ads.search` - ads
- `tiktok.shop.products.search` and `tiktok.shop.products.reviews.list` - TikTok Shop

Check each with `describe` before calling; use `find` for anything else.

## Typical flows

- **Same product, two markets.** Search Douyin in Chinese and TikTok in the local language, take the top videos from each, compare views, likes and comment themes side by side.
- **A video's comments.** Give the share link as `url` to the matching `videos.comments.list`; page with `cursor` until the user's sample size is reached.
- **Creator shortlist.** `users.search` or `xingtu.creators.search` -> `users.videos.list` -> engagement per video.

State the number of calls and the most it can cost before starting.
