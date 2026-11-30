---
name: clip-a-scene
description: Clip a movie or TV scene end to end with the Cold Open connector: get the video to it once, find the scene by description or quote, check what is on screen on the contact sheet, and cut a 9:16 clip or a several-scene montage on the film's own shot boundaries. Use when someone says "clip the scene where…", "find the part with…", "cut the line where she says…", "best moments in this trailer", "make a montage", or pastes a trailer link or a video file for an edit account.
---

# Clip a scene

A movie or TV account wants a vertical clip that opens and closes on the editor's own cuts, shows the picture rather than the black bars, and is the scene they meant. Cold Open's server finds shots, lines and loudness; it does not look at the picture. You do, from the contact sheet.

## The sequence

1. **Get the video to Cold Open once.** Call the tool they need (`find_scene`, `find_line` or `trailer_moments`) with `video`: a YouTube link, a file path, or a public .mp4 link.
   - `run_locally`: say in one line that the video is being fetched on their computer and uploaded once. Run each step's command in order in their terminal (ask before installing anything missing, using `if_missing`). Then call the tool in `then` with its arguments.
   - If yt-dlp asks for a sign-in or a bot check, ask which browser they use YouTube in and rerun the first step with `--cookies-from-browser`.
   - `needs_claude_code` (claude.ai chat with a YouTube link or a local file): give the message as written. A public .mp4 link works anywhere.
   - Keep the `upload` code. Every later search and cut of that video passes `upload`, never `video`, for 72 hours.
2. **Find.**
   - A described scene: `find_scene {upload, description}`. Matches come from the words said.
   - A remembered line: `find_line {upload, quote}`.
   - No idea yet: `trailer_moments {upload}` gives the fastest cutting, the drop, lines, the button and the open.
3. **Look.** When the description is about what is on screen ("the sandworm ride", "the throne room"), or nothing matched, download `contact_sheet` (`curl -sL <url> -o sheet.jpg`) and read the image. Each tile is one shot with its number and time. Pick the run of shots that shows the scene.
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
