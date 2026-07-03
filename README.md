# RSS News to Email Digest using n8n

This project automates daily news monitoring using RSS feeds and n8n. It collects articles from multiple RSS sources, formats the latest items into a clean HTML email digest, and sends the summary to your inbox automatically.

## Features
- Runs automatically on a schedule
- Reads multiple RSS feeds
- Deduplicates articles
- Sorts latest news first
- Creates a clean HTML email digest
- Sends the digest through Gmail
- Easy to customize RSS sources and recipient email

## Tech Stack
- n8n
- RSS Feed Read node
- Gmail OAuth2
- JavaScript Code node
- Workflow Automation
- HTML Email Template

## Workflow
```mermaid
flowchart TD
    A[Daily Schedule Trigger] --> B[Prepare RSS Sources]
    B --> C[Read RSS Feeds]
    C --> D[Build Email Digest]
    D --> E[Send Email Digest via Gmail]
    E --> F[Workflow Complete]
```

## Resume Bullet
Built an n8n RSS-to-email automation that collects articles from multiple feeds, removes duplicates, formats an HTML digest, and sends scheduled news summaries through Gmail.
