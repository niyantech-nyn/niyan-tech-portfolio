# App Social Poster — Project Overview

## Purpose

An n8n workflow that publishes one post to several social platforms. Dropping a folder with a small JSON file and optional media into an inbox folder posts it to every listed platform, moves the folder to a published or failed folder, and sends a summary to Telegram. It is built to announce and promote my own Google Play apps.

## Product Capabilities

- Folder-drop trigger: one folder per post, with a `post.json` describing it
- Posts to LinkedIn, Facebook, Instagram, YouTube Shorts, X, Telegram and Discord
- Per-post choice of platforms, with a default list
- Video or image handling per platform (Reel or photo on Instagram, Short on YouTube, video or link post on Facebook)
- Text trimmed to the X character limit
- Reddit posts prepared as a draft sent to Telegram for manual posting
- One platform failing does not stop the others
- Folder moved to published or failed after the run
- Telegram summary of what was posted and what failed

## Development Approach

Solo developer responsible for the workflow design, the post format, each platform integration, error handling, and the setup guide.

## Current Status

**Automation — n8n workflow for own app promotion**
