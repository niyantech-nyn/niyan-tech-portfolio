# Tech News Shorts Automation — Project Overview

## Purpose

An automated daily pipeline that turns tech-news stories into vertical YouTube Shorts. An n8n workflow sources and filters topics from RSS feeds and writes a script for each one; a Python pipeline then produces the images, voice, captions, music, thumbnail and final 9:16 video, checks the result, and uploads it to YouTube after a manual review step.

## Product Capabilities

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

## Development Approach

Solo developer responsible for the workflow design, topic selection and filtering logic, the Python pipeline and render server, the Remotion video compositions, AI provider integration and fallbacks, quality checks, and the YouTube publishing flow.

## Current Status

**Automation — working pipeline**
