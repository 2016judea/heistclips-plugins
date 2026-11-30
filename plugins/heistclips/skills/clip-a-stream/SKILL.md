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
   - `run_locally` (YouTube, in Claude Code): run its steps (see *Steps on the user's computer* below), and when `upload_parts` prints its parts, call `cut_clip` with the `then` arguments.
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

## Steps on the user's computer (Claude Code)

A result with `steps` (or `transcript_steps`) never holds a command. Each step names a `job` and gives its `values`. Say in one line what is being fetched, then run each step, in order, as the command for its job below, with every `<value>` replaced by that step's value inside single quotes (a `'` inside a value is written `'\''`; a list value is every item quoted, separated by spaces). Run nothing else.

- `fetch_window`
  ```sh
  yt-dlp -q -S 'res:720,vcodec:h264,acodec:m4a' --download-sections <section> --merge-output-format mp4 --force-overwrites -o <file> <url>
  ```
- `upload_parts`
  ```sh
  f=<file>; u=<upload_url>; split -b 3500000 "$f" "$f.part." && n=0 && ok=1 && for p in "$f".part.*; do curl -sfS -X PUT -H 'content-type: application/octet-stream' --data-binary @"$p" "$u&n=$n" >/dev/null || { ok=0; break; }; n=$((n+1)); done; [ "$ok" = 1 ] && echo "uploaded $n parts" || echo "upload failed at part $n"
  ```
- `remove`
  ```sh
  rm -f <name>*
  ```

If yt-dlp or ffmpeg is missing, or yt-dlp is out of date (YouTube answers 403 Forbidden or ffmpeg exits with code 8), ask the user before installing or updating, then use: brew install yt-dlp ffmpeg or brew upgrade yt-dlp (macOS), python3 -m pip install -U yt-dlp and sudo apt install ffmpeg (Linux), winget install yt-dlp ffmpeg (Windows).

If YouTube refuses the request (for example it asks for an account), stop: tell the user this video can't be fetched from their computer right now, and offer a Twitch or Kick link of the same stream, or their own copy of the video, instead. Don't retry it another way.
