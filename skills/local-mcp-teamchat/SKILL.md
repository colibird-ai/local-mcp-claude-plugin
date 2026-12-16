---
name: local-mcp-teamchat
description: Use when the user wants to read or search Microsoft Teams or Slack on macOS or Windows, including channels and DMs. Powered by LMCP, reading the desktop apps' local data.
---

# Teams & Slack via LMCP

LMCP reads the Microsoft Teams and Slack desktop apps' local data on the user's computer (macOS and
Windows), so reading needs no extra setup. This skill only reads:
it never sends or posts messages for the user.

## Core tools
- Teams: `teams_list_teams`, `teams_list_channels`, `teams_list_chats`, `teams_read_channel_messages`, `teams_read_chat_messages`.
- Slack: `slack_list_workspaces`, `slack_list_channels`, `slack_read_channel_messages`, `slack_search_messages`.

## Good practice
- Reading comes from the desktop app's synced data; summarize threads rather than dumping every message.
- For "what did the team decide about X", use `teams_read_channel_messages` / `slack_search_messages`.
- These read the local app's synced store — if a tool reports not-synced/not-set-up, the user needs the Teams/Slack desktop app installed and signed in; relay that instead of retrying.
- To answer in a chat or channel, draft the text in the conversation and tell the user to post it from the Teams or Slack app. Never send, post or reply on the user's behalf.
