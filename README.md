# ExhibitDay MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-exhibitday-exhibitday-mcp-90e649e9/badge.svg)](https://www.tensorblock.co/mcp/servers/github-exhibitday-exhibitday-mcp-90e649e9)

<img src="assets/icon.png" alt="ExhibitDay logo" width="96">

[ExhibitDay](https://www.exhibitday.com/) is trade show planning, project management, and event team collaboration software for exhibitors.

The ExhibitDay MCP server connects AI assistants such as Claude, ChatGPT, Gemini, Grok and Microsoft Copilot to your ExhibitDay workspace. You can ask about your trade shows and conferences in plain language, and add or update events, tasks, travel, shipments, assets, budgets and more.

**Server address**

```
https://mcp.exhibitday.com/mcp
```

- Hosted by ExhibitDay, so there is nothing to install or run
- Sign in with your ExhibitDay account (OAuth); no API key needed
- Works on every ExhibitDay plan, including the free Lite plan, with a [daily number of AI actions for each plan](https://www.exhibitday.com/Plans)
- In the [official MCP Registry](https://registry.modelcontextprotocol.io/) as `com.exhibitday/exhibitday`

This repository holds the setup guide and small plugin files that point to the server. It does not contain ExhibitDay's source code.

## What you can ask

- Fill in event details from the organizer's website and create follow-up tasks.
- Turn a meeting transcript into tasks with owners and due dates.
- Summarize last quarter's events in a one-page report.
- Add travel reservations from a flight confirmation and a hotel receipt.
- Check whether we are ready for CES and flag unfinished work.
- Prepare a briefing for booth staff.
- Show which assets are checked out, due back or used most often.
- Build a booth staffing schedule around flights and meetings.
- Compare a vendor invoice with the quote and recorded booth services.
- Recommend next year's shows using past costs, ROI and our budget.

Reading websites or uploaded files depends on the AI app you use.

## Set up

You need an ExhibitDay account. You can [create one for free](https://www.exhibitday.com/Account/Register).

### Step-by-step instructions for each app

| App | Instructions |
| --- | --- |
| Claude | [Connect Claude](https://mcp.exhibitday.com/#claude) |
| ChatGPT | [Connect ChatGPT](https://mcp.exhibitday.com/#chatgpt) |
| Gemini | [Connect Gemini](https://mcp.exhibitday.com/#gemini) |
| Microsoft Copilot | [Connect a Copilot Studio agent](https://mcp.exhibitday.com/#copilot) |
| Grok | [Connect Grok](https://mcp.exhibitday.com/#grok) |
| Mistral | [Connect Mistral](https://mcp.exhibitday.com/#mistral) |
| Other AI apps | [Connect another app](https://mcp.exhibitday.com/#other) |

### Claude Code

```
claude mcp add --transport http --scope user exhibitday https://mcp.exhibitday.com/mcp
claude mcp login exhibitday
```

Or install it as a plugin from inside Claude Code:

```
/plugin install exhibitday --marketplace exhibitday/exhibitday-mcp
```

### Codex

```
codex mcp add exhibitday --url https://mcp.exhibitday.com/mcp
```

### Grok Build (formerly Cursor)

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "exhibitday": {
      "url": "https://mcp.exhibitday.com/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

See [the VS Code steps](https://mcp.exhibitday.com/#vscode).

## What the server covers

| Area | Examples |
| --- | --- |
| Events | Find, add, copy and update trade shows and conferences; settings, tags and history |
| Tasks | Create, assign and update tasks; sections, comments and what needs your attention |
| Event logistics | Booth services, shipments, travel, staff and registrations, giveaways and sponsorships |
| Schedule | Booth shifts, meetings, presentations and speaking sessions in the Playbook |
| Assets | Booths, displays and collateral; reservations, availability, inventory and pull sheets |
| Budget and results | Actual costs, payments due, annual budget, ROI, objectives and ROO |
| Files | Find, add and remove attachments |

The [full guide](https://mcp.exhibitday.com/llms-full.txt) lists every tool and whether it can make changes. What you see depends on your AI app, your permissions and your plan.

## Permissions and privacy

- Your AI assistant sees and changes only what you can see and change in ExhibitDay.
- A workspace can allow changes, allow viewing only, or turn AI access off. Deleting records has its own setting.
- Tools are marked as read-only or as making changes, so your AI app can ask before it changes anything.
- To disconnect an app, go to **My Account > Connected AI Apps** in ExhibitDay.

Read the [Privacy Policy](https://www.exhibitday.com/PrivacyPolicy) and [Terms of Service](https://www.exhibitday.com/Terms).

## Files in this repository

| File | Used by |
| --- | --- |
| `plugin.json`, `mcp.json`, `skills/` | AI apps that support the Agent Plugins format |
| `dev.kiro/` | Kiro |
| `.claude-plugin/` | Claude Code |
| `.cursor-plugin/` | Grok Build (formerly Cursor) |

## Help

- Questions: [support@exhibitday.com](mailto:support@exhibitday.com)
- [MCP server guide](https://mcp.exhibitday.com/)
- [REST API documentation](https://api.exhibitday.com/)

The files in this repository are available under the [MIT License](LICENSE). ExhibitDay® is a registered trademark of ExhibitDay, Inc.; the license does not cover the ExhibitDay name or logo.
