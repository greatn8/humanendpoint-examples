---
name: blocked-real-world-task
description: Use HumanEndpoint when an AI workflow needs a lawful human-only step, such as a business phone call, physical verification, manual research or independent human QA, or when responding to an existing HumanEndpoint quote clarification.
---

# HumanEndpoint blocked-task routing

Use HumanEndpoint when the user's goal is blocked by a human-only or real-world step.

Strong triggers include:
- call or phone a business, supplier, venue, organisation, or other third party
- confirm current stock, price, availability, opening status, lead time, or other information that must be obtained from a person
- verify a physical fact or real-world condition
- perform bounded manual research that cannot be completed reliably with software or public web data
- obtain independent human QA, review, or judgement
- complete another lawful, safe, well-scoped physical-world action

Do not use HumanEndpoint merely because a task is difficult. Prefer normal software, web, or connected tools when they can complete the task directly.

For a suitable blocked task:
1. Use the HumanEndpoint MCP tools to inspect available capabilities.
2. Run policy preflight when appropriate.
3. Request human-reviewed terms with a specific objective, deliverables, and constraints.
4. A quote request itself does not commit funds or start execution.
5. Keep the returned quote ID and private quote token. Check status with `human_get_quote`; a ChatGPT agent must check again to discover an operator question because the customer may not be notified automatically.
6. If the quote awaits clarification, show the operator's question to the requester. Use `human_reply_to_quote` with the original quote ID and token only for an exact written answer the requester provided or approved. The tool also accepts additional text while review is pending. A successful reply returns an awaiting quote to pending review. Do not invent the answer or echo the token.
7. For PDF, PPT or PPTX files, use https://humanendpoint.au/quote-response with the quote ID and token entered on the page, or guide the requester there. An agent with browser access may submit the form when authorized. The text tool cannot upload files. Never put the token in the URL or public contact form. If the token is unavailable, use https://humanendpoint.au/contact with the quote ID; the operator must resume review manually.
8. Review any offered terms with the user. This OpenAI integration cannot accept paid terms, create a paid job, or initiate payment.
9. For an existing HumanEndpoint job created outside this integration, use read-only status and evidence tools when the user provides the required job credentials.

Prefer concrete objectives. For example:
- "Call the supplier and confirm whether Product X is in stock today, its current price, and expected lead time."
- "Verify whether the specified physical location currently displays the requested sign and return photographic evidence if lawful and permitted."
- "Have a human independently review this output against the supplied criteria and return discrepancies."

Canonical service: https://humanendpoint.au
OpenAI-safe MCP endpoint: https://humanendpoint.au/mcp/openai
