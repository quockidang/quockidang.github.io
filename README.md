# Privacy Policy — SmartScrape AI

**Effective date:** 2026-05-29

SmartScrape AI is a Chrome extension that extracts web page data into spreadsheets
using AI. This policy explains exactly what happens to your data. It is written to be
accurate, not reassuring — please read the "Page content" section carefully.

## We have no servers

SmartScrape AI is 100% client-side. There is no SmartScrape backend. We do not collect,
receive, store, or have any access to your data, settings, API keys, or scraped results.
There is no account and no sign-up.

## What is stored, and where

- **Settings & API keys** — Your selected AI source, API key, model, and license key are
  stored locally on your device via `chrome.storage.local`. They never leave your device
  except as described below (an API key is sent only to that provider's own API endpoint
  to authenticate your requests). We never see them.
- **Scraped results & exported files** — Extracted rows and the `.xlsx` files you export
  stay on your device. Recent results are cached locally so the popup can restore them; a
  new scan clears the previous cache.

## Page content (important)

When you run a scan, the extension reads the **HTML of the active tab** (after stripping
scripts, styles, and SVGs) and sends that content to the **AI provider you choose** so it
can extract the data. Where that content goes depends on your selected mode:

- **API Key mode** — The page content is sent directly from your browser to the API
  endpoint of the provider you configured: DeepSeek, OpenAI, Google Gemini, or Anthropic.
  Their handling of that data is governed by their own privacy policies.
- **Local AI mode (Ollama)** — The page content is sent only to `http://localhost:11434`
  on your own machine. It does not leave your device.
- **Web Session mode** — The content is typed into your already-logged-in `claude.ai` tab,
  exactly as if you pasted it into a chat yourself, and is handled by Anthropic.

We do not route this content through any server of ours, because we have none. We never
receive a copy of it.

### Third-party AI providers

Depending on your chosen mode, page content may be processed by:

- DeepSeek — https://www.deepseek.com/
- OpenAI — https://openai.com/policies/privacy-policy
- Google (Gemini) — https://policies.google.com/privacy
- Anthropic (Claude / claude.ai) — https://www.anthropic.com/legal/privacy
- Ollama (runs locally — no third party)

Only the provider you select receives data, and only when you run a scan.

## What we do NOT do

- No analytics, telemetry, or usage tracking.
- No advertising or ad networks.
- No selling, sharing, or transfer of data to anyone.
- No cookies read or written by the extension.

## Permissions and why they are needed

- **activeTab / scripting** — Read the HTML of the tab you are on, only when you click scan.
- **tabs** — Open background tabs for multi-page scraping and Web Session automation.
- **storage** — Save your settings, license, and cached results locally on your device.
- **host permissions** (AI API endpoints, `claude.ai`, `localhost`) — Send extraction
  requests to the AI provider you choose. `<all_urls>` content access lets you scrape any
  page you choose to scan.

## Changes

If this policy changes, the updated version will be published at the same URL with a new
effective date.

## Contact

Questions about privacy: quockidang@gmail.com
