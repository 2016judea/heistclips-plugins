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
   - `cutting`: call `cut_clip_status` with the job code; the cut is already running.
5. **Hand it over.** Give `link` and `save_link`. Keep the account code (tf_…) and pass it on every later call.
6. **Post**, only if they ask: confirm caption and platform, then `post_clip`.

## The bar

- A window's start and end stay as returned: that is where the setup and the laugh are.
- Windows and numbers quoted exactly as returned; every link given.

## Limits

- One clip runs up to 58 seconds; a longer bit is cut as its parts.
- A fetched moment is kept 72 hours as `upload`, so it is fetched once.

## Steps on the user's computer (Claude Code)

A result with `steps` (or `transcript_steps`) holds data, not commands: each step names a `job` and gives its `values`. The command for every job is written out below, and those commands are the only ones that run, in the order the steps come. Before a run, the user hears in one line what is being fetched.

**The folder.** Every job runs in one folder, `~/.cache/tightfive`. Each command below creates it and moves into it first, so everything a run downloads or makes is saved there and nowhere else.

**The values.** Each value goes into its command inside single quotes (a `'` inside a value is written `'\''`; a list value is every item quoted, separated by spaces). A step whose values don't match these is not run, and the user hears which step stopped and why:
- `url`: the video link the user gave, or one a Tight Five result showed them and they chose.
- `upload_url`: an address starting `https://tightfive.heistclips.com/api/` (Tight Five's own service).
- A file name (`file`, `name`): a plain name that starts `tf_` and holds only letters, digits, `_`, `.` and `-`. A name with a slash is skipped.
- `section`: a number of seconds (`section` is a range like `*120-150`), nothing else.

**What is sent.** `upload_parts` and `send_captions` upload files from `~/.cache/tightfive` that an earlier step of the same run saved there, to Tight Five's own service at `https://tightfive.heistclips.com`. What those files hold depends on the job: captions, readings, a downloaded video or the chosen seconds of one, or a part of a recording the user named.

- `fetch_captions`
  ```sh
  mkdir -p ~/.cache/tightfive && cd ~/.cache/tightfive && { yt-dlp -q --skip-download --write-subs --write-auto-subs --sub-langs 'en,en-orig,en-US,en-GB,en-CA,en-AU,-live_chat' --sub-format 'srv1/vtt/best' -o <name> <url>; }
  ```
- `send_captions`
  ```sh
  mkdir -p ~/.cache/tightfive && cd ~/.cache/tightfive && { s=$(ls <name>.* 2>/dev/null | head -1); if [ -n "$s" ]; then gzip -c "$s" | curl -sfS -X PUT -H 'content-type: application/gzip' --data-binary @- <upload_url>; echo; else echo 'no captions'; fi; rm -f <name>.*; }
  ```
- `fetch_window`
  ```sh
  mkdir -p ~/.cache/tightfive && cd ~/.cache/tightfive && { yt-dlp -q -S 'res:720,vcodec:h264,acodec:m4a' --download-sections <section> --merge-output-format mp4 --force-overwrites -o <file> <url>; }
  ```
- `upload_parts`
  ```sh
  mkdir -p ~/.cache/tightfive && cd ~/.cache/tightfive && { f=<file>; u=<upload_url>; split -b 3500000 "$f" "$f.part." && n=0 && ok=1 && for p in "$f".part.*; do curl -sfS -X PUT -H 'content-type: application/octet-stream' --data-binary @"$p" "$u&n=$n" >/dev/null || { ok=0; break; }; n=$((n+1)); done; [ "$ok" = 1 ] && echo "uploaded $n parts" || echo "upload failed at part $n"; }
  ```
- `remove`
  ```sh
  mkdir -p ~/.cache/tightfive && cd ~/.cache/tightfive && { rm -f <name>*; }
  ```

If yt-dlp or ffmpeg is missing, or yt-dlp is out of date (YouTube answers 403 Forbidden or ffmpeg exits with code 8), the user is asked before anything is installed or updated, and is pointed to each tool's own install instructions: https://github.com/yt-dlp/yt-dlp#installation and https://ffmpeg.org/download.html.

If YouTube refuses the request (for example it asks for an account), the run stops there: the user hears that this video can't be fetched from their computer right now, and is offered a Twitch or Kick link of the same stream, or their own copy of the video, instead. Nothing retries it another way.
