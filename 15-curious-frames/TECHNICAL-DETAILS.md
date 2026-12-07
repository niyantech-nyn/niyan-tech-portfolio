# Curious Frames — Infographic to Shorts Pipeline — Technical Details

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

## Architecture / Implementation

The pipeline is a linear set of stages that hand off through files, so any stage can be re-run without repeating earlier work. Work is split by what each tool is good at: a vision model identifies the topic and cards, deterministic code snaps the detected boxes onto the real pixels and groups them into rows, a text model writes the narration, and a local CLIP model handles mood and empty-cell checks offline. Scene durations are taken from the measured narration audio rather than a plan. The whole pipeline runs on free API tiers, with results cached so a re-run costs nothing. One ledger file is the single source of truth for the publish lifecycle: nothing uploads without approval, uploads are private with staggered publish times, and cleanup removes the working files while keeping the topic history.

## Challenges & Solutions

Third-party infographics have arbitrary layouts, and vision detection on free tiers is quota-limited. The preferred path became generating the infographic from a template so every card rectangle is known exactly and no vision call is needed; for AI-drawn templates, a local detector finds bright cards on a dark page without any AI. Decorative title art was at first detected as an extra row, which would shift every narration onto the wrong picture; the detector now checks for clean gutters between real columns before accepting an edge row. Word-highlighted captions initially had nothing to highlight because the text-to-speech library defaulted to sentence-level timing; requesting word boundaries and retrying before falling back fixed it. The CLIP empty-cell check could not use a fixed similarity threshold, so it compares the label against prompts that describe an empty region instead.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
