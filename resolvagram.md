---
layout: project
title: Resolvagram
description: Exporting from DaVinci Resolve Linux into an Instagram-ready MP4.
---
### 🎬 Resolvagram: from DaVinci Resolve to Instagram

Free software on Linux has gaps; and that's where small tools get built.

**Case study: an Instagram-ready export from Resolve Free on Linux** 📊

- **Problem:** DaVinci Resolve Free on Linux can't encode H.264 or AAC, so its exports get rejected by Instagram's uploader. On my machine a stripped ffmpeg sat first on the PATH and hid the full one.
- **What changed:** export DNxHR and PCM audio from Resolve, then run one command that converts the file to an Instagram-ready MP4. A browser page builds the command, and a tiny local helper can run it for you offline.
- **Result:** one command turns a Resolve export into H.264 High, 8-bit `yuv420p`, AAC stereo at 44.1 kHz, with `+faststart`. Checked with `ffprobe` on a DNxHR test file.
- **Footprint:** one bash script, one small Python helper, one HTML page. Nothing to install beyond ffmpeg.
- 🎞️ DNxHR in, H.264 + AAC out, with the exact settings checked after every run
- 🧠 Tests every ffmpeg on the PATH and uses the one that has libx264 and aac
- 🌐 Offline browser page: type your clip names, press **Convert now**, watch the progress
- 🔒 The helper listens on `127.0.0.1` only, so nothing leaves the machine
- 📐 One flag for Reel 9:16, feed 4:5, square or landscape, padded and never cropped
- 🔙 Skips files that already exist unless you pass `--force`

<!-- Add your own before/after here once you have it, for example: "2.4 GB export -> 38 MB MP4, accepted by Instagram first try." -->

**How it fits with Paper Edit → Clips** 🔗

Two small tools, one job each, working as a pair:

```
Long videos ──► Paper Edit → Clips ──► DaVinci Resolve ──► Resolvagram ──► Instagram / LinkedIn
(your notes)    (DNxHR clips)          (you edit)           (upload-ready MP4)
```

| Tool | One job | Where it sits |
|---|---|---|
| **Paper Edit → Clips** | Turns written in/out times into DNxHR clips Resolve can edit smoothly | Before Resolve |
| **Resolvagram** | Turns the finished Resolve export into an MP4 Instagram accepts | After Resolve |

**Try it** ⚡

```bash
chmod +x insta_ready.sh
./insta_ready.sh --format reel myedit.mov
# → instagram_ready/myedit_instagram.mp4
```

Prefer a page to typing? Run `python3 resolvagram_server.py` and your browser opens a form that does the conversion, offline. The repo's `WORKFLOW_AND_WALKTHROUGH.md` takes a complete beginner through every step.

👉 **[github.com/el-jefe88/resolvagram](https://github.com/el-jefe88/resolvagram)**
