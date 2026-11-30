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
2. **YouTube needs its captions once.** A result with `transcript_steps` (Claude Code): say in one line you are fetching just the captions on their computer, run each step in order (ask before installing anything missing, using `if_missing`; on a sign-in or bot check, ask which browser they use YouTube in and rerun step 1 with `--cookies-from-browser`), then call the same tool again. `needs_claude_code` in claude.ai chat: give the message as written; a Twitch or Kick stream works anywhere.
3. **Show, let them pick.** For each moment: window, punchline, laughs, why. If `signal` says pauses, say the read is weaker (the set has only automatic captions). A bit with `parts` is cut one part at a time.
4. **Cut.** `cut_clip` with the moment's `cut_clip` arguments. Layout follow is the default (the frame follows the comic; two people in a shot split top and bottom).
   - YouTube answers `run_locally`: run the steps, then `cut_clip` with the `then` arguments.
   - `cutting`: call `cut_clip_status` with the job code. Never cut again.
5. **Hand it over.** Give `link` and `save_link`. Keep the account code (tf_…) and pass it on every later call.
6. **Post**, only if they ask: confirm caption and platform, then `post_clip`.

## The bar

- Never move a window's start later or its end earlier than returned: that is where the setup and the laugh are.
- Windows and numbers quoted exactly as returned; every link given.

## Never

- Cut a bit longer than 58 seconds in one clip: use its parts.
- Fetch the same moment twice: an `upload` code is kept 72 hours.
