# Schedurly

The social media scheduler built for AI agents. Your agent writes a native post for each network, schedules it with your approval and tracks how it performs.

These skills teach your agent how to do it well. Install all of them:

```
npx skills add schedurly/skills
```

Or just one:

```
npx skills add schedurly/skills --skill social-writing
```

They work in Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot and the other agents the [skills CLI](https://github.com/vercel-labs/skills) supports.

## The skills

| Skill | What your agent learns |
| --- | --- |
| [`social-writing`](skills/social-writing/SKILL.md) | How to write for each network, and how to turn one article or video into a week of native posts. Works without Schedurly |
| [`schedurly`](skills/schedurly/SKILL.md) | Connecting to Schedurly, its tools, and the rules for posting safely on someone's behalf |
| [`schedurly-posting`](skills/schedurly-posting/SKILL.md) | Saving drafts and scheduling posts with the right settings for each network |
| [`schedurly-media`](skills/schedurly-media/SKILL.md) | Reusing and uploading images and video, and matching files to networks |
| [`schedurly-campaigns`](skills/schedurly-campaigns/SKILL.md) | Content calendars, launch sequences and repurposing long content |
| [`schedurly-analytics`](skills/schedurly-analytics/SKILL.md) | Reading channel performance and writing honest reports |

## Connecting Schedurly

The `schedurly-*` skills use Schedurly's hosted MCP server. Add it to your agent as a streamable HTTP server:

```
https://mcp.schedurly.com
```

You sign in with your Schedurly account the first time your agent connects. You need a Schedurly plan with at least one connected channel. [Start at schedurly.com](https://schedurly.com).

Plugins for Claude Code, Gemini CLI and other agents that bundle these skills with the connection are in [schedurly/agents](https://github.com/schedurly/agents).

## Networks

Bluesky, DEV, Discord, Facebook, Ghost, Google Business Profile, Hashnode, Instagram, LinkedIn, Mastodon, Pinterest, Slack, Telegram, Threads, TikTok, Tumblr, Whop, WordPress, X and YouTube.

## License

[MIT](LICENSE)
