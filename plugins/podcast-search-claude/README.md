# Podcast Search by Listen Notes for Claude

**PR leads & media monitoring**

Research podcasts, discover guest interviews, find available producer contacts for PR outreach planning, and check recent podcast mentions of your brand, company, or competitors. You can also transcribe episodes on demand and check your Podcast API billing in Claude. Published by **Listen Notes, Inc.** Contact [hello@listennotes.com](mailto:hello@listennotes.com).

## What you can do

- Discover podcasts by topic, language, genre, or episode count, and find guest interviews by a person's name.
- Identify potential PR leads from relevant shows and available producer email addresses. A listed contact does not guarantee that a show accepts pitches.
- Monitor media mentions with on-demand searches of episode titles and descriptions, filtered by publication date. Results include dates and source links; the plugin does not schedule alerts.
- View podcast cards with artwork, publisher details, episode counts, available Listen Score and global-rank badges, and Web, RSS, Apple Podcasts, and Email buttons. Email opens a contact dialog with a copy action.
- View episode cards with publication dates, duration, listening links, and manual audio download links when available. Audio opens externally for you to save in your browser.
- Read accessible playlists and explore recommendations. With playlist-write permission, create playlists, save or remove items, and edit item notes on playlists your API account owns.
- Read publisher-provided episode transcripts when available with PRO or ENTERPRISE API access. Generate a speaker-labeled transcript on demand if you need a new one. Claude shows the remaining included minutes, the rate, and the estimated charge when available, then asks for approval before it starts the job.
- Check transcription status, list completed transcripts for your API account, and get download links for available TXT, SRT, VTT, and word-level JSON files.
- View your connected API account’s current billing cycle, including API request usage and charges, transcription usage and charges, and the estimated total. The billing lookup uses no Podcast API requests.

Cards appear when the connected Claude client supports MCP Apps. Text and exact Listen Notes links remain available when a card cannot be displayed. Drawing cards from cached results makes no additional Podcast API request.

## Install and connect in Claude

1. Open [Podcast Search by Listen Notes](https://claude.ai/customize/plugins/id/3a9c4254-eab6-4eef-b193-2da9209f1d1e%40anthropic-plugin-directory) in the Claude plugin directory, sign in, and select **Add**.
2. Open **Connectors** on the plugin page. If Listen Notes is already connected, skip to step 4. Otherwise, select **Add** or **Connect** next to Listen Notes. On managed accounts, an organization owner may need to add it first.
3. Complete OAuth on Listen Notes and select a Podcast API app. API account owners can also create an app during authorization. Team members select an existing app available through their API account.
4. Start a chat and ask Claude to find podcasts or guest interviews with Listen Notes.

If the directory is unavailable, open **Plugins → Add → Add marketplace** in Claude, enter `https://github.com/PodcastAPI/skills`, and add **Podcast Search by Listen Notes** from the `podcastapi` marketplace. With a packaged ZIP, use **Add → Upload plugin**. Then follow steps 2–4 above. The [Claude setup guide](https://www.listennotes.com/api/mcp/claude/) also covers manual MCP setup.

| Connection | Value |
| --- | --- |
| Remote server | `https://mcp.listennotes.com/mcp/` |
| Transport | Streamable HTTP |
| Authentication | OAuth |

Availability of plugin installation and connector controls depends on your Claude plan and organization settings. See [Claude's plugin installation documentation](https://claude.com/docs/plugins/overview).

## Install in Claude Code

If you added the plugin in Claude, start Claude Code with the same account and run `/reload-plugins`. To install directly from this repository instead, run the following commands in Claude Code.

```text
/plugin marketplace add PodcastAPI/skills
/plugin install listennotes-podcast-search@podcastapi
```

Use `/mcp` to check the Listen Notes connection and complete OAuth when needed. Invoke the research skill with `/listennotes-podcast-search:podcast-mcp`, or describe the task naturally. Clients without card support receive text results and source links.

## Example requests

- "Find technology podcasts with fewer than 30 episodes and producer email contacts for my startup's PR outreach. Show podcast cards."
- "Find up to three podcast episodes mentioning Cloudflare in the past 30 days for media monitoring. Show dates, episode cards, and source links."
- "Find three podcast interviews with Patrick Collison and show the matches as cards."
- "Pick a random episode and show where I can listen to it or download its audio."
- "Show my playlists and the two most recently added episodes in the largest one."
- "Create a private playlist called Interview Research and save these two Listen Notes episodes to it. Add a note to the second item."
- "Show how many saved items would be removed if I deleted Interview Research, and wait for my decision."
- "Find the transcript for this episode and summarize it. If you need to generate a transcript, show me the estimate and wait for my approval."
- "Show my current Podcast API billing cycle, including API requests, transcription minutes, and estimated charges."

## API access and data handling

You need Podcast API access through your own API account or an API team. Requests use the API app selected during OAuth and that account's existing plan, quota, permissions, and billing. The MCP service itself is free. Account access and available fields are described on the [API access information page](https://www.listennotes.com/api/mcp/access/).

Email and RSS require PRO or ENTERPRISE API access and can still be absent from a source. Restricted buttons show an access notice without revealing restricted values. The tools cannot send outreach, change accounts, or transcribe uploaded audio.

Existing connections can continue reading playlists. To change a playlist, grant the additional playlist permission in Listen Notes when Claude asks you to authorize. Before deleting an entire playlist, Claude shows its name, the number of saved items, and what will be permanently removed. Confirm only when you are ready to delete the playlist and all its saved items and notes.

The plugin connects to Listen Notes; it does not run a local server or require credentials in its files. Research queries and identifiers go to the Listen Notes MCP server and Podcast API. When you ask Claude to change a playlist, it sends the relevant names, descriptions, and item notes to Listen Notes. Opening a publisher, RSS, Apple Podcasts, or audio link visits that destination through Claude's link controls. Listen Notes does not record chat messages. API request logs are retained unless the API account owner deletes the account; fetched results are cached for ten minutes. To revoke a connection, go to [API Keys in the API dashboard](https://www.listennotes.com/api/dashboard/#apps), select your API app, and open **MCP connections**.

[Website](https://www.listennotes.com/api/mcp/) · [Support](https://www.listennotes.com/contact/) · [Privacy Policy](https://www.listennotes.com/privacy/) · [Terms of Service](https://www.listennotes.com/terms/)

### Producer contact information

Producer email addresses come from contact fields in public podcast RSS feeds, including `itunes:email`. Where the EU GDPR applies, Listen Notes relies on its legitimate interests under Article 6(1)(f) to index these addresses and make them available to eligible users for podcast-related inquiries such as guest appearances and sponsorships.

To object to this use or request removal, email [hello@listennotes.com](mailto:hello@listennotes.com). Include the Listen Notes URL for the podcast if you have it. Publishers can also remove the address from their feed. Listen Notes picks up the change during regular feed updates. [Removal instructions](https://www.listennotes.help/article/33-how-to-remove-my-personal-information-from-listen-notes)

## Build from source

From the repository root:

```bash
python scripts/build_plugin.py --target claude
uv run --with PyYAML==6.0.3 python scripts/validate.py
claude plugin validate ./plugins/podcast-search-claude --strict
```

The build refreshes the bundled skill from the canonical `skills/podcast-mcp` directory and writes `dist/listennotes-podcast-search-<version>.zip` with a SHA-256 checksum. The ZIP and this plugin directory contain the same research skill, native Claude manifest, OAuth MCP connection, license, and light and dark theme logos. Edit the canonical skill, then rebuild and include the synchronized files in the same change. The separately hosted MCP server supplies the tools and card UI.
