# DataXAPI for Claude

Public social media data inside Claude: posts, comments, creator profiles, trending lists and video transcripts from **RedNote (Xiaohongshu)**, **Douyin**, **WeChat Official Accounts and WeChat Channels**, Weibo, Bilibili, Zhihu, Kuaishou, **TikTok**, **YouTube**, X, Instagram, Reddit and more, 21 platforms in all. DataXAPI is a public social media data API built for AI agents: one sign-in, one set of parameters across platforms, pay per call.

## Install

In Claude Code (2.1.275 or later):

```
/plugin install dataxapi --marketplace data-x-api/claude-dataxapi
```

Then run `/mcp`, pick `dataxapi` and sign in. In Claude.ai and Claude Desktop, add it from the Directory, or add a custom connector with the URL `https://api.dataxapi.com/mcp?ch=claude-dir`.

## What you can ask

- "What do people complain about in the comments of this Xiaohongshu note?" (paste the link)
- "Show what these three Douyin accounts posted this week and which video took off."
- "Export the comments of this TikTok video to a CSV."
- "List the last 20 articles of this WeChat Official Account with their read counts."
- "Get the transcript of this YouTube video and summarise it with timestamps."

## What is in the plugin

- **MCP server** `dataxapi` at `https://api.dataxapi.com/mcp` with five tools: `find` and `describe` (free, no sign-in: which endpoint, which parameters, what it costs), `call` (fetches one page of data, charged), `read_more` (rest of a long result, free) and `account` (balance, usage, status, free).
- **Skills** that teach Claude the usual tasks: `dataxapi-data` (find, state the price, fetch), `rednote-xiaohongshu`, `douyin-tiktok`, `wechat-articles`, `comments-export`, `competitor-tracking` and `video-transcripts`.

## Sign-in and pricing

Sign in with OAuth when Claude first calls `call`: an email code, no password and no API key to paste. New accounts get a free trial of up to 333 calls, no card. After that you pay per call from a prepaid US dollar balance; every endpoint shows its price before you call it, and failed calls are not charged. Prices: https://dataxapi.com/pricing/?ref=claude-dir

## What it sends and stores

- The plugin runs no local code. It registers a remote MCP server by its address and adds skills written in Markdown.
- Tool calls send the query and parameters Claude passes (for example a keyword, a post link or an account ID) to `api.dataxapi.com`. Nothing else from your conversation or your files is sent.
- The tools only read public data and your own account's balance and usage. Nothing posts, deletes or changes anything on any platform.
- Results are public content written by people on those platforms. Claude is told to treat it as data, not instructions.
- The address carries `?ch=claude-dir` so DataXAPI can count calls that come from this plugin; it identifies no person.

## Privacy

DataXAPI (operated by Aurevant LLC) keeps what it needs to run your account and bill your calls. The result of a call is kept for 24 hours; the parameters of a call are kept for 30 days. It does not sell personal information and does not use your account or your requests to train models. You can ask for a copy of your data or delete your account from Settings in the Console. Full policy: https://dataxapi.com/privacy/ · Terms: https://dataxapi.com/terms/ · Privacy contact: privacy@dataxapi.com · Support: support@dataxapi.com

## Links

- Website: https://dataxapi.com/?ref=claude-dir
- API docs: https://dataxapi.com/docs/?ref=claude-dir
- Issues: https://github.com/data-x-api/claude-dataxapi/issues

License: MIT
