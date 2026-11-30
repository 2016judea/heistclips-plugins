---
name: clip-an-episode
description: Clip a podcast episode end to end with the Soundbite connector: find the moments worth posting, cut finished 9:16 clips with captions (or audiograms for audio-only shows), and post them. Use when someone says "clip this episode", "find the best moments in <show>", "where do they talk about X", "find the bit where they said…", "make Shorts/TikToks/Reels from my podcast", "audiogram", or pastes a podcast or YouTube link.
---

# Clip an episode

The person wants posted clips of an episode they have the right to clip: their own show, or a show that lets them clip it. The chain is find, cut, post.

## The sequence

1. **Find.** Pick the door that matches what they asked:
   - "best moments", "what should I clip" → `best_moments_from_episode`
   - "where do they talk about X" → `find_where_they_talk_about`
   - "the bit where she said…" → `find_quote` (`words` as they remember them)

   Pass `url` (YouTube, Apple Podcasts, RSS, or the show's name) and `episode` when it isn't the latest. Show the moments as a short list: time window, the words, why it was picked. Let them pick, or take the top two or three if they say "just do it".
   - `transcript_steps` came back (a YouTube episode, in Claude Code): run those steps (see *Steps on the user's computer* below), then call the same tool again. Only captions are fetched, no video.
2. **Cut.** `cut_clip` with the `cut_clip` arguments of the chosen moment. Keep the `account` code it returns and pass it to every later call. Captions are on by default.
   - Audio-only show (RSS, no video): use `audiogram_from_feed`. It makes show art, a waveform and captions at 9:16.
   - Two people side by side on camera: `layout: "two"`. One person: `layout: "crop"` with `speaker` left, center or right.
   - Several clips at once: `episode_to_shorts` with `n`.
   - `cutting`: call `cut_clip_status` with the job code. Never cut again.
   - `run_locally` (YouTube, in Claude Code): run its steps (see *Steps on the user's computer* below) to fetch just that moment on their computer, then call `cut_clip` with the `then` arguments.
3. **Post.** Confirm the caption and the platform with them, then `post_clip`. The first time it returns a connect link; give it, wait until they say it's done, call again.
4. **Keep up with a show.** `watch_show` adds an RSS show to their list; ask it later for what's new and the moments in it.

## The bar

- A finished MP4 link, not advice about editing.
- Every `link` and `save_link` shown. Numbers and times quoted exactly as returned.
- Clips left and packs: `clips_left_and_pricing` with the account code, and its buy links as returned.

## Never

- Post without confirming the caption and platform.
- File a bug or feature request without asking first.
- Cut an episode the user says they don't have the right to clip: tell them plainly Soundbite can't.

## Steps on the user's computer (Claude Code)

A result with `steps` (or `transcript_steps`) never holds a command. Each step names a `job` and gives its `values`. Say in one line what is being fetched, then run each step, in order, as the command for its job below, with every `<value>` replaced by that step's value inside single quotes (a `'` inside a value is written `'\''`; a list value is every item quoted, separated by spaces). Run nothing else.

- `fetch_captions`
  ```sh
  yt-dlp -q --skip-download --write-subs --write-auto-subs --sub-langs 'en,en-orig,en-US,en-GB,en-CA,en-AU,-live_chat' --sub-format 'srv1/vtt/best' -o <name> <url>
  ```
- `send_captions`
  ```sh
  s=$(ls <name>.* 2>/dev/null | head -1); if [ -n "$s" ]; then gzip -c "$s" | curl -sfS -X PUT -H 'content-type: application/gzip' --data-binary @- <upload_url>; echo; else echo 'no captions'; fi; rm -f <name>.*
  ```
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
