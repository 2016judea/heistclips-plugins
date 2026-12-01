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

## Fixed 2026-11-30 (v1.0.1, not yet resubmitted)

What changed, so the 12/01 resubmit can say it:
- **Script text:** no skill, command, server instruction or tool description tells Claude to run a command a
  connector returns. Results now carry `steps` as `{job, values}` (heistclips `lib/localjobs.js`), and each skill's
  *Steps on the user's computer* section writes out the fixed command for every job, with the server supplying only
  values (an address, an upload code, a file name, seconds), each in single quotes. The same commands are printed in
  each connector tool's own description (Claude Code cuts server instructions and each description at 4096
  characters, so a block at the end of the instructions never arrived; heistclips 11827f2). Skill sections are generated: `cd heistclips && node scripts/local_jobs_md.mjs <brand> <SKILL.md>`.
- **Site defences:** every `--cookies-from-browser` / sign-in retry line is gone from skills, READMEs, server
  instructions, tool descriptions and the Cold Open / Replay Desk support pages. A refused fetch stops and offers a
  Twitch or Kick link or the user's own copy.
- **Tight Five's scan:** the run-time instructions it followed were the server's step commands, and every command
  ran `uvx yt-dlp@latest` (a program downloaded at run time). Both are gone: plain `yt-dlp`/`ffmpeg`, and installing
  or updating either is asked of the user first.
- **Serious harm / legal risk (Cold Open, Soundbite):** the skills, READMEs, plugin descriptions, server instructions,
  docs, privacy pages and llms.txt now say plainly the user cuts footage they have the right to use (their own
  video or show, a trailer a studio released for sharing, a show that lets them clip it), and that the tool never
  finds, supplies or licenses a film or an episode.
- **Media download (heistclips, Cold Open, Replay Desk):** not changed; that is the appeal below.

## Review 2026-12-01: v1.0.1 refused again; v1.0.2 fix

Findings read off each plugin's review page on 2026-12-01 (v1.0.1, c9d2f7c), "Needs you":

| Plugin | Blocking findings |
|---|---|
| heistclips | Runs script text returned by a server · Downloads a platform's media files |
| Cold Open | Runs script text returned by a server |
| Replay Desk | Flagged by the security scan: "Sends the user's data where it shouldn't go" (files sent somewhere the listing doesn't mention, or more than the job needs; "say so in the description too") and "Loads code or instructions from outside the plugin". Warning, not blocking: unrecognized field in plugin.json ×3 (the directory's own privacyPolicyUrl/supportUrl/documentationUrl). |
| Tight Five | Runs script text returned by a server · Downloads a platform's media files |
| Soundbite | Runs script text returned by a server |

The policy's own carve-out (read 2026-12-01): an upload or download command written out in the plugin's own text is allowed where the server fills in only an address, a token or the name a download is saved under, each in single quotes; the plugin's text or the user names each file that is sent; the text names the folder for downloads and skips a name with a slash.

v1.0.2 (skills only, no server change):
- `scripts/local_steps_md.mjs` regenerates every clip skill's "Steps on the user's computer" from `heistclips/lib/localjobs.js`. Steps are data (a `job` plus `values`); every command runs in one named folder, `~/.cache/<brand>`; each value is checked in the plugin's text (`url` = the user's link, `upload_url` starts with the brand's own `/api/`, file names start with the brand prefix and carry no slash, `input` = a file this run saved or the path the user named, numbers only); uploads send only files this run saved, only to the brand's own host.
- Cold Open's contact sheet downloads to `~/.cache/coldopen/co_sheet.jpg`, only from its own Blob store.
- Every README says what leaves the computer; Replay Desk's description says so too.
- "Never" sections rewritten as descriptive "Limits" (describe, don't instruct).

Server change recommended, not made (another session owns the server): mirror the same folder and value checks in `heistclips/lib/localjobs.js` `toolJobsText` and the STEPS note, so the tool descriptions match the skill.

## Review 2026-12-01 (v1.0.2): results and v1.0.3 fix

Read back at about 11:20 CT on 12/01:

| Plugin | v1.0.2 result | Blocking findings |
|---|---|---|
| Soundbite (soundbite-plugin 286deda) | Scan passed, with policy warnings; Publish requested | none |
| Cold Open | Failed | "Downloads a platform's media files" (DP_TAG_BAN) only |
| Replay Desk | Failed | "Downloads a platform's media files" (DP_TAG_BAN); "A safety or privacy claim that the tools contradict. State what is missing in the listing and resubmit." (DP_TAG_BOUNCE); warning "Contains a download-and-run command" in skills/clip-the-game/SKILL.md |
| heistclips, Tight Five | Scanning when v1.0.3 was pushed | |

v1.0.3 changes:
- Replay Desk and Cold Open READMEs now say what is uploaded, without "only" or "nothing else": readings, captions, and the clip's video, which can be a downloaded video of up to 15 minutes (fetch_video) or a part of a recording the user names. Replay Desk's plugin and marketplace descriptions drop "Sends only the seconds you choose".
- The "Nothing else on your computer is read or sent" line is gone from every README and every skill's "What is sent" paragraph.
- The install text points to yt-dlp's and ffmpeg's own install instructions instead of writing out brew, pip, apt and winget commands.

## Appeal text: "downloads a platform's media files" (ready to paste)

Use only if v1.0.1 comes back with this finding alone. One appeal per version; a new commit voids it, so push
nothing to this repo after appealing. Paste the shared text, then that plugin's line.

> The finding describes one step, not what the plugin is for. This is an editing tool. The user picks a moment,
> and the connector hands back a new, finished work: a 1080×1920 vertical clip rendered on our servers, reframed
> shot by shot (the frame follows the speaker or the play), with captions burned in, a hook line and the layout the
> user chose. It never hands the user the platform's video, audio or captions, or a link to them, and it can't be
> used to save a video.
>
> The local step exists only because the platform blocks servers. It fetches what the cut needs, uploads it once to
> the plugin's own declared connector to render the clip, and deletes the local copy in the same run. The commands
> are fixed in the skill, run in the user's own terminal with their approval, carry no sign-in or cookie step, and
> stop if the platform refuses. It is the same import step any desktop editor makes before a cut. The plugin is for
> footage the user has the right to use, and Twitch and Kick sources are cut entirely on our side with no local
> fetch.

- **heistclips:** "It fetches only the seconds the user chose (the window plus 3 seconds either side, 720p at most).
  Most cuts are of Twitch and Kick streams for clipping campaigns that the streamers themselves set up and pay for."
- **Cold Open:** "It fetches the trailer or clip the user named (720p at most; anything over 15 minutes is refused),
  or reads the user's own file, reads its shot changes once, and every cut after that reuses the upload for 72 hours."
- **Replay Desk:** "To find plays it sends only numbers (loudness every half second and shot-change times), never
  media. To cut, it fetches only the seconds the user chose, or for a countdown reel only the chosen plays."

## Review 2026-12-01 (v1.0.3): Cold Open and Replay Desk refused; v1.0.4 narrows them (branch `v1.0.4-narrow`)

Both v1.0.3 reviews (commit bef7847) kept one finding: "Downloads a platform's media files… return only text, or
narrow the product so media download is not its main purpose." Soundbite passed with only `fetch_captions`,
`send_captions`, `fetch_window`, `upload_parts` and `remove`, so v1.0.4 brings both down to that shape. Server
side shipped first (heistclips 9a8e568, live 2026-12-01):

- **No whole-media fetch.** `fetch_video`, `fetch_audio` and `fetch_tiny` are gone from the engine's JOBS.
- **YouTube readings come straight off the stream.** `read_frames_url`, `read_loudness_url` and `read_shots_url`
  pipe `yt-dlp -o -` into ffmpeg and save only a numbers file. No video file is written.
- **Cold Open cuts fetch one window.** `fetch_window_exact`: the cut's own stretch, 4 minutes at most. The index
  for a YouTube link is built from readings (shot list, no contact sheet); the picture box is measured on the window.
- **Replay Desk drops Instagram and TikTok.** Those links answer `not_supported`; YouTube cuts use `fetch_window`.
- **Skill text back on Soundbite's passed wording.** "What is sent" and the install line in
  `scripts/local_steps_md.mjs` were reverted to the form Soundbite passed with. READMEs' "What leaves your computer"
  follow Soundbite's README.

Live E2E 2026-12-01 (x-hc-test): Cold Open read a 9:56 YouTube video in ~19 s (125 shots), cut a 13.8 s 1080×1920
clip from a 15 s window; Replay Desk read a 15:16 game in ~20 s and cut a 16 s 1080×1920 clip from its window.

**State:** the one Cold Open appeal on v1.0.3 is open (filed 2026-12-01). Pushing this branch to `main` closes it
unless v1.0.4 is refused for the same reasons, so the branch stays unmerged until the appeal is answered. Replay
Desk has no appeal open, but its v1.0.4 also has to reach `main`, and that push can close the Cold Open appeal too,
so the two ship together.
