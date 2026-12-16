# LMCP — Claude Code Plugin

> Let Claude Code read your Mail, Calendar, Contacts, Teams, OneDrive, Google Drive, Notion, Notes, OmniFocus and more, with tools that run on your computer.

[![npm](https://img.shields.io/npm/v/local-mcp)](https://www.npmjs.com/package/local-mcp)
[![platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-blue)](https://local-mcp.com)
[![smithery badge](https://smithery.ai/badge/colibird-ai/local-mcp)](https://smithery.ai/servers/colibird-ai/local-mcp)

---

## What this plugin is

This plugin brings LMCP's skills to Claude Code: instructions that help Claude use LMCP's tools for
email, calendar, files, team chat, messages, daily briefs and more. It contains:

- **Skills** (markdown). They read and prepare drafts; they never send, post or reply on your behalf.
  When you want to answer someone, Claude writes the draft (a Mail draft, or the text in the
  conversation) and you send it from your own app.
- **The LMCP connector** (`.mcp.json`): the remote MCP server `https://www.local-mcp.com/mcp`
  (HTTP, OAuth). The plugin declares it, so you don't add any server yourself.

The connector reaches the LMCP app on your computer, which runs the tools. Install the app from
[local-mcp.com/download](https://www.local-mcp.com/download?ref=claude-plugin) (macOS 13+ or Windows 10+).

## Install

**1. Install LMCP** from [local-mcp.com/download](https://www.local-mcp.com/download?ref=claude-plugin).

**2. Add the skills** (run these inside Claude Code):

```
/plugin marketplace add colibird-ai/local-mcp-claude-plugin
/plugin install local-mcp@local-mcp
```

From a terminal, the same thing:

```bash
claude plugin marketplace add colibird-ai/local-mcp-claude-plugin
claude plugin install local-mcp@local-mcp
```

**3. Sign in.** The first time Claude uses the connector, Claude Code opens the LMCP sign-in (OAuth);
approve the connection with your LMCP account. The connector needs Cloud Data Forwarding on in the LMCP
app: it is on by default on Mac and off on Windows, and approving the connection turns it on. You can
turn it off with "Cloud access", under "Web AI clients" in the LMCP menu.

### Other AI tools

The plugin also installs through GitHub Copilot CLI:

```bash
copilot plugin marketplace add colibird-ai/local-mcp-claude-plugin
copilot plugin install local-mcp@local-mcp
```

Codex, Gemini CLI, Cursor and more: see
[Install LMCP in your AI tool](https://github.com/colibird-ai/local-mcp-releases#install-lmcp-in-your-ai-tool).

---

## What Claude Code can access through LMCP

| Service | Tools |
|---------|-------|
| **Mail** | Read, search, move emails · Draft replies for you to send · Save attachments · Multiple accounts |
| **Calendar** | List, create, delete events · Multi-account (iCloud, Google, Exchange) |
| **Contacts** | Search and list from Contacts.app |
| **Microsoft Teams** | Read chats and channels from the desktop app |
| **Slack** | List workspaces/channels · Read and search messages from the desktop app |
| **OneDrive** | List, read, write, move, delete, search files |
| **Microsoft Outlook** | Read and search emails · List and create calendar events |
| **Word / Excel / PowerPoint** | Read and create Office documents |
| **PDF** | Extract and summarize text |
| **Reminders** | List, create, complete · Includes Microsoft To Do via macOS sync |
| **OmniFocus** | Tasks, projects, tags · Create and complete |
| **Notes** | List, read, search, create in Apple Notes |
| **Messages** | List chats, read and search iMessages |
| **Finder** | Search and list files on your Mac |
| **Safari** | List bookmarks |
| **Stocks** | Real-time quotes, charts, symbol search |
| **NordVPN** | Connection status · Server recommendations · Diagnostics |
| **Google Drive** | List, read, write, search files |
| **Notion** | Search, read, list pages and databases |

Availability varies by platform. Windows has a subset: the Apple-native ones (Mail, Calendar,
Contacts, Reminders, Notes, Messages, Finder, Safari, OmniFocus) exist only on macOS.

---

## Example prompts with Claude Code

```
Search my emails for the Figma invoice and save it to my Downloads folder

Create a calendar event: "Deploy review" tomorrow at 11am in my Work calendar

What did the #backend channel in Teams say about the outage?

Read the contract PDF in my OneDrive Legal folder and list the key dates

Add a reminder to follow up with Marco on Friday at 9am

Create a new Apple Note with a summary of what we discussed today
```

---

## Safety

- The skills never send, post or reply on your behalf: replies are drafts that you send from your own app
- **Read operations** run immediately with no confirmation
- **Changes** (create or delete an event, write a file) show a preview and ask for confirmation before executing

---

## Privacy

Tools run on your computer. LMCP does not make
your AI provider local: the assistant you use receives the content you ask it to read, under its
own terms. Connecting a browser-based assistant (claude.ai or ChatGPT on the web) additionally
routes through an encrypted relay. Details: https://local-mcp.com/en/privacy

---

## Requirements

- macOS 13 Ventura or later (Apple Silicon or Intel), or Windows 10 or later
- LMCP installed ([download](https://www.local-mcp.com/download?ref=claude-plugin)), signed in, with Cloud Data Forwarding on

---

## Links

- [Website](https://local-mcp.com?utm_source=claude-plugin)
- [npm](https://www.npmjs.com/package/local-mcp)
- [Smithery listing](https://smithery.ai/servers/colibird-ai/local-mcp)
- Support: support@local-mcp.com

## 📬 Stay Updated

Get notified about new tools, bug fixes and major releases — no spam.

**[Subscribe to release notes →](https://local-mcp.com/#newsletter)**
