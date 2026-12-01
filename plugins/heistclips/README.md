# heistclips plugin for Claude

**Live:** https://heistclips.com

Clip Twitch, Kick and YouTube streams into finished, captioned 9:16 clips for TikTok, YouTube Shorts and Instagram Reels, post them from the chat, and pick the clipping campaign that can actually pay a clip at your size. The plugin adds the clipper's sequence (find the moments, cut, caption, post, then get the link into the campaign inside its 30-minute window) on top of the heistclips connector, which does the moment finding and the cutting.

## Commands

- `/heistclips:clip <stream, VOD or channel link, or a streamer's name>`: find the best moments, cut them into captioned clips, and post them.
- `/heistclips:what-to-clip [views per clip] [platforms]`: the campaigns that can pay at your size today, with moments ready to cut.

## Skills

- `clip-a-stream`: find, cut, caption, post and submit, including YouTube cuts run on your own computer in Claude Code.
- `pick-a-campaign`: the campaign that pays at your size, and what a clip earns at your views.

## Install

In Claude (web, desktop or mobile): Customize > Plugins, then find it in the directory once it is listed.

In Claude Code:

```
claude plugin marketplace add 2016judea/heistclips-plugins
claude plugin install heistclips@heistclips
```

The plugin connects to `https://heistclips.com/mcp`. It holds no server code and no data.

## Support and privacy

Help: email aidan@brickandmortar.dev. Privacy: [heistclips.com/privacy](https://heistclips.com/privacy).

Independent; not affiliated with Twitch, Kick, YouTube, TikTok, Instagram or Content Rewards.

**What leaves your computer.** On YouTube, a stream is cut on your own computer, and only the seconds you chose are uploaded to heistclips (heistclips.com) to caption and render the clip. Nothing else on your computer is read or sent.
