# TBPN — Why It Became a 9-Figure Success (Data-Driven Breakdown)

A single-page research dossier on **TBPN (Technology Business Programming Network)** — the daily
tech talk show by **John Coogan & Jordi Hays** that **OpenAI acquired in April 2026**.

**Live page:** see the GitHub Pages deployment for this repo.

## What's inside
- Channel snapshot (videos, views, subs) pulled live from YouTube
- Founder profiles (Coogan, Hays) + key hire (Abruscato)
- Full dated timeline: launch → rebrand → breakout → NYSE deal → OpenAI acquisition
- Tables: the first ~16 episodes (cold-start) and the top-20 videos by views
- 8 mechanisms behind the success
- Business model + revenue trajectory ($5M → $30M+)
- The OpenAI acquisition and what's confirmed vs. reported

## Data & method
- **Connector:** Apify MCP — actor `grow_media/youtube-channel-video-scraper`
- **Target:** YouTube channel `@TBPNLive` (the bare `@TBPN` handle is a *different*, unrelated channel)
- **Pulled:** 29 Jun 2026 — three runs (oldest / popular / latest)
- Raw scraped figures are in [`data.json`](data.json)
- Reporting cross-referenced: Wikipedia, NPR, CNBC, TechCrunch, OpenAI, The Information/Techmeme, Dialectic

## Caveat on "$100M"
OpenAI did not disclose deal terms. The Financial Times reported "low hundreds of millions."
The "$100M" framing is shorthand for a confirmed **9-figure** outcome, not a confirmed price.

*Independent analysis; not affiliated with TBPN or OpenAI.*
