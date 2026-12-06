# DataXAPI plugin for Claude

Public social media data in Claude, Claude Code and Cowork: posts, comments, creators, trending lists and video transcripts from RedNote (Xiaohongshu), Douyin, WeChat Official Accounts and Channels, Weibo, Bilibili, Zhihu, Kuaishou, TikTok, YouTube, X, Instagram, Reddit and more.

在 Claude 里直接取小红书、抖音、微信公众号、视频号、微博、B 站、知乎、快手，以及 TikTok、YouTube、X、Instagram 等平台的公开数据。

## Install

Claude Code:

```
/plugin install dataxapi --marketplace data-x-api/claude-dataxapi
```

(Older versions: `/plugin marketplace add data-x-api/claude-dataxapi`, then `/plugin install dataxapi@dataxapi`.)

Then run `/mcp`, pick `dataxapi` and sign in (email code; new accounts get a free trial of up to 333 calls, no card).

Claude.ai and Claude Desktop without the plugin: Settings > Connectors > Add custom connector, URL `https://api.dataxapi.com/mcp?ch=claude-dir`.

## What is inside

The plugin is in [`plugins/dataxapi`](plugins/dataxapi): the remote MCP server (`find`, `describe`, `call`, `read_more`, `account`) and seven skills for common tasks. See its [README](plugins/dataxapi/README.md) for what it sends, pricing and privacy.

Pay per call; failed calls are not charged. Website: https://dataxapi.com/?ref=claude-dir · Docs: https://dataxapi.com/docs/?ref=claude-dir

License: MIT · Security: [SECURITY.md](plugins/dataxapi/SECURITY.md)
