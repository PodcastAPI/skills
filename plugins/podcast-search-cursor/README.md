# Podcast Search by Listen Notes for Cursor

Research podcasts and episodes, find available producer contacts for PR outreach, and monitor mentions of a brand, company, or person. Use the bundled `podcast-mcp` skill and Listen Notes connection to work with transcripts and view Podcast API billing.

## Connect your account

Install the plugin in Cursor and connect its Listen Notes MCP server when prompted. Sign in through Listen Notes and choose a Podcast API app. An API account owner can create an app during authorization; team members can select an existing app available to their team. Do not paste API keys or access tokens into chat.

The MCP service is free. Podcast API requests use the selected app's existing plan and billing. Some fields require a PRO or ENTERPRISE API plan. See [API access information](https://www.listennotes.com/api/mcp/access/), the [privacy policy](https://www.listennotes.com/privacy/), and the [terms of service](https://www.listennotes.com/terms/).

## Transcripts and billing

Read a publisher-provided transcript when available with eligible PRO or ENTERPRISE API access. To generate a speaker-labeled transcript on demand, review the estimate, remaining included minutes, and rate, then approve in chat before the job starts. You can check job status, list completed transcripts, and download the available files.

View current-cycle API request usage, transcription minutes, and estimated charges for the connected account.

## Try it

- Find podcast interviews about bootstrapping a startup.
- Find technology podcasts with fewer than 30 episodes and available producer contacts.
- Find podcast episodes mentioning Cloudflare in the past 30 days.
- Find the latest episodes in my largest playlist.
- Estimate the cost to transcribe Listen Notes episode `dc09fd798802477b8dba0ca1e10134fa` and wait for my approval before starting.
- Show my current Podcast API billing cycle, including request usage, transcription minutes, and estimated charges.

Media monitoring searches the podcast catalog on demand. Results and interactive cards depend on the connected account and the Cursor client.

## Local development

From the repository root, run `python scripts/build_plugin.py --target cursor` to synchronize the bundled research skill and build a ZIP. To test the plugin in Cursor, copy this entire plugin directory to `~/.cursor/plugins/local/podcast-search-by-listen-notes`, reload Cursor, and check **Customize** for the skill and MCP server. Connect the server through Cursor's OAuth flow. See [Cursor's plugin documentation](https://cursor.com/docs/plugins) for local plugin settings and installation.

The repository's `skills/podcast-mcp/` directory is the source for the bundled skill. After changing it, rebuild the Cursor package and commit the synchronized files. For support, contact [hello@listennotes.com](mailto:hello@listennotes.com).
