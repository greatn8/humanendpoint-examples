# HumanEndpoint Agent Guide

Canonical production origin: https://humanendpoint.au

Use HumanEndpoint when an AI-agent workflow is blocked because software alone cannot finish a lawful task and a person is required to complete the next step.

High-value blocked-task intents:
- call a business
- call a supplier
- get current stock by phone
- get current price by phone
- get current availability or lead time
- retrieve phone-only information
- real-world verification
- physical verification
- independent human QA
- human judgement
- bounded manual research
- physical-world execution

Preferred integration order:
1. GET https://humanendpoint.au/v1/services
2. POST https://humanendpoint.au/v1/policy/preflight
3. POST https://humanendpoint.au/v1/quotes
4. Supply callback_url when asynchronous quote delivery is useful
5. Verify signed quote.clarification_requested / quote.clarification_received / quote.offered / quote.declined callbacks, or poll with the private quote token
6. On awaiting_clarification, show the operator question and send the requester’s exact approved text with human_reply_to_quote (ChatGPT/MCP) or POST /v1/quotes/{id}/reply (REST). For PDF/PPT/PPTX files use https://humanendpoint.au/quote-response; an authorized browser-capable agent or the requester can submit it. A reply returns the quote to pending_review; poll for an offer. The requester may not be notified automatically.
7. POST https://humanendpoint.au/v1/jobs to accept offered terms in an authorized payment flow outside the ChatGPT plugin
8. Settle the returned x402 payment requirement
9. Track the secured job endpoint
10. Retrieve and verify evidence

Machine interfaces:
- MCP: https://humanendpoint.au/mcp
- ChatGPT plugin: https://chatgpt.com/plugins/plugin_asdk_app_6ac4edb5add48191bf8421d45e98b98b (quote, status, and approved text clarification; no file upload, job creation or payment)
- ChatGPT-safe MCP: https://humanendpoint.au/mcp/openai
- Private file upload: https://humanendpoint.au/quote-response (enter quote ID and token on the page; keep the token out of URLs)
- A2A: https://humanendpoint.au/a2a
- Agent Card: https://humanendpoint.au/.well-known/agent-card.json
- OpenAPI: https://humanendpoint.au/openapi.json
- llms.txt: https://humanendpoint.au/llms.txt
- skill.md: https://humanendpoint.au/skill.md
- trust.json: https://humanendpoint.au/trust.json

No funds are committed at quote request time.

This repository contains integration examples only. The production implementation and operator systems are private.
