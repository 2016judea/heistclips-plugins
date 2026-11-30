# heistclips plugins for Claude

**Live:** https://heistclips.com

Plugins that pair a clipping connector on the heistclips engine with skills telling Claude how to clip well: find the moments, cut finished captioned clips, post them, and get paid. The connectors do the work on our servers; this repository holds only the instructions, never server code or data.

```
claude plugin marketplace add 2016judea/heistclips-plugins
claude plugin install heistclips@heistclips
```

| Plugin | What it does |
|---|---|
| [heistclips](plugins/heistclips) | Twitch, Kick and YouTube streams into captioned TikToks, Shorts and Reels, posted, with the campaign that pays at your size. |
| [soundbite](plugins/soundbite) | The moments worth posting in any podcast episode, YouTube or RSS, cut into captioned 9:16 clips and audiograms. |
| [tightfive](plugins/tightfive) | The jokes that got the biggest laughs in a stand-up set or comedy stream, cut 9:16 from setup to laugh, never mid-bit. |
| [coldopen](plugins/coldopen) | Movie and TV scenes found by description or quote in a trailer, clip or file, cut 9:16 on the film's own shots, letterbox bars gone; montages too. |

Each clipping vertical on the engine (podcasts, comedy, sports, film and TV) adds its own folder under `plugins/` and its own entry in `.claude-plugin/marketplace.json`.

Help: aidan@brickandmortar.dev. Copyright Brick and Mortar AI LLC. All rights reserved; see LICENSE.
