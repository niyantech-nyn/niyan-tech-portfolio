# Curious Frames — Infographic to Shorts Pipeline — Project Overview

## Purpose

A Python pipeline that converts an educational infographic image into one or more upload-ready vertical YouTube Shorts (60–120 seconds each) for the Curious Frames channel. It reads the structure of the image, writes narration for each card, and renders a narrated, captioned video that moves from card to card.

## Product Capabilities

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

## Development Approach

Solo developer responsible for the pipeline design, layout detection logic, grid templates, narration and voice flow, video rendering, the corrections system, and the review, upload and cleanup tooling.

## Current Status

**Automation — working pipeline**
