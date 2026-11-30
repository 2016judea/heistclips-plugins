---
name: clip-a-scene
description: Clip a movie or TV scene end to end with the Cold Open connector: get the video to it once, find the scene by description or quote, check what is on screen on the contact sheet, and cut a 9:16 clip or a several-scene montage on the film's own shot boundaries. Use when someone says "clip the scene where…", "find the part with…", "cut the line where she says…", "best moments in this trailer", "make a montage", or pastes a trailer link or a video file for an edit account.
---

# Clip a scene

An editor wants a vertical clip of footage they have the right to use that opens and closes on the editor's own cuts, shows the picture rather than the black bars, and is the scene they meant. Cold Open's server finds shots, lines and loudness; it does not look at the picture. You do, from the contact sheet.

## The sequence

1. **Get the video to Cold Open once.** Call the tool they need (`find_scene`, `find_line` or `trailer_moments`) with `video`: a YouTube link, a file path, or a public .mp4 link.
   - `run_locally`: the video is fetched on their computer and uploaded once. Run its steps (see *Steps on the user's computer* below), then call the tool in `then` with its arguments.
   - `needs_claude_code` (claude.ai chat with a YouTube link or a local file): give the message as written. A public .mp4 link works anywhere.
   - Keep the `upload` code. Every later search and cut of that video passes `upload`, never `video`, for 72 hours.
2. **Find.**
   - A described scene: `find_scene {upload, description}`. Matches come from the words said.
   - A remembered line: `find_line {upload, quote}`.
   - No idea yet: `trailer_moments {upload}` gives the fastest cutting, the drop, lines, the button and the open.
3. **Look.** When the description is about what is on screen ("the sandworm ride", "the throne room"), or nothing matched, download `contact_sheet` (`curl -sfS -o sheet.jpg '<contact_sheet>'`, the address in single quotes) and read the image. Each tile is one shot with its number and time. Pick the run of shots that shows the scene.
4. **Show, then cut.** List each candidate: window, shot numbers, the words, why. Let them pick, unless they said "just do it".
   - One scene: `cut_scene {upload, start, end}` from the scene's `cut_scene` arguments, or `{upload, shots: "#12-#15"}` from the sheet.
   - Several: `scene_montage {upload, scenes: [{shots: "#3-#4"}, {start, end}, …]}`, 2 to 8 scenes, 60 seconds at most.
   - `layout`: fill (default; the whole picture over a blurred copy), zoom (bigger, sides cropped), crop (full-height; `position` left/center/right), follow (tracks the face). `title`: the film's name on top, if they want it.
   - `cutting`: call `cut_clip_status` with the job code. Never cut again.
5. **Hand it over.** Give `link` (plays in any browser) and `save_link`. Keep the `account` code (co_…) and pass it on every later cut.
6. **Post**, only if they ask: confirm caption and platform, then `post_clip`. First time it returns a connect link.

## The bar

- Edges on the film's cuts. A result's `snapped_to_cuts` says if they moved. Pass `snap: false` only when they want a mid-shot edge.
- What is on screen was checked on the contact sheet before cutting a described scene.
- Windows and numbers quoted exactly as returned; every link given.

## Never

- Fetch the same video twice in 72 hours: reuse `upload`.
- Cut a 2-minute stretch: one clip is 5 to 60 seconds. Suggest a montage of the best beats instead.
- Promise subtitles: the clip carries the film's own sound only.
- Cut a video the user says they don't have the right to use: tell them plainly Cold Open can't. It cuts what they bring and never finds or supplies a film.

## Steps on the user's computer (Claude Code)

A result with `steps` (or `transcript_steps`) never holds a command. Each step names a `job` and gives its `values`. Say in one line what is being fetched, then run each step, in order, as the command for its job below, with every `<value>` replaced by that step's value inside single quotes (a `'` inside a value is written `'\''`; a list value is every item quoted, separated by spaces). Run nothing else.

- `fetch_video`
  ```sh
  yt-dlp -S 'res:720,vcodec:h264,acodec:m4a' --match-filter 'duration<=900' --merge-output-format mp4 --force-overwrites -o <file> <url>
  ```
- `fetch_captions`
  ```sh
  yt-dlp -q --skip-download --write-subs --write-auto-subs --sub-langs 'en,en-orig,en-US,en-GB,en-CA,en-AU,-live_chat' --sub-format 'srv1/vtt/best' -o <name> <url>
  ```
- `copy_file`
  ```sh
  ffmpeg -v error -y -ss <from> -to <to> -i <input> -map 0:v:0 -map '0:a:0?' -vf "scale=-2:'min(720,ih)'" -c:v libx264 -preset veryfast -crf 21 -c:a aac -b:a 160k -movflags +faststart <file>
  ```
- `extract_subs`
  ```sh
  o=<name>; ffmpeg -v error -y -i <input> -map 0:s:0 -f webvtt "$o.vtt" 2>/dev/null || echo 'no subtitles'
  ```
- `send_captions`
  ```sh
  s=$(ls <name>.* 2>/dev/null | head -1); if [ -n "$s" ]; then gzip -c "$s" | curl -sfS -X PUT -H 'content-type: application/gzip' --data-binary @- <upload_url>; echo; else echo 'no captions'; fi; rm -f <name>.*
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
