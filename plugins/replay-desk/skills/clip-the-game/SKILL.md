---
name: clip-the-game
description: Clip sports end to end with the Replay Desk connector: find a team's latest highlights, find the plays in a video (dunks, goals, touchdowns, saves, one player's), cut 9:16 clips that follow the action, make a top-plays countdown reel, and post. Use when someone says "clip the dunks from last night", "top 3 plays from this game", "latest Lakers highlights", "find the goals in this video", "clip my recording", or pastes a game or highlights link.
---

# Clip the game

The user wants posted sports clips, fast. The chain is find the video, find the plays, cut (or reel), post.

## The sequence

1. **The video.** Given a team or league, call `latest_highlights` and show the newest few (title, channel, when). Given a link, go on. A live game: `live_watch_parties` for streamers watching it on Twitch or Kick.
2. **The plays.** `find_plays` with the link (`kind` when they named one: dunk, goal, save, touchdown…). For one player, `player_moments`.
   - `run_locally` (Claude Code): run its steps (see *Steps on the user's computer* below) to measure the crowd noise and shot changes on their computer, then call the same tool again.
   - Show each play as one line: window, why, and the words or viewer note if any. When `kind_checked` is false, say these are the loudest plays, not confirmed as that kind.
3. **Cut.** `cut_clip` with the play's `cut_clip` arguments. Keep the `account` code (rd_…) and pass it on every later call. `run_locally`: run its steps (see *Steps on the user's computer* below), then call `cut_clip` with the `then` arguments. `cutting`: call `cut_clip_status` with the job code, never cut again.
4. **Reel.** For "top 3", "top 5", "countdown": `top_plays_reel` with the link and `n`, run its steps (fetch each play and its card, put the card before it, join, upload) (see *Steps on the user's computer* below), then `cut_clip` with the `then` arguments. One clip for the whole reel. Offer a `hook` line like "Top 3 · Nuggets at Raptors".
5. **Their own recording.** `clip_my_recording` with the file path: run the read steps (see *Steps on the user's computer* below), call again with the `recording` code for the plays, then with the chosen `start` and `end` for the cut steps.
6. **Post.** Confirm the caption and platform, then `post_clip`. First time it returns a connect link; give it and call again once they're connected.

## The bar

- A finished MP4 link, not advice. Every link shown, every window and number quoted as returned.
- The frame follows the play; if a shot is the crowd or the bench, that is the broadcast, not the crop.

## Never

- Post without confirming the caption and the platform.
- Claim a play is a dunk or a goal when `kind_checked` is false.
- Cut the same window twice to "check": use `cut_clip_status`.

## Steps on the user's computer (Claude Code)

A result with `steps` (or `transcript_steps`) never holds a command. Each step names a `job` and gives its `values`. Say in one line what is being fetched, then run each step, in order, as the command for its job below, with every `<value>` replaced by that step's value inside single quotes (a `'` inside a value is written `'\''`; a list value is every item quoted, separated by spaces). Run nothing else.

- `fetch_audio`
  ```sh
  yt-dlp -q -f 'ba[abr<=80]/ba/worstaudio' --force-overwrites -o <file> <url>
  ```
- `read_loudness`
  ```sh
  o=<out>; ffmpeg -v error -y -i <input> -vn -af "aresample=8000,pan=mono|c0=c0,asetnsamples=n=4000:p=0,astats=metadata=1:reset=1:measure_overall=RMS_level:measure_perchannel=none,ametadata=print:key=lavfi.astats.Overall.RMS_level:file=$o" -f null -
  ```
- `fetch_tiny`
  ```sh
  yt-dlp -q -f 'wv*[height>=120]/wv*' --force-overwrites -o <file> <url>
  ```
- `read_shots`
  ```sh
  o=<out>; ffmpeg -v error -y -i <input> -an -vf "scale=160:-2,select='gt(scene,0.3)',metadata=print:file=$o" -f null -
  ```
- `send_file`
  ```sh
  gzip -c <file> | curl -sfS -X PUT -H 'content-type: application/gzip' --data-binary @- <upload_url> && echo && rm -f <file>
  ```
- `fetch_captions`
  ```sh
  yt-dlp -q --skip-download --write-subs --write-auto-subs --sub-langs 'en,en-orig,en-US,en-GB,en-CA,en-AU,-live_chat' --sub-format 'srv1/vtt/best' -o <name> <url>
  ```
- `send_captions`
  ```sh
  s=$(ls <name>.* 2>/dev/null | head -1); if [ -n "$s" ]; then gzip -c "$s" | curl -sfS -X PUT -H 'content-type: application/gzip' --data-binary @- <upload_url>; echo; else echo 'no captions'; fi; rm -f <name>.*
  ```
- `remove`
  ```sh
  rm -f <name>*
  ```
- `fetch_window`
  ```sh
  yt-dlp -q -S 'res:720,vcodec:h264,acodec:m4a' --download-sections <section> --merge-output-format mp4 --force-overwrites -o <file> <url>
  ```
- `fetch_file`
  ```sh
  curl -sfS -o <file> <url>
  ```
- `reel_part`
  ```sh
  ffmpeg -v error -y -loop 1 -t 1 -i <card> -f lavfi -t 1 -i 'anullsrc=r=44100:cl=stereo' -t <seconds> -i <play> -filter_complex "[0:v]scale=1280:720,setsar=1,fps=30,format=yuv420p[c];[2:v]setpts=PTS-STARTPTS,scale=1280:720:force_original_aspect_ratio=decrease,pad=1280:720:(ow-iw)/2:(oh-ih)/2,setsar=1,fps=30,format=yuv420p[v];[2:a]asetpts=PTS-STARTPTS,aresample=44100,aformat=channel_layouts=stereo[a];[c][1:a][v][a]concat=n=2:v=1:a=1[ov][oa]" -map '[ov]' -map '[oa]' -c:v libx264 -preset veryfast -crf 20 -c:a aac -b:a 128k <file>
  ```
- `join_parts`
  ```sh
  printf "file '%s'\n" <parts...> > <list> && ffmpeg -v error -y -f concat -safe 0 -i <list> -c copy -movflags +faststart <file>
  ```
- `upload_parts`
  ```sh
  f=<file>; u=<upload_url>; split -b 3500000 "$f" "$f.part." && n=0 && ok=1 && for p in "$f".part.*; do curl -sfS -X PUT -H 'content-type: application/octet-stream' --data-binary @"$p" "$u&n=$n" >/dev/null || { ok=0; break; }; n=$((n+1)); done; [ "$ok" = 1 ] && echo "uploaded $n parts" || echo "upload failed at part $n"
  ```
- `fetch_video`
  ```sh
  yt-dlp -S 'res:720,vcodec:h264,acodec:m4a' --match-filter 'duration<=900' --merge-output-format mp4 --force-overwrites -o <file> <url>
  ```
- `copy_file`
  ```sh
  ffmpeg -v error -y -ss <from> -to <to> -i <input> -map 0:v:0 -map '0:a:0?' -vf "scale=-2:'min(720,ih)'" -c:v libx264 -preset veryfast -crf 21 -c:a aac -b:a 160k -movflags +faststart <file>
  ```

If yt-dlp or ffmpeg is missing, or yt-dlp is out of date (YouTube answers 403 Forbidden or ffmpeg exits with code 8), ask the user before installing or updating, then use: brew install yt-dlp ffmpeg or brew upgrade yt-dlp (macOS), python3 -m pip install -U yt-dlp and sudo apt install ffmpeg (Linux), winget install yt-dlp ffmpeg (Windows).

If YouTube refuses the request (for example it asks for an account), stop: tell the user this video can't be fetched from their computer right now, and offer a Twitch or Kick link of the same stream, or their own copy of the video, instead. Don't retry it another way.
