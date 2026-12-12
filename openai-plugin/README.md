# HumanEndpoint OpenAI Plugin Package

OpenAI-safe MCP server: https://humanendpoint.au/mcp/openai

Version 1.0.6 adds `human_reply_to_quote`, a text-only clarification reply for an existing pending or awaiting quote. The requester supplies or approves the message. Quote ID and private token are required. Files are submitted at https://humanendpoint.au/quote-response. This plugin cannot accept paid terms, create jobs or initiate payment.

Reviewer test: request a quote with the exact objective `External agent API smoke test only. Do not execute any real-world action.` and then send a short text reply with the returned quote ID and token. This synthetic quote is hidden from the operator's working list and does not send operator email; no real-world action should be performed. The fifth positive test case in the manifest specifies the full prompt.

Support: https://humanendpoint.au/contact
Privacy: https://humanendpoint.au/privacy
Terms: https://humanendpoint.au/terms
