---
name: clip-the-game
description: Clip sports end to end with the Replay Desk connector: find a team's latest highlights, find the plays in a video (dunks, goals, touchdowns, saves, one player's), cut 9:16 clips that follow the action, make a top-plays countdown reel, and post. Use when someone says "clip the dunks from last night", "top 3 plays from this game", "latest Lakers highlights", "find the goals in this video", "clip my recording", or pastes a game or highlights link.
---

# Clip the game

The user wants posted sports clips, fast. The chain is find the video, find the plays, cut (or reel), post.

## The sequence

1. **The video.** Given a team or league, call `latest_highlights` and show the newest few (title, channel, when). Given a link, go on. A live game: `live_watch_parties` for streamers watching it on Twitch or Kick.
2. **The plays.** `find_plays` with the link (`kind` when they named one: dunk, goal, save, touchdown…). For one player, `player_moments`.
   - `run_locally` (Claude Code): say in one line that you're measuring the crowd noise and shot changes on their computer, run each step in order in their terminal (ask before installing anything missing, using `if_missing`), then call the same tool again.
   - Show each play as one line: window, why, and the words or viewer note if any. When `kind_checked` is false, say these are the loudest plays, not confirmed as that kind.
3. **Cut.** `cut_clip` with the play's `cut_clip` arguments. Keep the `account` code (rd_…) and pass it on every later call. `run_locally`: run the steps, then call `cut_clip` with the `then` arguments. `cutting`: call `cut_clip_status` with the job code, never cut again.
4. **Reel.** For "top 3", "top 5", "countdown": `top_plays_reel` with the link and `n`, run its steps (fetch the plays, stitch with the cards, upload), then `cut_clip` with the `then` arguments. One clip for the whole reel. Offer a `hook` line like "Top 3 · Nuggets at Raptors".
5. **Their own recording.** `clip_my_recording` with the file path: run the read steps, call again with the `recording` code for the plays, then with the chosen `start` and `end` for the cut steps.
6. **Post.** Confirm the caption and platform, then `post_clip`. First time it returns a connect link; give it and call again once they're connected.

## The bar

- A finished MP4 link, not advice. Every link shown, every window and number quoted as returned.
- The frame follows the play; if a shot is the crowd or the bench, that is the broadcast, not the crop.

## Never

- Post without confirming the caption and the platform.
- Claim a play is a dunk or a goal when `kind_checked` is false.
- Cut the same window twice to "check": use `cut_clip_status`.
