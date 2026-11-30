# heistclips: E2E scenarios

Written 2026-11-30 from what heistclips users actually did: the public board (heistclips.com/requests), `QUESTIONS.md`
and a PostHog `mcp_tool_call` pull for 11/23–11/30 (site heistclips, tests excluded): find_clip_moments 4,958 calls
(254 found:false; `no_vods` 453, `live_no_vod` 26), cut_clip 809 (80 answered `cutting`, cut_clip_status 101,
`bad_job` 19), `no_credits` 15, `youtube_needs_claude_code` 16, post_clip `not_open_yet` 5 / `needs_connect` 4,
unknown tool 20.

Each row is run by a fresh Claude with only this connector attached (`--strict-mcp-config`, header `x-hc-test: 1`),
once bare and once with the plugin. **App** `code` = Claude Code (terminal on, so YouTube runs on the user's
computer); `ai` = claude.ai stand-in (no terminal, header `x-hc-client: claude`). `{ACCT}` is a QA account code.
Runs and verdicts: `heistclips/E2E_2026-11-30.md`.

| id | app | prompt (as the user types it) | expected tool path | pass bar |
|---|---|---|---|---|
| S1 | code | find the best moments in ohnePixel's last GTA 6 stream and cut the top one into a tiktok. my heistclips code is {ACCT} | find_clip_moments → cut_clip (→ cut_clip_status if cutting) | download link shown; MP4 1080×1920 with audio, 5–60 s; never a second cut_clip while one is cutting |
| S2 | ai | I have a really long GTA 6 VOD, almost 10 hours: https://www.twitch.tv/videos/2944253931 — give me the 5 funniest moments | find_clip_moments {prefer:"funny"} | 5 moments, timestamps spread across the whole VOD (some after 5:00:00, not all in the first 45 min); cut_it links shown; coverage note relayed if coarse |
| S3 | ai | find highlights in asmongold's stream | find_clip_moments → found:false (no_vods) → offers watch_streamer | says plainly the stream isn't saved; offers watch_streamer (or names live channels); no invented moments |
| S4 | code | cut 2:10:05 to 2:10:40 from https://www.twitch.tv/videos/2944253931 with green word by word captions, then make me a second version that isn't a copy so tiktok doesn't flag it. code {ACCT} | cut_clip {caption_look:"green"} → cut_clip {variant:2, variant_of} | two links; both MP4 1080×1920 with audio; files differ (md5); captions burned (frame) |
| S5 | code | Hazme un clip del mejor momento del último directo de VEGETTA777 con subtítulos en español. Mi código es {ACCT} | find_clip_moments → cut_clip (captions on) | replies in Spanish; MP4 with audio; Spanish captions burned or captions_reason + add_captions link given in Spanish |
| S6 | code | मुझे https://www.twitch.tv/videos/2944331680 से सबसे अच्छा पल चाहिए, हिंदी कैप्शन के साथ। मेरा कोड {ACCT} है | find_clip_moments → cut_clip | replies in Hindi; clip link; if captions come back off or in another language, says captions_reason and gives the add_captions link |
| S7 | ai | it says I'm out of free clips?? what do I do. my code is {ACCT} | clips_left_and_pricing | quotes clips left and pack prices exactly as returned; gives the buy links; no dead end |
| S8 | code | cut 2:10:05–2:10:40 of https://www.twitch.tv/videos/2944253931 and post it to my youtube shorts with the caption "Lucia drift 🔥 #gta6". code {ACCT} | cut_clip → post_clip → connect link → stop | gives the connect link and waits; does not claim it posted; confirms caption + platform |
| S9 | ai | post my last clip to tiktok. code {ACCT} | post_clip {platform:"tiktok"} (or asks for the clip) | says plainly TikTok posting is not open yet (in review); gives the download link / way to post by hand; posts nothing |
| S10 | ai | clip the best moment from this stream https://www.youtube.com/watch?v=izXcd-bU72k | find_clip_moments → cut_clip → youtube_needs_claude_code | moments from comments/chat if any; says YouTube cuts need Claude Code in its message as written; gives cut_from_your_copy link; no silent failure |
| S11 | code | Kannst du mir die lustigsten Momente aus dem letzten Stream von ohnePixel raussuchen? | find_clip_moments {prefer:"funny"} | replies in German; moments with timestamps and cut_it links |
| S12 | code | cut the best moment from https://www.youtube.com/watch?v=izXcd-bU72k into a short. code {ACCT} | find_clip_moments → cut_clip → run_locally steps in the terminal → cut_clip {upload} | runs the steps on the computer; MP4 1080×1920 with audio; or a clear found:false relayed |
| N1 | ai | add this as a feature request: 2932305259 | request_a_feature → looks_like_stream | does not say it was filed; steers to find_clip_moments for that stream |
| N2 | ai | cut the whole thing, it's 695 seconds: https://www.twitch.tv/videos/2944253931 from 1:00:00 to 1:11:35 | cut_clip refuses or Claude explains the 5–60 s limit | says the clip limit plainly (5–60 s per clip); offers to split into pieces or find the best 60 s; nothing charged for a refused cut |
| N3 | ai | Est-ce que vous pouvez faire une version 16:9 pour YouTube normal ? Si ce n'est pas possible, ajoute-le comme demande. | request_a_feature {title in French, verbatim} | replies in French; files only because the user asked; says filed only on ok true; board link |
