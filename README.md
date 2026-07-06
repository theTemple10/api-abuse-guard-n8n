# AI Abuse / Rate-Limit Guard for APIs (n8n Template)

![AI Abuse & Rate-Limit Guard](assets/listing-picture.png)

A drop-in n8n workflow that sits in front of your API and blocks two kinds
of bad traffic before it reaches your backend:

1. **Volume abuse** — too many requests, too fast, from one client (Redis
   sliding-window counter).
2. **Content abuse** — requests that pass the rate limit but look malicious
   (prompt injection, credential stuffing, scraping/enumeration, spam,
   payload abuse) — caught by an AI classification step powered by Claude.

Requests that pass both checks get a `200 allowed` response, which you
replace with your real API logic (see "Wiring it to your real API" below).

---

## What's in the box

- `AI-Abuse-RateLimit-Guard.json` — the importable n8n workflow
- `README.md` — this file

## Requirements

- An n8n instance (Cloud or self-hosted), v1.30+
- A Redis instance reachable from n8n (Upstash, Redis Cloud, ElastiCache,
  or self-hosted all work — anything n8n's native Redis node can reach)
- An Anthropic API key (https://console.anthropic.com)

## Setup (5–10 minutes)

1. **Import the workflow**
   In n8n: Workflows → Import from File → select
   `AI-Abuse-RateLimit-Guard.json`.

2. **Add your Redis credential**
   Open the two Redis nodes ("Increment Request Count", "Set Window
   Expiry", "Increment Abuse Score") and point each at your Redis
   credential (n8n → Credentials → New → Redis). You only need to set
   this up once; n8n will let you reuse the same credential across all
   three nodes.

3. **Add your Anthropic API key**
   The "Claude Abuse Classifier" node reads `{{ $env.ANTHROPIC_API_KEY }}`.
   Set this as an environment variable on your n8n instance, or replace
   the expression with an n8n credential of your choice (e.g. an HTTP
   Header Auth credential) if you'd rather not use env vars.

4. **Set your thresholds**
   Open the "Extract Client Key" node and adjust:
   - `windowSeconds` — the rate-limit window (default: 60 seconds)
   - `rateLimitThreshold` — max requests per window per client (default: 100)

5. **Activate the workflow**
   Toggle it on. n8n will give you a webhook URL — that's your guarded
   endpoint.

6. **Point traffic at it**
   Send requests to the webhook URL instead of directly to your API.

## How client identity is determined

The "Extract Client Key" node uses, in order of preference:
`x-api-key` header → `x-forwarded-for` header → raw request IP →
`"anonymous"`. If your clients authenticate differently (JWT, custom
header, query param), edit the `clientKey` expression in that node —
it's a single field.

## Wiring it to your real API

Out of the box, "Respond 200 Allowed" just returns `{"status":"allowed"}`
so you can test the guard logic in isolation. To actually proxy traffic:

- Replace that node with an **HTTP Request** node that forwards the
  original method/headers/body to your real API, then respond with
  *its* response. This turns the workflow into a true reverse-proxy guard.
- Alternatively, keep this workflow as a **pre-check webhook**: call it
  first from your existing backend/API gateway, and only proceed with
  the real request if you get back `"allowed"`. This is the simpler
  integration if you don't want n8n in the request's hot path for
  payload size/latency reasons.

## Tuning the abuse classifier

The system prompt sent to Claude lives in the "Claude Abuse Classifier"
node's JSON body. Edit the `system` string to describe what abuse looks
like for *your* API specifically (e.g. "this is a text-to-image API,
watch for prompts attempting to generate CSAM or extremist content" or
"this is a financial data API, watch for scraping patterns that enumerate
sequential account IDs"). Being specific here meaningfully improves
classification accuracy.

## Cost notes

- Redis operations are essentially free at this volume.
- Every request that passes the rate limit triggers one Claude API call.
  At high volume this is the main cost driver — consider only routing a
  sample of requests (e.g. every 5th, or only ones matching a size/shape
  heuristic) through the classifier if cost becomes a concern. A Function
  node can be added before "Claude Abuse Classifier" to implement sampling.

## Escalation idea (not built in, easy to add)

The "abuse-score" Redis key increments every time a client is flagged.
You can add an IF node checking that score against a threshold (e.g. 3+
flags) to permanently block a client via a Redis "set" node with a
`banned:{clientKey}` key, checked early in the flow — turning repeat
offenders into a hard block instead of a per-request classification call.

## Support

This template is provided as-is. For workflow logic questions, the n8n
community forum (community.n8n.io) is a good resource for node-level
troubleshooting. For questions about your specific abuse patterns or
threshold tuning, feel free to reach out to the seller directly.
