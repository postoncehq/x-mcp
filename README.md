<p align="center"><img src=".github/cover.png" alt="X (Twitter) MCP server for Claude, ChatGPT, Cursor and Codex" width="100%"></p>

# X (Twitter) MCP Server

X (Twitter) MCP server for Claude, ChatGPT, Cursor and Codex. Your AI agent can write, publish and schedule tweets (X posts) with images, a GIF or a video through X's official API. There's no scraping, no browser automation and no X developer app to set up.

It runs on [PostOnce](https://postonce.to?utm_source=github&utm_campaign=x-mcp)'s hosted MCP server and comes with Twitter writing skills, so your agent knows what a good tweet looks like before it posts one.

**[Start free for 7 days, no card →](https://postonce.to?utm_source=github&utm_campaign=x-mcp)** ![Used by thousands of creators](https://img.shields.io/endpoint?url=https%3A%2F%2Fpostonce.to%2Fapi%2Fpublic-stats%2Fbadge&style=flat-square)

[![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=x-mcp) [![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=x-mcp) [![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logoColor=white&logo=claude)](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=x-mcp) [![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=x-mcp) [![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logoColor=white&logo=cursor)](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=x-mcp) [![Gemini CLI](https://img.shields.io/badge/Gemini_CLI-8E75B2?style=for-the-badge&logoColor=white&logo=googlegemini)](https://postonce.to/integrations/gemini?utm_source=github&utm_campaign=x-mcp) [![Grok](https://img.shields.io/badge/Grok-000000?style=for-the-badge&logoColor=white&logo=x)](https://postonce.to/integrations/grok?utm_source=github&utm_campaign=x-mcp) [![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logoColor=white&logo=n8n)](https://postonce.to/integrations/n8n?utm_source=github&utm_campaign=x-mcp) [![Make](https://img.shields.io/badge/Make-6D00CC?style=for-the-badge&logoColor=white&logo=make)](https://postonce.to/integrations/make?utm_source=github&utm_campaign=x-mcp) [![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logoColor=white&logo=zapier)](https://postonce.to/integrations/zapier?utm_source=github&utm_campaign=x-mcp) [![Any MCP client](https://img.shields.io/badge/Any_MCP_client-1D4ED8?style=for-the-badge&logoColor=white)](https://postonce.to/integrations/mcp?utm_source=github&utm_campaign=x-mcp)

```
You:    Turn this changelog into a tweet and post it tomorrow at 10am.
Claude: Drafted it with the x-tweet-generator skill: 241 characters, the
        change in line 1, no hashtags, the link at the end.
        Scheduled on PostOnce for Wed 10:00 on @acme.
```

Full setup guide with examples: [postonce.to/mcp/x](https://postonce.to/mcp/x?utm_source=github&utm_campaign=x-mcp)

## What hosted PostOnce handles for you

| | |
| --- | --- |
| Approved platform apps | No developer app or platform review on your side. Connect your accounts and post. |
| Official APIs | Every post goes through each platform's official API. No scraping, no browser automation. |
| Retries | Temporary platform errors retry on their own, without posting twice. |
| Status per platform | Each post shows its status and live link on every platform. |

## What you can do

| Ask your agent to | How it works |
| --- | --- |
| Publish a tweet now (up to 280 characters, or 4,000 if the account had X Premium when you connected it) | `create_post` on your connected X account |
| Schedule a tweet for later | `create_post` with `publish_at` |
| Post up to 4 images, or 1 GIF, or 1 video (up to 20 minutes without Premium) | `create_upload_url`, upload, then `create_post` with `media` |
| Publish a thread | `create_post` with the first tweet as `content` and up to 25 more in `comments`, in order |
| Save a draft to finish later | `create_draft` |
| Check whether a tweet went out, and get its URL | `get_post` |
| Change or cancel a scheduled tweet | `update_post`, `cancel_post` |
| Post the same thing to X and other platforms | Add more targets to `create_post` (LinkedIn, Instagram, TikTok, YouTube, Threads, Facebook, Pinterest, Bluesky) |

Not supported: replying to other people's posts, quote posts, polls, reading your timeline or mentions, analytics, DMs, and editing or deleting tweets that are already published. Text over the character limit is cut off, not rejected, so keep each post within it. This server publishes; it doesn't browse X for you.

## What the server's tools can do

The hosted PostOnce MCP server (`https://postonce.to/mcp`) has tools that change things on your accounts. Your agent uses them only when you ask:

- **Publish and schedule:** `create_post` and `publish_post` publish a post now or at a scheduled time on the social accounts you choose.
- **Change or cancel:** `update_post` changes a scheduled post, `cancel_post` cancels it before it goes out, and `update_draft` edits a saved draft.
- **Automate:** `create_workflow`, `update_workflow` and `delete_workflow` set up, change and delete automatic crossposting rules.
- **Change access:** `delete_account` disconnects a social account from PostOnce and clears its saved sign-in. Posts already published stay on the platform.

The other tools only read: accounts, posts, drafts, media and analytics. The server can't send direct messages, make payments or delete posts that are already live on a platform.

## Setup (about a minute)

You need a [PostOnce account](https://postonce.to?utm_source=github&utm_campaign=x-mcp) (free for 7 days, no card) with your X account connected. Any X account works.

**Claude (claude.ai and desktop) and ChatGPT:** add a custom connector with the URL below and sign in with PostOnce. No API key.

```
https://postonce.to/mcp
```

Step-by-step: [Claude](https://postonce.to/integrations/claude?utm_source=github&utm_campaign=x-mcp) · [ChatGPT](https://postonce.to/integrations/chatgpt?utm_source=github&utm_campaign=x-mcp)

**Claude Code:** install the plugin. It adds the MCP connection and the skills together, and the first time it connects your browser opens to sign in with PostOnce. No API key.

**Cursor:** install the plugin, then click **Connect** next to `postonce` in Cursor's MCP settings and sign in with PostOnce. No API key.

**Codex:** install the plugin, then run `codex mcp login postonce` and sign in with PostOnce in the browser. No API key.

```bash
# Claude Code
claude plugin marketplace add postoncehq/plugins
claude plugin install x-mcp@postoncehq
```

Step-by-step: [Claude Code](https://postonce.to/integrations/claude-code?utm_source=github&utm_campaign=x-mcp) · [Codex](https://postonce.to/integrations/codex?utm_source=github&utm_campaign=x-mcp) · [Cursor](https://postonce.to/integrations/cursor?utm_source=github&utm_campaign=x-mcp)

**Any other MCP client:** point it at `https://postonce.to/mcp` (Streamable HTTP) and sign in with PostOnce when it asks. Clients without OAuth can send the header `Authorization: Bearer <your PostOnce API key>` instead (API keys are in [PostOnce preferences](https://postonce.to/dashboard/preferences?utm_source=github&utm_campaign=x-mcp) and need a paid plan).

## Skills included

| Skill | What it does |
| --- | --- |
| [`x-tweet-generator`](skills/x-tweet-generator/SKILL.md) | Writes single tweets in your voice: a first line that earns the stop, one idea, within 280 characters (or 4,000 for Premium accounts). |
| [`x-thread-generator`](skills/x-thread-generator/SKILL.md) | Turns a topic, blog post or transcript into a 5–15 post Twitter thread, then publishes it as a thread, one long post or standalone tweets. |
| [`x-bio-generator`](skills/x-bio-generator/SKILL.md) | Writes a 160-character X (Twitter) bio, display name and pinned tweet idea for you to paste into your profile. |
| [`x-tweet-formatter`](skills/x-tweet-formatter/SKILL.md) | Formats tweets: line breaks, Unicode bold and italic (with their accessibility and search costs), and splitting text that's over the limit. |
| [`x-content-calendar`](skills/x-content-calendar/SKILL.md) | Plans 1–4 weeks of tweets from your goals or a source you want to repurpose, drafts each one and schedules them on approval. |
| [`postonce`](skills/postonce/SKILL.md) | Publishing workflow: pick the right account, upload media, schedule, and confirm the post actually went live. |

## FAQ

**Is there an official X (Twitter) MCP server?**
This server uses X's official API through PostOnce, with the OAuth permissions you grant when you connect. You don't need your own X API access.

**Can Claude post tweets?**
Yes, once it's connected to an MCP server that can publish, like this one. Claude writes the tweet, then calls `create_post`. It can post now or schedule for later.

**Is it safe for my X account?**
Yes. Tweets go through X's official API with the permissions you grant when you connect. There's no scraping and no browser session, and you can revoke access any time.

**Do I need an X developer account or API key?**
No. PostOnce holds the X API access; you just connect your account.

**Can it post Twitter threads?**
Yes. `create_post` publishes the first tweet and then up to 25 more as a reply chain, in order. The `x-thread-generator` skill writes the thread, and can also turn it into one long post if your account has X Premium, or standalone tweets over several days.

**Can it post long tweets?**
Yes, up to 4,000 characters if your account had X Premium (blue check) when you connected it to PostOnce. Otherwise the limit is 280. If you subscribe to Premium later, reconnect the account.

**Is it free?**
The skills and this repo are free and MIT-licensed. Publishing runs through a PostOnce account, which you can try free for 7 days without entering a card. After that, see [pricing](https://postonce.to/pricing?utm_source=github&utm_campaign=x-mcp).

## Data and privacy

- The posts, captions and media you ask your agent to publish are sent to PostOnce and on to the platforms you choose. Nothing is published without a request from you.
- Media files you upload go straight to PostOnce's file storage through a short-lived signed upload link, then publish from there. Uploaded media is publicly reachable so the platforms can fetch it.
- PostOnce stores your posts, media and connected account names so it can schedule them and show your publishing history. You can disconnect accounts and revoke access at any time in [PostOnce preferences](https://postonce.to/dashboard/preferences?utm_source=github&utm_campaign=x-mcp).
- The skills themselves run in your agent and send nothing anywhere else.

Full details: [privacy policy](https://postonce.to/privacy-policy?utm_source=github&utm_campaign=x-mcp) · [terms](https://postonce.to/tos?utm_source=github&utm_campaign=x-mcp).

## Other platforms

The same connection posts everywhere PostOnce supports. Platform repos with their own skills:
[LinkedIn MCP](https://github.com/postoncehq/linkedin-mcp) · [Instagram MCP](https://github.com/postoncehq/instagram-mcp) · [TikTok MCP](https://github.com/postoncehq/tiktok-mcp) · [YouTube MCP](https://github.com/postoncehq/youtube-mcp) · [Facebook MCP](https://github.com/postoncehq/facebook-mcp) · [Threads MCP](https://github.com/postoncehq/threads-mcp) · [Bluesky MCP](https://github.com/postoncehq/bluesky-mcp) · [Pinterest MCP](https://github.com/postoncehq/pinterest-mcp)

## License

MIT. See [LICENSE](LICENSE).
