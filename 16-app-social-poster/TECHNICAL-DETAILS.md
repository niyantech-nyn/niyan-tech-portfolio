# App Social Poster — Technical Details

## Technology Stack

- **Orchestration:** n8n (27-node workflow)
- **Trigger:** local file trigger on an inbox folder
- **Platform APIs:** LinkedIn, Meta Graph API (Facebook Pages and Instagram), YouTube Data API v3, X, Telegram Bot API, Discord webhooks
- **Media hosting:** Supabase Storage public bucket for Instagram media URLs
- **Logic:** JavaScript code nodes for job building and result summary
- **Auth:** OAuth2, page tokens and bot tokens stored as n8n credentials

## Architecture / Implementation

The workflow reads `post.json`, builds one job per platform, and loops over the jobs one at a time through a router node, so each platform has its own branch and its own failure handling. Instagram requires media at a public URL, so the workflow uploads the file to a Supabase bucket, creates the media container, waits for processing, and then publishes. A summary node collects the result of every branch, decides whether the folder goes to published or failed, and sends the report to Telegram. Account-specific values (page IDs, channel, bucket URL) sit in a single configuration node, and all secrets are held as n8n credentials rather than in the workflow file.

## Challenges & Solutions

Each platform has different rules: Instagram needs a public media URL and a delay before publishing, X has a character limit, YouTube needs a video, and Reddit is handled as a manual draft. The workflow isolates these in separate branches so a failure or limit on one platform does not block the rest, and a failed platform can be retried by dropping a new folder that lists only that platform. Recent n8n versions block local file and command nodes by default, so the setup guide documents the environment settings needed to allow access to the single working folder only.

## Public Portfolio Boundary

The public portfolio should document the product, architecture, technology choices, and developer contribution without publishing the private source repository or sensitive configuration.
