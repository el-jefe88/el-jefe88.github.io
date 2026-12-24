---
layout: home
title: Home
---

# You can't automate instinct and you can't program taste.

**Adam Stanger** is a producer, director, and editor with 30+ years of work aired globally. He also builds the infrastructure behind much of his own production work — self-hosted servers, local AI pipelines, and automation tooling, configured and maintained by hand, not outsourced.


---

## Now

September 2026 — Building out a self-hosted monitoring and resilience stack (Uptime Kuma, Telegram alerts, cross-device recovery testing) and launching freelance video editing services.

November 2026 —  Building a news pipeline (n8n, local AI models, Telegram alerts, Discord) where automation collects and drafts and every keeper is spot-checked against its source.  Prompts are suggestions while code is a rule now in a week of unattended testing with no cloud or AI costs.  It's called HollAIwood.  First editing gig wrapped in October.

December 2026 —  It made more sense to build the news pipeline and use 2 workflows and data tables.  Self-managed hardware and infrastructure is just that; and that's where discoveries like this happen:  


**Case study: a faster hero video** 📊

- **Problem:** a heavy video, a blank screen while it loaded, and a home server with slow upload.
- **What changed:** a smaller file, an instant poster picture, and long “keep this copy” instructions.
- **Result:** about half the video size, a poster that shows at once, and repeat visits that download nothing. Tested on an iPhone over mobile data.
- **Footprint:** two small server rules and two new files.
- 🖼️ 33 KB poster, so there is no blank screen while it loads
- 🧠 nginx `Cache-Control`: one year for the video, one week for the poster
- ☁️ Cloudflare serves the cached copy, so the laptop is barely touched
- 🔙 Backups and `--update=none` on every step





Editing briefs created a need to standardize the specs of assets and output, and free software on Linux has gaps; so that's where small tools get built:


**Case study: Resolvagram, from Resolve to Instagram** 🎬

- **Problem:** DaVinci Resolve Free on Linux can't encode H.264 or AAC, so its exports get rejected by Instagram's uploader. 
- **What changed:** export DNxHR and PCM audio from Resolve, then run one command that converts it to an Instagram-ready MP4. A browser page builds the command, and a tiny local helper runs it offline.
- **Result:** an upload-ready file from one command, H.264 High, 8-bit yuv420p, AAC stereo, `+faststart`. To quote George Costanza: "Significant shrinkage."
- **Footprint:** one bash script, one small Python helper, one HTML page. Nothing to install beyond ffmpeg.
- 🎞️ DNxHR in, H.264 + AAC out: 8-bit yuv420p, 192 kbps audio at 44.1 kHz
- 🧠 The script tests every ffmpeg on the PATH and uses the one that has libx264 and aac
- 🌐 Offline browser page: type your clip names, press Convert, watch the progress
- 🔒 The helper listens on 127.0.0.1 only, so nothing leaves the machine
- 📐 One flag for Reel 9:16, feed 4:5, square or landscape, padded and never cropped
- 🔙 Skips files that already exist unless you pass `--force`
- 🤝 Companion to Paper Edit → Clips: footage in, finished edit out


---

## Featured Build: Self-Hosted Infrastructure

A hands-on project hosting public websites on self-managed hardware, monitored with Uptime Kuma and alerted through Telegram — including honest documentation of where the monitoring itself has real limits, like a monitor that can't report its own host losing power.

[View the full repo →](https://el-jefe88.github.io/infrastructure.html)


## What I Make

- [Self-Hosted Infrastructure](https://el-jefe88.github.io/infrastructure.html) — monitoring, alerting, and honest documentation of what still doesn't work yet
- [Paper Edit → Clips](https://el-jefe88.github.io/paper-edit.html) — turning a handwritten shot log into ready-to-cut footage, currently in active use
- [Resolvagram](https://github.com/el-jefe88/resolvagram) — one command (or one browser page, offline) turns a DaVinci Resolve Linux export into an Instagram-ready MP4. Companion to Paper Edit → Clips.


---

## Production

**Point Digital Media** — Managing Director, 2004–Present
Conceptualized, wrote, and produced series and documentary programming distributed internationally; produced an independent feature film shot in India for worldwide release.

**Lusus Labs** — Co-Founder, 2015–2018
Co-founded a startup that designed, built, and launched Peeqr, a live streaming app, on iTunes and Google Play.

**Lanikai Communications** — Executive Producer, 1998–2004
Creative direction and production management across Southeast Asia for government, multinational, and broadcast clients.


---

## Press

Featured in the [LA Examiner](https://laexaminer.com/ai-moves-beyond-automation-to-cut-costs-and-change-business-workflows/) on how businesses are using AI to cut costs and restructure content production workflows.


---

## Writing

Longer-form thinking on AI, production, and the entertainment industry reporting from inside the build, not from the sidelines lives at [HollAIwood](https://el-jefe88.github.io/REPLACE-WITH-LINK) — .


---

## Contact

[hello@pdm.la](mailto:hello@pdm.la)
