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
| heistclips | `plugins/heistclips` | https://heistclips.com/mcp | published | green | filed 2026-11-30, **Needs changes** (policy) `/directory/manage/plugins/b536aa4d-d816-4987-a84b-de7596689778` |
| Cold Open | `plugins/coldopen` | https://coldopen.heistclips.com/mcp | not filed (cap) | E2E 11/30 | filed 2026-11-30, **Needs changes** (policy) `/directory/manage/plugins/60975e27-b2f3-42e4-a0d8-3a6e60361e6f` |
| Replay Desk | `plugins/replay-desk` | https://replaydesk.heistclips.com/mcp | not filed (cap) | E2E 11/30 | filed 2026-11-30, **Needs changes** (policy) `/directory/manage/plugins/5fd07fec-b94d-4cea-bedf-fd2f202aa393` |
| Tight Five | `plugins/tightfive` | https://tightfive.heistclips.com/mcp | not filed (cap) | E2E 11/30 | filed 2026-11-30, **Needs changes** (security scan) `/directory/manage/plugins/e19ca407-9397-4b59-95db-14350c2a11c7` |
| Soundbite | filed from `2016judea/soundbite-plugin` | https://soundbite.heistclips.com/mcp | not filed (cap) | E2E 11/30 | filed 2026-11-30, **Needs changes** (policy) `/directory/manage/plugins/32df8191-90fa-4be5-aab2-80168aa98b8f` |

Other clipping verticals on the engine (Soundbite and the rest) add a row here and a folder under `plugins/`.

## Test case

Run 2026-11-29 in a fresh `claude -p` session after `claude plugin marketplace add 2016judea/heistclips-plugins --scope project` and `claude plugin install heistclips@heistclips --scope project`:

- `/heistclips:what-to-clip 2000 views per clip, TikTok (test run: plan_my_clips only)` → `plan_my_clips` answered: "Clip for Lysium/Benji Ramos today. At 2,000 views on TikTok you clear its 1k floor, so a typical clip is likely to earn $3, and 13 in 20 clips pay something. It"

## Filed 2026-11-30: all five refused by the automatic policy check

Each plugin got `icon.png` and privacy, support, docs and repository links in `plugin.json` first (c07010b). Validate
passed on all five, warnings only. Data handling: No, No, not retained, No. Then the directory's automatic checks
refused every v1.0.0 ("Needs changes"):

| Plugin | Blocking findings |
|---|---|
| heistclips | runs script text returned by a server · downloads a platform's media files · bypasses site defences |
| Cold Open | runs script text returned by a server · serious harm or high legal risk no tag names · downloads a platform's media files · bypasses site defences |
| Replay Desk | runs script text returned by a server · downloads a platform's media files |
| Tight Five | security scan: loads code or instructions from outside the plugin at run time |
| Soundbite | runs script text returned by a server · serious harm or high legal risk no tag names · bypasses site defences |

What the portal says to change:
- **Script text:** a skill must not tell Claude to run, exactly as given, commands the connector returns
  (`transcript_steps`, `run_locally`). Write the yt-dlp/ffmpeg/upload commands out in the skill itself, so the
  server fills in only an address, a token or a file name, each in single quotes.
- **Site defences:** remove the yt-dlp sign-in retry (`--cookies-from-browser`) text. Backing off after a rate
  limit is fine.
- **Media download:** "main purpose is fetching a platform's video, audio or captions by address and handing back
  a media file or link". This is the YouTube path itself. Wording can't fix it: the product has to narrow, or the
  version gets appealed.
- **Tight Five's scan:** nothing that runs by itself may download a program or follow instructions fetched at run time.

There is one appeal per version, open until 2027-05-30. A new commit replaces the version and voids the appeal.
None were appealed. The daily cap of 10 plugin submissions was used up on 11/30 (5 Brick & Mortar + these 5).
Fix and resubmit: `~/.claude/pending.json` `clip-plugins-policy-fix`.
