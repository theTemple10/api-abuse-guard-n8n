# Marketplace / Gumroad Listing Copy

## Title
AI Abuse & Rate-Limit Guard — n8n Workflow Template (Redis + Claude)

## Short tagline
Stop API abuse before it hits your backend — a ready-to-import n8n
workflow combining Redis rate-limiting with AI-powered abuse detection.

## Price suggestion
$29–$49 one-time (Gumroad). If listing on the n8n template marketplace,
match their submission guidelines for free vs. paid templates — many
marketplaces require the base template to be free with a paid "pro"
version (e.g. add the escalation/auto-ban logic as a $19 upgrade) if
you want it accepted into the official gallery.

## Description

Every API eventually gets hit with something it wasn't built for — a
scraper hammering an endpoint, a bot enumerating IDs, a client sending
malformed or malicious payloads. Most teams bolt on a basic rate limiter
and call it done, which stops volume abuse but does nothing about
*content* abuse — requests that are well within rate limits but clearly
not legitimate use.

This template gives you both, in one importable n8n workflow:

- **Redis-backed sliding-window rate limiting** — fast, cheap, blocks
  high-volume abuse per client (by API key, IP, or your own client ID
  scheme)
- **AI-powered content classification** — every request that passes the
  rate limit gets a fast Claude-based check for prompt injection,
  credential-stuffing patterns, scraping/enumeration behavior, spam, and
  other abuse signatures your rate limiter alone would miss
- **Escalating abuse scoring** — repeat offenders accumulate a flag count
  in Redis, so you can build auto-banning on top without re-architecting

You get a fully documented, edit-in-five-minutes n8n JSON file — not a
concept or a partial demo. Set your Redis credential, your Anthropic API
key, your thresholds, and you have a working abuse guard in front of any
API within 10 minutes.

## Who this is for

- Indie developers running a public or semi-public API who don't want to
  build abuse detection from scratch
- Agencies standing up API gateways for multiple clients who want a
  reusable guard layer
- Anyone already using n8n as glue infrastructure who wants abuse
  protection without adding a separate service (Kong, Cloudflare rules,
  etc.) to their stack

## What's included

- `AI-Abuse-RateLimit-Guard.json` — importable n8n workflow, fully wired
- Setup README covering credential setup, threshold tuning, and how to
  wire it to your real backend (reverse-proxy or pre-check pattern)
- Notes on cost control (sampling requests through the AI classifier at
  scale) and an escalation pattern for auto-banning repeat offenders

## What this is NOT

- Not a hosted service — you run it on your own n8n instance
- Not a WAF replacement for network-layer attacks (DDoS, etc.) — this
  guards application-layer abuse
- Requires your own Redis instance and Anthropic API key (both have
  generous free/cheap tiers for testing)

## Tags / keywords (for marketplace search)
n8n template, API security, rate limiting, Redis, abuse detection, AI
moderation, Claude API, API gateway, bot protection, webhook guard
