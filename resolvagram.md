---
layout: project
title: Resolvagram
description: Exporting from DaVinci Resolve Linux into an Instagram-ready MP4.
---
# About Me

Write your page here.
Resolvagram

Turn DaVinci Resolve (Free, Linux) exports into Instagram-ready MP4s with one command.

DaVinci Resolve Free on Linux can't encode H.264 video or AAC audio, so what it exports (DNxHR, MPEG-4, PCM audio) gets rejected or mangled by Instagram's uploader. insta_ready.sh closes that gap: export from Resolve in the format it can make well, run the script, upload the result.

Resolvagram is the companion to Paper Edit → Clips: Paper Edit → Clips gets footage into Resolve, Resolvagram gets your finished edit out to Instagram. New here? Start with WORKFLOW_AND_WALKTHROUGH.md, or build your command in resolvagram.html (open it in any browser).

What it converts
Property	From Resolve (Linux, Free)	To Instagram-ready MP4
Video codec	DNxHR, MPEG-4, or other non-H.264	H.264 (libx264, High profile, level 4.0)
Pixel format	10-bit or 4:2:2	8-bit yuv420p
Audio	Uncompressed linear PCM	AAC stereo, 192 kbps, 44.1 kHz
File layout	Metadata at the end	+faststart (metadata at the front)
Frame rate	Whatever the timeline was	30 fps by default (--fps keep to leave it alone)
