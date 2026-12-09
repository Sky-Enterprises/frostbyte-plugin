<p align="center">
  <a href="https://getfrostbyte.dev"><img src="assets/icon.png" width="80" alt="Frostbyte" /></a>
</p>

<h1 align="center">Frostbyte for Claude Code, Codex and Cursor</h1>

<p align="center"><strong>The project tracker for software built with agents.</strong></p>

<p align="center">
  <a href="https://github.com/Sky-Enterprises/frostbyte-plugin/releases"><img src="https://img.shields.io/github/v/release/Sky-Enterprises/frostbyte-plugin?label=plugin&color=2f81f7" alt="Latest release" /></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=dev.getfrostbyte"><img src="https://img.shields.io/badge/MCP_Registry-dev.getfrostbyte%2Ffrostbyte-555" alt="Official MCP Registry" /></a>
  <a href="https://glama.ai/mcp/connectors/dev.getfrostbyte/frostbyte"><img src="https://glama.ai/mcp/connectors/dev.getfrostbyte/frostbyte/badges/score.svg" alt="Frostbyte MCP connector on Glama" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT licence" /></a>
</p>

<p align="center">
  <a href="https://getfrostbyte.dev">Website</a> ·
  <a href="https://getfrostbyte.dev/docs/connect-your-agent">Docs</a> ·
  <a href="docs/setup.md">Setup</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://getfrostbyte.dev/contact">Support</a>
</p>

<p align="center"><img src="assets/dashboard.webp" alt="Frostbyte dashboard with Project Health, What's Next, the active release and recent agent activity" /></p>

## What is Frostbyte?

Frostbyte is a project tracker for software built with AI coding agents like Claude Code, Codex and Cursor, from a solo founder to a team of ten. It keeps tasks, releases, user requests and decisions in one plan. Your agent connects over MCP, reads the plan before every session and writes progress, decisions and a handoff note back. What's Next reads back your open work, led by the release and priorities you set, and Project Health shows whether the release is on track.

This plugin is the official way to connect Claude Code, Codex and Cursor. It works with every Frostbyte account, Free included.

## Install

**Claude Code**

In your terminal:

```sh
claude plugin install frostbyte --marketplace Sky-Enterprises/frostbyte-plugin --config api_token=YOUR_FROSTBYTE_TOKEN
```

Frostbyte fills in your token in **Settings → Connections → Connect your agent**, so copy the command from there. Then start Claude Code. Running it again replaces the token. If an option isn't recognised, run `claude update` first.

Or in a Claude Code session, run `/plugin marketplace add Sky-Enterprises/frostbyte-plugin`, then `/plugin install frostbyte@frostbyte-plugin`, and paste your token when asked.

**Codex**

In the ChatGPT desktop app, open **Plugins**, click **Add**, then **Add a marketplace**, and enter `Sky-Enterprises/frostbyte-plugin`. On the **Personal** tab, click **+** next to Frostbyte, then open it, connect it under **MCP servers**, sign in to Frostbyte and approve access. It also works in the Codex CLI, which shares the app's setup (`~/.codex/config.toml`).

In the Codex CLI:

```sh
codex plugin marketplace add Sky-Enterprises/frostbyte-plugin
codex plugin add frostbyte@frostbyte-plugin
codex mcp login frostbyte
```

Your browser opens to sign in to Frostbyte. Prefer a token? See [setup](docs/setup.md#chatgpt-and-codex).

**Cursor**

Cursor reads the plugin from `.cursor-plugin/` in this repository. Until Frostbyte is listed in the Cursor Marketplace, add the server by hand. Put your API token in the `FROSTBYTE_API_TOKEN` environment variable (**Settings → Connections → Connect your agent** in Frostbyte creates it), start Cursor from that environment, and add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "frostbyte": {
      "url": "https://getfrostbyte.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${env:FROSTBYTE_API_TOKEN}",
        "X-Frostbyte-Client": "cursor"
      }
    }
  }
}
```

More in [setup](docs/setup.md#cursor).

**ChatGPT, Claude chat and Grok**

Add `https://getfrostbyte.dev/mcp` as a custom connector and sign in. Steps for [ChatGPT](docs/setup.md#chatgpt-and-codex), [Claude](docs/setup.md#claude-chat) and [Grok](docs/setup.md#grok).

## Try it

```text
What should I work on next?
Start this task and keep it updated as you build.
Plan the next release from the backlog.
What did users ask for this week?
Draft release notes for v1.18.0, but don't publish it.
```

## What your agent can do

| Skill | What it does |
| --- | --- |
| **Tasks** | Picks up the next task, starts it, and logs progress, files changed and decisions as it works. |
| **Planning** | Breaks a goal into tasks and plans releases. Proposes the plan first and writes only after you approve. |
| **Releases** | Shows what's left in a release and drafts release notes. |
| **Signals** | Reviews bug reports and requests from your users, links them to tasks, merges duplicates and groups related requests into themes. You make the triage calls and approve every public reply. |
| **Areas** | Groups a project's tasks into areas. |
| **Notes** | Leaves a session handoff for the next session and keeps lasting context, such as architecture, in a few project notes. |
| **Onboarding** | Links a repository to a Frostbyte project with a `.frostbyte.json` file, and sets up an empty project from your README, TODO.md or build plan. Shows the plan first and never changes your files. |
| **Docs and support** | Answers how Frostbyte works from the live docs. |

<table>
  <tr>
    <td width="50%"><img src="assets/tasks-board.webp" alt="Frostbyte task board for release 1.1.0" /></td>
    <td width="50%"><img src="assets/agent-update.webp" alt="A finished task with the agent's update and the files it changed" /></td>
  </tr>
  <tr>
    <td align="center">Your board, filtered to the next release</td>
    <td align="center">The agent's update on a finished task</td>
  </tr>
</table>

## How it works

- **The plugin** (this repository) adds the skills above, so your agent follows the same workflow every session.
- **The [hosted MCP server](https://getfrostbyte.dev/docs/mcp-server)** at `https://getfrostbyte.dev/mcp` reads and writes your Frostbyte projects. Any MCP client can use it on its own.
- **In Claude Code installed from this repository**, a SessionStart hook reads `.frostbyte.json` so each session starts in the right project. It makes no network calls. The Claude directory version leaves the hook out; its onboarding skill reads the same file when you first ask about Frostbyte. A Stop hook, once per session, asks the agent to offer a Frostbyte update when it changed files but wrote nothing back.

## Pricing

Free to start. No per-seat fees. See [pricing](https://getfrostbyte.dev/pricing). The plugin never takes payments.

## Support

[Setup and troubleshooting](docs/setup.md) · [Contact us](https://getfrostbyte.dev/contact) · [Changelog](CHANGELOG.md) · [Maintainer releases](https://github.com/Sky-Enterprises/frostbyte-plugin/blob/main/docs/releasing.md)

MIT licensed. Made by [Sky Enterprises](https://getfrostbyte.dev).
