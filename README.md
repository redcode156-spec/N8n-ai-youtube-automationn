# n8n-AI-YouTube-Automation (Gemini + ElevenLabs)

This repository contains an n8n workflow export and prompt templates to run a fully automated YouTube Shorts pipeline:
- Cron trigger → Gemini topic → Gemini script → ElevenLabs TTS → Video-generator API → YouTube upload → Google Sheets logging

## Files
- `n8n_workflow.json` - n8n workflow export (import into n8n)
- `prompts.txt` - prompts for Gemini nodes (topic & script & metadata)
- `.env.example` - environment variables / credentials to configure in n8n credentials or external helper services

## Quick setup
1. Create credentials in n8n:
   - Google Gemini (use "Google AI Studio / Generative" credential or HTTP with API key)
   - ElevenLabs API key
   - YouTube OAuth credentials (YouTube node)
   - (Optional) HTTP credential for your chosen video-generator (Fliki/Pictory/Runway or custom)

2. Import `n8n_workflow.json` in n8n: Workflows → Import from file.

3. Edit nodes in n8n:
   - Replace placeholder credential references with your credentials.
   - Update HTTP Request video generation node to match your chosen video API (URL, params, auth).
   - Confirm output mappings: topic -> script -> voice -> video -> upload.

4. Activate the workflow and test by running the Cron node.

## Prompts
See `prompts.txt` for the exact prompts used. You may paste these into the Gemini AI Agent nodes or embed in your HTTP body if using the REST API.

## Notes
- This is a template. Video generative APIs vary; adjust the HTTP node payload accordingly.
- Make sure your YouTube API quota and channel upload settings are OK for automated uploads.
