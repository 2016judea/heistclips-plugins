---
name: clip-a-set
description: Clip stand-up comedy end to end with the Tight Five connector: read where the room laughed in a YouTube set (or where chat laughed on a Twitch or Kick stream), pick the joke, cut it 9:16 from the end of the laugh before to a beat into the laugh after, and post it. Use when someone says "funniest parts of this special", "clip his bit about…", "find the crowd work", "the joke that ends with…", "who's funny live", or pastes a stand-up link for a comedy clip account.
---

# Clip a set

A comedy clip lives or dies on two edges: it must open on the setup and close on the laugh. Tight Five's server reads the laughs (marked in a set's captions, or chat on a stream) and hands back windows that already respect both edges. Your job is the order of calls and the user's choice.

## The sequence

1. **Read the set.** Pick the tool from what they asked:
   - "best / funniest / what to clip": `funniest_moments {url}`.
   - a topic ("the airport bit"): `find_the_bit {url, topic}`.
   - audience interaction: `crowd_work_moments {url}`.
   - a remembered line: `clip_the_punchline {url, words}`.
   - nothing to clip yet: `funny_streamers_live`, then `funniest_moments` on the one they pick.
2. **YouTube needs its captions once.** A result with `transcript_steps` (Claude Code): run those steps (see *Steps on the user's computer* below) to fetch just the captions on their computer, then call the same tool again. `needs_claude_code` in claude.ai chat: give the message as written; a Twitch or Kick stream works anywhere.
3. **Show, let them pick.** For each moment: window, punchline, laughs, why. If `signal` says pauses, say the read is weaker (the set has only automatic captions). A bit with `parts` is cut one part at a time.
4. **Cut.** `cut_clip` with the moment's `cut_clip` arguments. Layout follow is the default (the frame follows the comic; two people in a shot split top and bottom).
   - YouTube answers `run_locally`: run its steps (see *Steps on the user's computer* below), then `cut_clip` with the `then` arguments.
   - `cutting`: call `cut_clip_status` with the job code. Never cut again.
5. **Hand it over.** Give `link` and `save_link`. Keep the account code (tf_…) and pass it on every later call.
6. **Post**, only if they ask: confirm caption and platform, then `post_clip`.

## The bar

- Never move a window's start later or its end earlier than returned: that is where the setup and the laugh are.
- Windows and numbers quoted exactly as returned; every link given.

## Never

- Cut a bit longer than 58 seconds in one clip: use its parts.
- Fetch the same moment twice: an `upload` code is kept 72 hours.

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
