# Podcast Search by Listen Notes for Antigravity

Find podcasts and guest interviews, discover PR leads through available producer contacts, and monitor mentions of a person, company, or topic. Use the bundled `podcast-mcp` skill and Listen Notes connection to work with transcripts and view Podcast API billing.

## Connect your account

Connect the Listen Notes MCP server when prompted. Sign in through Listen Notes and choose a Podcast API app. API account owners can create an app during authorization; team members can select an existing app available to their team. In Antigravity CLI, use `/mcp` to select the server and authenticate. If prompted, paste the authorization code from the Antigravity callback page into the CLI prompt. Do not paste credentials or authorization codes into a conversation.

The MCP service is free. Podcast API requests use the selected app's existing plan and billing. Some fields require a PRO or ENTERPRISE API plan. See [API access information](https://www.listennotes.com/api/mcp/access/), the [privacy policy](https://www.listennotes.com/privacy/), and the [terms of service](https://www.listennotes.com/terms/).

## Transcripts and billing

Read a publisher-provided transcript when available with eligible PRO or ENTERPRISE API access. To generate a speaker-labeled transcript on demand, review the estimate, remaining included minutes, and rate, then approve in chat before the job starts. You can check job status, list completed transcripts, and download the available files.

View current-cycle API request usage, transcription minutes, and estimated charges for the connected account.

## Try it

- Find podcast interviews about bootstrapping a startup.
- Find technology podcasts with fewer than 30 episodes and available producer contacts.
- Find podcast episodes mentioning Cloudflare in the past 30 days.
- Estimate the cost to transcribe Listen Notes episode `dc09fd798802477b8dba0ca1e10134fa` and wait for my approval before starting.
- Show my current Podcast API billing cycle, including request usage, transcription minutes, and estimated charges.

Media monitoring searches the podcast catalog on demand. The tools can read playlists. Results depend on the connected account and its API access.

## Local development

From the repository root, run `python scripts/build_plugin.py --target antigravity` to synchronize the bundled research skill and build a ZIP. Run `agy plugin validate --strict plugins/podcast-search-antigravity` to validate the plugin. The canonical skill is `skills/podcast-mcp/`; commit synchronized plugin files when it changes. Contact [hello@listennotes.com](mailto:hello@listennotes.com) for support.
