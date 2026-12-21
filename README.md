# Listen Notes Podcast MCP and API Skills

**Podcast Search by Listen Notes** is the official hosted MCP server for podcast research. This repository provides connection instructions, MCP Registry metadata, and Agent Skills for research and building applications with the [Listen Notes Podcast API](https://www.podcastapi.com/).

Published by **Listen Notes, Inc.** Questions? Contact [hello@listennotes.com](mailto:hello@listennotes.com).

## Hosted MCP server

Use Listen Notes from GitHub Copilot or another compatible AI assistant to:

- Search podcasts and episodes, find guest interviews, and retrieve podcast and episode metadata.
- Build PR outreach lists using relevant episodes and available producer contacts.
- Research brand and competitor mentions in titles, show notes, and indexed transcripts.
- Read Listen Later playlists and retrieve available episode transcripts.
- In clients that expose transcription tools, generate speaker-labeled transcripts on demand after approving an estimate in chat. List or download completed transcripts.

### Connect

| Setting | Value |
| --- | --- |
| Display name | Podcast Search by Listen Notes |
| Server URL | `https://mcp.listennotes.com/mcp/` |
| Transport | Streamable HTTP |
| Authentication | OAuth |

Use a client that supports remote MCP over Streamable HTTP with OAuth. Add the server URL in its MCP or connector settings, complete sign-in with Listen Notes, select a Podcast API app, and approve access. Enable the server's tools in your conversation. No local server installation is required.

You need a [Podcast API account](https://www.listennotes.com/api/pricing/) or access through an API team. The FREE API plan can use MCP within its included quota. MCP is included at no extra charge; Podcast API requests count toward the selected app's existing quota and billing. See [API access information](https://www.listennotes.com/api/mcp/access/).

### GitHub Copilot in VS Code

1. Open the Command Palette and run **MCP: Add Server**. Choose **HTTP**, enter `https://mcp.listennotes.com/mcp/`, and use `listennotes` as the server ID.
2. Choose where to save the configuration, then follow the startup and OAuth prompts. Sign in to Listen Notes, select your Podcast API app, and approve access.
3. Open a Copilot chat with the server's tools enabled and try a prompt below.

See [VS Code's MCP setup documentation](https://code.visualstudio.com/docs/agent-customization/mcp-servers) for configuration options and organization requirements. For other clients, see the [Listen Notes MCP setup guides](https://www.listennotes.com/api/mcp/) and [connection instructions](skills/podcast-mcp/references/connection.md).

### Example prompts

- "Use Listen Notes to find five English-language podcasts about bootstrapping a startup that published in the past six months. Recommend an episode from each and include listening links."
- "Find podcast interviews with Jane Goodall. Check that she was a guest and link each episode."
- "Find podcast episodes mentioning Cloudflare from the past month. Include publication dates, episode links, and whether each match comes from the title, show notes, or an available transcript."

### Availability and limits

Producer email fields and publisher-provided transcript retrieval require eligible PRO or ENTERPRISE API access. Contacts and transcripts may be unavailable for individual results. On-demand transcription requires an estimate and explicit approval and can incur charges under the connected API account's billing. Send outreach through your email client and arrange recurring searches in your AI client or another service.

With playlist-write permission and a client that exposes the tools, you can manage playlists owned by your API account. Before permanent deletion, your assistant shows the current item count and asks you to confirm.

The [MCP Registry metadata](registry/server.json) describes the hosted server, repository, publisher, setup documentation, and theme-specific logos for compatible discovery catalogs.

## Choose a skill

| Skill | Purpose | Example |
| --- | --- | --- |
| [`podcast-mcp`](skills/podcast-mcp/SKILL.md) — Podcast Search by Listen Notes | Research using connected MCP tools: podcasts, episodes, interviews, recommendations, available producer contacts, playlists, and transcripts | "Find startup podcasts with fewer than 30 episodes and available email contacts." |
| [`podcast-api`](skills/podcast-api/SKILL.md) | Build, debug, and explain applications using REST endpoints or official SDKs | "Build a podcast search feature in Python." |

The research skill requires a connected Listen Notes MCP server. Supported MCP Apps clients can display podcast and episode cards with available source/contact links, Listen Notes listening links, and manual audio download links when the server exposes the card tools. Other clients retain text and source links. See [connection instructions](skills/podcast-mcp/references/connection.md).

The developer skill covers endpoint and SDK selection, secure credentials, pagination, mock testing, and API or billing documentation. It also covers using playlists as a headless CMS: create collections, add curator notes, edit entries, and permanently delete collections after confirmation in the application's UI.

## Install

### Skills CLI

```bash
npx skills add PodcastAPI/skills
```

Select `podcast-mcp` for research, `podcast-api` for development, or both. To install a specific skill, use `--skill podcast-mcp` or `--skill podcast-api`.

### Gemini CLI and Antigravity CLI

Install the extension from the repository:

```bash
gemini extensions install https://github.com/PodcastAPI/skills
```

The extension provides both the `podcast-mcp` research skill and the `podcast-api` development skill, and configures the hosted Listen Notes MCP server.

**Antigravity CLI:** After installing the Gemini extension, import your installed Gemini extensions as Antigravity plugins:

```bash
agy plugin import gemini
agy
```

Sign in to Antigravity if prompted. Run `/mcp`, select `podcast-api-skills_ListenNotes`, and choose **Authenticate**. In the browser, sign in to Listen Notes, select a Podcast API app, and approve the connection. Paste the authorization code from the Antigravity callback page into the waiting terminal prompt. Once connected, ask a podcast research question in the normal prompt.

The native Antigravity plugin bundles the skill and MCP connection for podcast research, on-demand transcription, and current-cycle API billing. [Antigravity plugin documentation](plugins/podcast-search-antigravity/README.md)

**Gemini CLI:** Start or restart Gemini CLI. Run `/mcp auth ListenNotes` if prompted to authenticate, and check the connection with `/mcp list`. Google no longer supports Gemini CLI's Google sign-in for individual consumer accounts; see [Google's account deprecation notice](https://developers.google.com/gemini-code-assist/docs/deprecations/code-assist-individuals) for supported alternatives.

Complete authentication in the client and browser; never paste API keys, access tokens, or authorization codes into a conversation.

The MCP service is free; Podcast API requests use the selected app's plan and billing. Some features require a PRO or ENTERPRISE API plan. See [API access information](https://www.listennotes.com/api/mcp/access/) and the [connection instructions](skills/podcast-mcp/references/connection.md). To test changes locally, use `gemini extensions validate .` and `gemini extensions link .` from the repository root.

For example, ask: “Find podcast interviews about bootstrapping a startup.”

### OpenAI Codex

From Codex, use the built-in skill installer and ask it to install the research skill:

```text
$skill-installer
Install the podcast-mcp skill from https://github.com/PodcastAPI/skills/tree/main/skills/podcast-mcp
```

Or install it non-interactively with the Skills CLI:

```bash
npx skills add https://github.com/PodcastAPI/skills \
  --skill podcast-mcp \
  --agent codex \
  --global \
  --yes
```

For the developer skill, substitute `podcast-api` in either installation method.

For a manual user-wide installation, copy the complete skill directory to `$HOME/.agents/skills/podcast-mcp` or `$HOME/.agents/skills/podcast-api`. Run `/skills` or mention `$podcast-mcp` or `$podcast-api` in a prompt to invoke it explicitly.

The research skill declares the hosted MCP dependency in `agents/openai.yaml`. Complete the client's supported OAuth connection flow before using its tools. Reuse an existing connection if one is already configured; do not add a duplicate solely because its local server label differs.

See the official [Codex Agent Skills documentation](https://developers.openai.com/codex/skills).

### Claude plugins

Add [Podcast Search by Listen Notes](https://claude.ai/customize/plugins/id/3a9c4254-eab6-4eef-b193-2da9209f1d1e%40anthropic-plugin-directory) from the Claude plugin directory. It combines the research skill with the hosted MCP connection for podcast research, on-demand transcription, and current-cycle API billing.

Open **Connectors** on the plugin page. If Listen Notes is already connected, you can start a chat. Otherwise, connect Listen Notes, sign in, select your Podcast API app, and approve access. The [Claude setup guide](https://www.listennotes.com/api/mcp/claude/) covers manual MCP setup.

In Claude Code, start a session with the same Claude account and run `/reload-plugins`. To install directly from this repository instead, run the following commands in Claude Code.

```text
/plugin marketplace add PodcastAPI/skills
/plugin install listennotes-podcast-search@podcastapi
```

Use `/mcp` to check the connection and complete OAuth if needed, then invoke `/listennotes-podcast-search:podcast-mcp` or describe the research task. See the [Claude plugin documentation](plugins/podcast-search-claude/README.md) for GitHub marketplace and ZIP installation, account requirements, and examples. Plugin availability depends on the Claude plan and organization settings.

To build the Claude ZIP:

```bash
python scripts/build_plugin.py --target claude
```

The separate developer plugin provides the API integration skill:

```text
/plugin marketplace add podcastapi/skills
/plugin install podcast-api@podcastapi
```

The developer plugin's marketplace entry includes only `skills/podcast-api`; it does not install the research skill or connect an MCP server.

### Cursor plugin

**Podcast Search by Listen Notes** combines the research skill with the hosted OAuth MCP connection for podcast research, on-demand transcription, and current-cycle API billing. Install it from a Cursor marketplace and connect the Listen Notes server when prompted. [Cursor plugin documentation](plugins/podcast-search-cursor/README.md)

To build the Cursor package and refresh its bundled skill:

```bash
python scripts/build_plugin.py --target cursor
```

The root `.cursor-plugin/marketplace.json` lists the Cursor plugin. Commit the refreshed skill files with changes to `skills/podcast-mcp` so GitHub imports receive the updated skill.

### Hermes plugin

**Podcast Search by Listen Notes** bundles the research skill and hosted MCP connection for Hermes Agent. It supports podcast research, on-demand transcription after an approved estimate, and current-cycle API billing. Install the plugin from this repository, add the native OAuth configuration, and sign in with `hermes mcp login listen_notes`. The [Hermes plugin documentation](plugins/podcast-search-hermes/README.md) includes the installation command, required configuration, permissions, costs, and data handling.

To build the Hermes package and refresh its bundled skill:

```bash
python scripts/build_plugin.py --target hermes
```

### Devin plugin

**Podcast Search by Listen Notes** brings podcast research, on-demand transcription, and current-cycle API billing to Devin Cloud and the Devin CLI through the hosted OAuth MCP connection. [Devin plugin documentation](plugins/podcast-search-devin/README.md)

Build the uploadable ZIP and refresh the bundled skill with `python scripts/build_plugin.py --target devin`.

### ChatGPT plugin

Install the official [Podcast Search by Listen Notes plugin](https://chatgpt.com/plugins/plugin_asdk_app_6aecd9304b88819193ae95e7f9bcd92b) from the ChatGPT plugin directory. The plugin combines the research skill with the hosted OAuth MCP connection.

Workspace admins can import the GitHub marketplace from **Admin → Plugins → Add → Import marketplace**:

| Field | Value |
| --- | --- |
| Source | `https://github.com/PodcastAPI/skills` |
| Path | Leave empty (repository root) |
| Branch, tag, or commit | `main` |

The OpenAI marketplace in `.agents/plugins/marketplace.json` provides **Podcast Search by Listen Notes** for research and the separate **podcast-api** skill for API development. Select the research plugin and complete OAuth when prompted. Each user connects their own Listen Notes account; importing a marketplace does not authorize anyone's account.

GitHub imports manage workspace plugins and do not publish them to the public directory. Imported MCP plugins may be marked **Desktop only**, even when the server is remote. Check the import results and the client's supported surfaces. See [OpenAI's marketplace import documentation](https://learn.chatgpt.com/docs/enterprise/plugin-management).

To build the research plugin's ZIP:

```bash
python scripts/build_plugin.py
uv run --with PyYAML==6.0.3 python scripts/validate.py
```

The build refreshes the plugin's bundled research skill from `skills/podcast-mcp`, then writes a versioned archive to `dist/` with the hosted MCP connection and light and dark theme logos. Commit the refreshed skill files with any canonical skill changes so GitHub imports and ZIP installs receive the same content. See the [plugin documentation](plugins/podcast-search-openai/README.md) for features, account setup, and package contents.

### Perplexity Computer plugin

Install the official [Listen Notes plugin for Perplexity Computer](https://www.perplexity.ai/computer/plugins/connectors/listen_notes).

### Manual Installation

Clone the repository and copy the complete `skills/podcast-mcp` or `skills/podcast-api` folder into the appropriate global skill directory:

| Agent | Global skill directory |
| --- | --- |
| OpenAI Codex | `$HOME/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |
| Cursor | `~/.cursor/skills/` |

Compatible agents can install the same folder in their documented Agent Skills directory. Keep `references/` and, when present, `agents/` with `SKILL.md`.

## Sources

For research, current MCP tool schemas and `getWorkflowGuide` are the sources of truth for supported arguments and task recipes. The guide is free and makes no Podcast API request. Returned metadata and exact Listen Notes links provide evidence for the answer. The MCP server uses the Production API and the selected API app's existing billing.

For development, the skill keeps procedural guidance local while treating these live resources as authoritative:

- [OpenAPI YAML](https://listen-api.listennotes.com/api/v2/openapi.yaml) for endpoint contracts
- [API tutorials](https://www.listennotes.com/api/tutorials/) for application workflows
- [API FAQ](https://www.listennotes.com/api/faq/) and [billing FAQ](https://www.listennotes.com/api/billing-faq/) for common questions
- [Pricing](https://www.listennotes.com/api/pricing/) and [terms](https://www.listennotes.com/api/terms/) for current plan and policy details

Exact request and response schemas are intentionally not copied into this repository.

## Development

CI validates both skills against the [Agent Skills specification](https://agentskills.io/specification), checks metadata and documentation links, and smoke-tests each skill's installation for Codex, Claude Code, and Cursor. Repository contract checks also verify the developer plugin's skill selection and the research skill's MCP dependency.

Example evaluation scenarios live in `evals/cases.json` for API integrations and `evals/podcast-mcp.json` for research workflows. They describe expected skill activation, tool selection, pagination, and error handling. Repository checks validate their structure without requiring production credentials.
