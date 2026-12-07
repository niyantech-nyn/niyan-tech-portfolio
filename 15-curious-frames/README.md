# Curious Frames — Infographic to Shorts Pipeline

**Project type:** Automation — working pipeline

## Overview

A Python pipeline that converts an educational infographic image into one or more upload-ready vertical YouTube Shorts (60–120 seconds each) for the Curious Frames channel. It reads the structure of the image, writes narration for each card, and renders a narrated, captioned video that moves from card to card.

## Key Features

- One command turns an image, or a whole folder of images, into finished Shorts
- Vision AI reads the topic, grid shape and labels, and detects each card
- Dense infographics are split into several parts, each its own Short
- Own grid templates that produce the infographic plus an exact layout manifest, so no vision calls are needed
- Local card detection for AI-drawn templates, with no AI call
- Narration per card from a text model
- Neural text-to-speech with word-level timings and word-highlighted captions
- Ken Burns motion on each card over a blurred backdrop, with title banner and fades
- Background music and watermark; audio normalised to −14 LUFS
- Corrections system: edit a YAML file and only the changed scenes are re-rendered, as a new version
- Publish lifecycle: review, private upload with scheduled publishing, and automatic cleanup
- Topic ledger and repeat guard to avoid making the same topic twice
- Resume a failed run from the last finished stage

## Technology Stack

- **Language:** Python
- **Imaging:** Pillow and NumPy
- **Video and audio:** FFmpeg (H.264 / AAC, 1080×1920, 30 fps)
- **Voice:** Edge TTS with word-boundary timings; gTTS fallback
- **AI:** vision and text models called over HTTP on free API tiers
- **Local AI:** CLIP with ONNX Runtime for mood and empty-cell checks
- **Configuration:** YAML config with keys in environment variables
- **Automation (optional):** FastAPI render server with an n8n folder-watch workflow
- **Publishing:** YouTube Data API v3 (OAuth)

## My Role

Solo developer responsible for the pipeline design, layout detection logic, grid templates, narration and voice flow, video rendering, the corrections system, and the review, upload and cleanup tooling.

## Technical Highlights

The pipeline is a linear set of stages that hand off through files, so any stage can be re-run without repeating earlier work. Work is split by what each tool is good at: a vision model identifies the topic and cards, deterministic code snaps the detected boxes onto the real pixels and groups them into rows, a text model writes the narration, and a local CLIP model handles mood and empty-cell checks offline. Scene durations are taken from the measured narration audio rather than a plan. The whole pipeline runs on free API tiers, with results cached so a re-run costs nothing. One ledger file is the single source of truth for the publish lifecycle: nothing uploads without approval, uploads are private with staggered publish times, and cleanup removes the working files while keeping the topic history.

## Project Status

**Automation — working pipeline**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
