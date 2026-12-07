# Tech News Shorts Automation — Technical Details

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

## Architecture / Implementation

The workflow has two stages. Stage 1 selects topics and writes scripts one topic at a time. Stage 2 runs eight phases in order (prompts, images, check, voice and captions, render, quality, review, upload), each as one HTTP call from n8n to the Python render server. Every phase processes a single topic at a time so that free-tier AI rate limits are not exceeded. Each AI dependency has a fallback chain that ends in a safe default: a failed image provider falls through to the next one and finally a placeholder, a failed vision check falls back to local CLIP scoring, and a failed music mix falls back to narration-only audio, so a run does not crash. Publishing is deliberately separated from rendering: the daily run stops after the review phase, and uploading has its own manual trigger. Uploads default to private with a scheduled publish time.

## Challenges & Solutions

Early scripts contained invented facts because the model was given only a short RSS summary. The script step now fetches the full article and requires every fact to be quotable from it, with script length checked in code against the measured speaking rate. The first topic filter matched substrings, which both leaked off-brand stories and blocked good ones; it was rewritten to match on word boundaries, with every block reason logged and changes tested against real headlines. Topic de-duplication was moved from Google Sheets to a local SQLite store. The YouTube API daily quota allows about six uploads a day (1,650 units per Short out of 10,000), so the daily plan was sized to five videos to stay under it.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
