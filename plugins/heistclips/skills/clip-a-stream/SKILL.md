---
name: clip-a-stream
description: Clip a Twitch, Kick or YouTube stream end to end with the heistclips connector: find the moments, cut finished 9:16 clips with captions, post them, and get the post link into the campaign in time. Use when someone says "clip this stream", "find the best moments in <streamer>'s VOD", "make Shorts/TikToks from this", "cut that moment", "post it", or pastes a stream link.
---

# Clip a stream

The clipper wants posted clips that get paid. The chain is find, cut, caption, post, submit, and the last step has a 30-minute clock.

## The sequence

1. **Find.** `find_clip_moments` with the stream link, VOD or channel (`prefer: "funny"` when they want the laughs). Show the moments as a short list: time window, what happened, how hard chat reacted, one hook line each. Let them pick, or take the top two or three if they say "just do it".
2. **Cut.** `cut_clip` with the source and the window. Keep the `account` code it returns and pass it to every later call. Captions are on by default (`caption_look`, `caption_position` if they ask; `captions: false` for a clean clip).
   - `cutting`: call `cut_clip_status` with the job code. Never cut again.
   - No captions came back: tell them the `captions_reason` in plain words and give the `add_captions` link.
   - `run_locally` (YouTube, in Claude Code): say in one line that you're fetching just that moment from YouTube on their computer, run each step's command in order in their terminal (ask before installing anything missing, using `if_missing`), and when the upload step prints its parts, call `cut_clip` with the `then` arguments. If yt-dlp asks for a sign-in or a bot check, ask which browser they use YouTube in and rerun step 1 with `--cookies-from-browser`.
   - `youtube_needs_claude_code`: give its message as written and the `cut_from_your_copy` link.
3. **Post.** Confirm the caption and the platform with them, then `post_clip` (pass `campaign_id` when the clip was planned for a campaign). First time: it returns a connect link; give it, wait until they say it's done, call again.
4. **Submit in time.** For Content Rewards campaigns, tell them to paste the post link on the campaign's submit link within 30 minutes; `to_submit` lists what is still open, and `mark_submitted` once they have. Campaigns hosted on heistclips: `submit_clip` with the post link.
5. **Follow up.** `my_tracked_clips` for views and what each post will pay.

## The bar

- A finished MP4 link, not advice about editing.
- Every page, `cut_it` and download link shown. Numbers quoted exactly as returned.
- A variant of the same moment reuses the upload code; never fetch twice.

## Never

- Post without confirming the caption and platform.
- File a bug or feature request without asking first.
