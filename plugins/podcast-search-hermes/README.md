# Podcast Search by Listen Notes for Hermes

Research podcasts and guest interviews, find PR leads through available producer contacts, search for recent brand mentions, and work with episode transcripts. This plugin combines the `podcast-mcp` research skill with the hosted Listen Notes MCP server. It also supports on-demand, speaker-labeled transcription and current-cycle Podcast API billing information.

## Install

Use Hermes Agent 0.23.5 or newer. Install the plugin from its directory in the public skills repository:

```bash
hermes plugins install PodcastAPI/skills/plugins/podcast-search-hermes --no-enable
hermes plugins enable listennotes-podcast-search
```

The package contains `plugin.json`, `mcp.json`, one research skill with its references, logos, and a license. It has no Python plugin, shell scripts, runtime dependencies, or background process. Hermes namespaces the skill as `listennotes-podcast-search:podcast-mcp`.

## Connect your account

You need a [Listen Notes Podcast API account](https://www.listennotes.com/api/pricing/) or access through an API team. Sign in through the browser and select a Podcast API app. API account owners can create an app during authorization; team members select an existing app available through their API account.

Hermes's portable `mcp.json` connection does not enable OAuth by itself. Merge this server entry into your active Hermes profile's existing `config.yaml`, preserving its other settings and servers:

```yaml
mcp_servers:
  listen_notes:
    url: https://mcp.listennotes.com/mcp/
    auth: oauth
    oauth:
      scope: listenapi:read
    trust: untrusted
```

The native entry replaces the package's same-name server, so keep `trust: untrusted` in it. The server's current OAuth scope is named `listenapi:read` and authorizes the selected API app's available MCP tools, including on-demand transcription.

Complete sign-in from a terminal:

```bash
hermes mcp login listen_notes
```

Follow the authorization link, sign in to Listen Notes, select your Podcast API app, and approve access. Hermes manages the OAuth credentials and refreshes them. Do not put passwords, API keys, tokens, or authorization codes into a conversation or the plugin's files. On a remote Hermes host, use its documented [remote OAuth flow](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp#oauth-authenticated-http-servers).

Start a new Hermes session or run `/reload mcp` in an existing session. Discover the Listen Notes tools and ask for the connected account or a small search to check access. If a Listen Notes server is already configured under another name, use that working connection instead of creating a duplicate.

## Try it

- Find three podcast interviews about bootstrapping a startup and include source links.
- Find technology podcasts with fewer than 30 episodes and available producer contacts for PR outreach planning.
- Find podcast episodes mentioning Cloudflare in the past 30 days, with dates and evidence of each match.
- Estimate the cost of transcribing this Listen Notes episode, then wait for my approval.
- Show my current Podcast API billing cycle and completed on-demand transcripts.

The skill follows the tools and schemas available through the connection. Text and source links work without interactive cards. Cards are used only when the Hermes surface supports MCP Apps and exposes the server's card tools.

## Permissions, costs, and limits

The MCP service is included at no extra charge. Podcast API requests use the selected app's existing plan, quota, and billing. Some data, including producer contacts and publisher-provided transcripts, requires eligible PRO or ENTERPRISE API access and can still be unavailable for individual results. See [API access information](https://www.listennotes.com/api/mcp/access/).

On-demand transcription can incur charges. The skill obtains an estimate and shows the episode, quota, estimated cost, and rate, then requires explicit approval before submitting that episode with its estimate reference, even when the estimate is zero. Measured duration and quota at completion determine the final charge. Check an existing job's status before retrying an uncertain submission. Transcript download links expire; anyone holding a link can use it until expiry.

The package marks `listen_notes` as `untrusted`, which enables Hermes's approval controls for tools not annotated as read-only. The same setting is included in the native OAuth entry above. Hermes settings and remembered approvals can change when its own prompts appear; the skill still requires a fresh transcription estimate and explicit approval for each job. Unattended workflows must not submit transcription without that approval.

Playlist tools provide read access. The plugin does not send outreach emails, edit playlists, schedule monitoring, or transcribe arbitrary uploaded files. Media monitoring is an on-demand search of available indexed data, rather than a claim to detect every spoken mention.

## Data handling

This is a hosted connector to `https://mcp.listennotes.com/mcp/`. Tool-call arguments, such as search queries, podcast or episode IDs, and transcription requests, are sent to Listen Notes. Results returned to Hermes can include available producer contacts, playlist data, transcripts, and account billing information; the model provider configured in Hermes receives the tool results used in the conversation. On-demand transcription processes the selected episode's audio. Listen Notes stores connection and request records as described in its privacy policy, and Hermes manages the OAuth tokens.

The package has no telemetry code and does not read local files or credential stores. Installing a pinned package does not pin the hosted server's tool definitions or responses. Review the [Privacy Policy](https://www.listennotes.com/privacy/), [Terms of Service](https://www.listennotes.com/terms/), and your Hermes model provider's policies. Contact [hello@listennotes.com](mailto:hello@listennotes.com) for support.

## Local development

From the repository root:

```bash
python scripts/build_plugin.py --target hermes
hermes plugins validate plugins/podcast-search-hermes --install-deps
```

The build synchronizes `skills/podcast-mcp/` from the repository's canonical research skill and creates `dist/listennotes-podcast-search-hermes-1.0.0.zip`. Commit the synchronized files with canonical skill changes so Git installations and archives receive the same instructions. See the [Hermes plugin documentation](https://hermes-agent.nousresearch.com/docs/developer-guide/plugins) for the portable format.
