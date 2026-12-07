# Tech News Shorts Automation

**Project type:** Automation — working pipeline

## Overview

An automated daily pipeline that turns tech-news stories into vertical YouTube Shorts. An n8n workflow sources and filters topics from RSS feeds and writes a script for each one; a Python pipeline then produces the images, voice, captions, music, thumbnail and final 9:16 video, checks the result, and uploads it to YouTube after a manual review step.

## Key Features

- Topic sourcing from 28 RSS feeds with cross-day de-duplication
- Content gate that blocks unsafe and off-brand topics and logs the reason for every block
- Topic selection on a weekly per-niche plan
- Scripts written from the fetched article text, with length enforced in code
- Per-scene images: stock photo search first, AI image generation as fallback
- Vision-AI check of each image against its narration, with automatic regeneration
- Neural text-to-speech voice with word-level timings
- Word-synced burned-in captions, plus SRT / VTT export
- Background music mixed under the narration with automatic ducking
- Auto-generated thumbnail with text overlay
- Technical quality check and an AI review score for each finished video
- YouTube upload as private with scheduled publishing, behind a manual review trigger

## Technology Stack

- **Orchestration:** n8n (two-stage workflow calling a local HTTP API)
- **Pipeline:** Python (stage-based pipeline behind an HTTP render server)
- **Video rendering:** Remotion 4 with React 18 and TypeScript
- **Voice:** Edge TTS with word-boundary timings
- **Text and vision AI:** Gemini Flash, Groq and OpenRouter in a free-first fallback chain
- **Local AI:** CLIP relevance scoring with ONNX, fully offline
- **Images:** Pexels / Pixabay / Unsplash stock search; AI generation through a multi-provider chain
- **Thumbnails:** Pillow
- **Storage:** SQLite topic-history store; file-based output per video
- **Media tools:** FFmpeg / ffprobe
- **Publishing:** YouTube Data API v3 (OAuth)

## My Role

Solo developer responsible for the workflow design, topic selection and filtering logic, the Python pipeline and render server, the Remotion video compositions, AI provider integration and fallbacks, quality checks, and the YouTube publishing flow.

## Technical Highlights

The workflow has two stages. Stage 1 selects topics and writes scripts one topic at a time. Stage 2 runs eight phases in order (prompts, images, check, voice and captions, render, quality, review, upload), each as one HTTP call from n8n to the Python render server. Every phase processes a single topic at a time so that free-tier AI rate limits are not exceeded. Each AI dependency has a fallback chain that ends in a safe default: a failed image provider falls through to the next one and finally a placeholder, a failed vision check falls back to local CLIP scoring, and a failed music mix falls back to narration-only audio, so a run does not crash. Publishing is deliberately separated from rendering: the daily run stops after the review phase, and uploading has its own manual trigger. Uploads default to private with a scheduled publish time.

## Project Status

**Automation — working pipeline**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
