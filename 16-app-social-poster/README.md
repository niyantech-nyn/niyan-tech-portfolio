# App Social Poster

**Project type:** Automation — n8n workflow for own app promotion

## Overview

An n8n workflow that publishes one post to several social platforms. Dropping a folder with a small JSON file and optional media into an inbox folder posts it to every listed platform, moves the folder to a published or failed folder, and sends a summary to Telegram. It is built to announce and promote my own Google Play apps.

## Key Features

- Folder-drop trigger: one folder per post, with a `post.json` describing it
- Posts to LinkedIn, Facebook, Instagram, YouTube Shorts, X, Telegram and Discord
- Per-post choice of platforms, with a default list
- Video or image handling per platform (Reel or photo on Instagram, Short on YouTube, video or link post on Facebook)
- Text trimmed to the X character limit
- Reddit posts prepared as a draft sent to Telegram for manual posting
- One platform failing does not stop the others
- Folder moved to published or failed after the run
- Telegram summary of what was posted and what failed

## Technology Stack

- **Orchestration:** n8n (27-node workflow)
- **Trigger:** local file trigger on an inbox folder
- **Platform APIs:** LinkedIn, Meta Graph API (Facebook Pages and Instagram), YouTube Data API v3, X, Telegram Bot API, Discord webhooks
- **Media hosting:** Supabase Storage public bucket for Instagram media URLs
- **Logic:** JavaScript code nodes for job building and result summary
- **Auth:** OAuth2, page tokens and bot tokens stored as n8n credentials

## My Role

Solo developer responsible for the workflow design, the post format, each platform integration, error handling, and the setup guide.

## Technical Highlights

The workflow reads `post.json`, builds one job per platform, and loops over the jobs one at a time through a router node, so each platform has its own branch and its own failure handling. Instagram requires media at a public URL, so the workflow uploads the file to a Supabase bucket, creates the media container, waits for processing, and then publishes. A summary node collects the result of every branch, decides whether the folder goes to published or failed, and sends the report to Telegram. Account-specific values (page IDs, channel, bucket URL) sit in a single configuration node, and all secrets are held as n8n credentials rather than in the workflow file.

## Project Status

**Automation — n8n workflow for own app promotion**

## Source Code

The source repository for this project is maintained privately. This public portfolio package intentionally contains documentation only and does not expose source code, credentials, private configuration, signing material, or other sensitive project assets.
