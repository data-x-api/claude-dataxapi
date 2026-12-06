---
name: video-transcripts
description: Use when the user wants the transcript or subtitles of a video - YouTube (including when YouTube blocks transcript requests from cloud servers), TikTok, Douyin, RedNote (Xiaohongshu), WeChat Channels or Bilibili - to summarise, translate, quote or search it. Fetches transcripts through the DataXAPI MCP server.
---

# Video transcripts

## Steps

1. From the video link, pick the platform's transcript endpoint: `youtube.videos.transcript.get`, `tiktok.videos.transcript.get`, `douyin.videos.transcript.get`, `xiaohongshu.videos.transcript.get`, `wechat_channels.videos.transcript.get`. For others, `find` "<platform> transcript".
2. `describe` it: some transcript endpoints are charged per minute of video. Tell the user the price for this video's length before calling.
3. `call` with the link as `url`. A long transcript is cut at 20 KB; get the rest with `read_more` (free).
4. Do what the user asked: summary with timestamps, translation (Chinese videos -> English is common), quotes, or a search for a term. Keep the original language next to any translation of a quote.

For many videos (a channel's latest uploads), list them first with the account videos endpoint, then fetch transcripts one by one within a budget the user agrees to.
