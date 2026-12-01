---
name: pick-a-campaign
description: Pick the clipping campaign that can actually pay at the clipper's size, with the heistclips connector, and plan what to clip today. Use when someone asks "what should I clip today", "which campaign pays most", "is this campaign worth joining", "how many views do I need to get paid", or "which streamers have campaigns".
---

# Pick a campaign

Most campaigns pay nothing below a floor, so the right campaign depends on the clipper's views. A new account's answer is different from the leaderboard.

## The sequence

1. **Their size.** Ask their typical views per clip (or account size) and platforms, if not given.
2. **The plan.** `plan_my_clips` with those: only campaigns that can pay a clip at their size, with moments, the rule checklist, a caption with the required tags, and `cut_clip` arguments ready to go.
3. **The ranking**, when they ask which pays most: `rank_clipping_campaigns`. For "is it worth joining", say the left per clipper and the views to first dollar on their platform.
4. **One campaign:** `clipping_campaign_details`. **One streamer or game:** `campaigns_for_streamer`. **What a clip earns at their views:** `clip_earnings_estimate`.
5. **Then clip.** Hand off to the clip-a-stream skill with the plan's `cut_clip` arguments.

## How to present it

- Lead with the one campaign to clip for today and why, at their size.
- Quote rates, floors and estimates exactly as returned. A `payout_record` is counts of what other clippers reported, not a rating.
- `found: false` or a `next` field is an answer: say it plainly; `next` names the tool that answers it (often `watch_streamer`).

## Limits

- No earnings are promised. Payouts are made by the campaign, on its own site, not in the chat.
