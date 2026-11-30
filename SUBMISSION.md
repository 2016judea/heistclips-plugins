# Plugin directory submission kit: heistclips plugins

Claude plugin directory only (CLAUDE.md: the clipping verticals file to the Claude connector and plugin directories, nowhere else).
Filed at claude.ai/directory/manage > Submit new > **Plugin bundle**, one submission per plugin folder.

- **Repository:** `2016judea/heistclips-plugins` (public). **Branch:** leave empty (follows `main`).
- **Plugin path:** `plugins/heistclips`.
- **Validate:** local `claude plugin validate plugins/heistclips` passed 2026-11-29. "heistclips" is our own brand.
- **Listing details** come from `plugins/heistclips/.claude-plugin/plugin.json` and its README.
- **Data handling:** reads or stores personal data: **No** (the plugin stores nothing; the connector's account code and any connected posting account live on heistclips.com under its privacy page). Sends data to services other than its declared connector: **No**. In Claude Code, YouTube cuts run yt-dlp and ffmpeg on the user's own computer when the connector answers `run_locally`, and upload only that moment to the same connector. Keeps data: **No**. Under 18: **No**.
- **Compliance:** contact email is the claude.ai account's; tick all four acknowledgements.
- **Pair** with the heistclips MCP connector listing (`claude.ai/directory/heistclips`, Published), same server URL `https://heistclips.com/mcp`.

| Plugin | Plugin path | Server URL | Connector listing | Live test 2026-11-29 | Status |
|---|---|---|---|---|---|
| heistclips | `plugins/heistclips` | https://heistclips.com/mcp | published | green | not yet filed |

Other clipping verticals on the engine (Soundbite and the rest) add a row here and a folder under `plugins/`.

## Test case

Run 2026-11-29 in a fresh `claude -p` session after `claude plugin marketplace add 2016judea/heistclips-plugins --scope project` and `claude plugin install heistclips@heistclips --scope project`:

- `/heistclips:what-to-clip 2000 views per clip, TikTok (test run: plan_my_clips only)` → `plan_my_clips` answered: "Clip for Lysium/Benji Ramos today. At 2,000 views on TikTok you clear its 1k floor, so a typical clip is likely to earn $3, and 13 in 20 clips pay something. It"
