# Posteady

Connect Google Antigravity to **Posteady** to draft, schedule, publish, and analyze social media posts across Threads, Instagram, X (Twitter), LinkedIn, TikTok, YouTube, and Facebook directly from your workspace.

## Prerequisites

- A [Posteady](https://www.posteady.com) account on the **Scheduler plan or above**.
  - Analytics, comments, direct messages, mentions, and saved replies require **Creator or above** (X DMs require **Pro or above**).
- Connected social media accounts in your Posteady workspace (or generate an account connection link directly from chat).

## Authentication

No API keys or manual environment variables are required. Posteady's hosted MCP server (`https://www.posteady.com/api/mcp`) supports **OAuth 2.1 with PKCE and Dynamic Client Registration (RFC 7591)** across both local Antigravity surfaces (App, CLI, IDE) and Remote Agents.

After installing the plugin, sign in once:

1. In Antigravity CLI, run `/plugin`, expand **posteady** under **Installed**, and choose **Sign in**. In the Antigravity App, open **Customizations → Installed → MCP Servers** and click **Authenticate** next to **posteady**.
2. Sign in to Posteady in your browser, review your workspace, and click **Allow**.
3. Antigravity shows an authorization code. Copy it and paste it back into Antigravity.

You only do this once on each computer. Antigravity keeps the connection going on its own; sign in again only if you haven't used Posteady from Antigravity for 30 days, signed out, or revoked access.

You can revoke access anytime from Posteady **Settings → AI agent connections**.

## What's Included

### Remote MCP Server (`posteady`)

- **Publishing & Scheduling**: Publish immediately, schedule single or batch posts, use posting-schedule slots (`next_free_slot`), create recurring series, save drafts, and manage auto-reposts.
- **Multi-Channel Content**: Adapt a single source into persona-matched posts for each channel, generate carousels and post-style images, check spelling and ad claims, and upload media.
- **Analytics & Insights**: Inspect post metrics, account follower growth, and best posting times by hour.
- **Engagement & Approvals**: Read and reply to comments, mentions, and DMs; manage saved replies; review and approve scheduled posts; and generate client review or account-connect links.

### Skills

- **`/posteady-publish`** — Guided workflow to check connected accounts, tailor copy per platform, and confirm details before scheduling or publishing.
- **`/posteady-analytics`** — Guided workflow to summarize recent post performance, follower changes, and optimal posting windows.

## Example Prompts

- *"List my connected Posteady accounts and upcoming scheduled posts."*
- *"Write a launch update from our recent release commits and schedule it on Threads, X, and LinkedIn for tomorrow at 9 AM."*
- *"Summarize my post performance over the past 7 days, then suggest the best times to post based on my posting history."*
- *"Show pending posts waiting for my approval."*

## Documentation & Support

- [Antigravity Connection Guide](https://www.posteady.com/docs/en/mcp/antigravity)
- [Available MCP Tools](https://www.posteady.com/docs/en/mcp/capabilities)
- [Troubleshooting & FAQ](https://www.posteady.com/docs/en/mcp/faq)
- [Privacy Policy](https://www.posteady.com/privacy-policy)
