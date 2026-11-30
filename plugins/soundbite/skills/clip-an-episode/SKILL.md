---
name: clip-an-episode
description: Clip a podcast episode end to end with the Soundbite connector: find the moments worth posting, cut finished 9:16 clips with captions (or audiograms for audio-only shows), and post them. Use when someone says "clip this episode", "find the best moments in <show>", "where do they talk about X", "find the bit where they said…", "make Shorts/TikToks/Reels from my podcast", "audiogram", or pastes a podcast or YouTube link.
---

# Clip an episode

The person wants posted clips of their show, or a show they cut for. The chain is find, cut, post.

## The sequence

1. **Find.** Pick the door that matches what they asked:
   - "best moments", "what should I clip" → `best_moments_from_episode`
   - "where do they talk about X" → `find_where_they_talk_about`
   - "the bit where she said…" → `find_quote` (`words` as they remember them)

   Pass `url` (YouTube, Apple Podcasts, RSS, or the show's name) and `episode` when it isn't the latest. Show the moments as a short list: time window, the words, why it was picked. Let them pick, or take the top two or three if they say "just do it".
   - `transcript_steps` came back (a YouTube episode, in Claude Code): run each step's command in their terminal, then call the same tool again. Only captions are fetched, no video.
2. **Cut.** `cut_clip` with the `cut_clip` arguments of the chosen moment. Keep the `account` code it returns and pass it to every later call. Captions are on by default.
   - Audio-only show (RSS, no video): use `audiogram_from_feed`. It makes show art, a waveform and captions at 9:16.
   - Two people side by side on camera: `layout: "two"`. One person: `layout: "crop"` with `speaker` left, center or right.
   - Several clips at once: `episode_to_shorts` with `n`.
   - `cutting`: call `cut_clip_status` with the job code. Never cut again.
   - `run_locally` (YouTube, in Claude Code): say in one line that you're fetching just that moment on their computer, run each step's command in order (ask before installing anything missing, using `if_missing`), then call `cut_clip` with the `then` arguments. If yt-dlp asks for a sign-in, ask which browser they use YouTube in and rerun step 1 with `--cookies-from-browser`.
3. **Post.** Confirm the caption and the platform with them, then `post_clip`. The first time it returns a connect link; give it, wait until they say it's done, call again.
4. **Keep up with a show.** `watch_show` adds an RSS show to their list; ask it later for what's new and the moments in it.

## The bar

- A finished MP4 link, not advice about editing.
- Every `link` and `save_link` shown. Numbers and times quoted exactly as returned.
- Clips left and packs: `clips_left_and_pricing` with the account code, and its buy links as given.

## Never

- Post without confirming the caption and platform.
- File a bug or feature request without asking first.
