# AgentPhone MCP Tools

Connect the hosted AgentPhone MCP server (see [.mcp.json](../.mcp.json), or add `https://mcp.agentphone.ai/mcp` to any MCP client) and sign in through your browser — no API key to paste. Everything here maps onto the [REST API](./rest-api.md), except `watch_messages` and `unsubscribe_events`, which exist only on the hosted MCP server (REST uses a webhook instead); use whichever surface fits your client.

Connect (Claude Code / any Streamable-HTTP client):

```json
{
  "mcpServers": {
    "agentphone": { "type": "http", "url": "https://mcp.agentphone.ai/mcp" }
  }
}
```

On first use it opens a browser to sign in at agentphone.ai (OAuth). No API key needed. (For scripts, the server also accepts `Authorization: Bearer sk_live_...`.)

## Before you act: `confirm`

**send_message**, **make_call**, **make_conversation_call**, **buy_number**, and **manage_contact** with `action: delete` do nothing until you pass `confirm: true`. Without it they return a preview marked `confirmationRequired: true`: no message is sent, no call is placed, nothing is bought or deleted. Show the user the preview, get their go-ahead, then call again with the same arguments plus `confirm: true`. Don't report the action as done until that second call succeeds.

## Sub-accounts
- **list_sub_accounts** — list your sub-accounts. Pass one's ID as `sub_account_id` to any other tool to act on it instead of the main account, and include it again on the confirming call.

---

## Account
- **account_overview** — one-call snapshot: agents, numbers, webhook status, usage.
- **get_usage** — usage stats; `breakdown` = `summary` (default) \| `daily` \| `monthly`.

## Phone numbers
- **list_numbers** — list your numbers (`limit`, `offset`).
- **check_capabilities** — which channels a number can receive before you send: iMessage, SMS, RCS, WhatsApp (`phone_number`).
- **check_readiness** — whether a number is ready to send a message or place a call before you try (`number_id`), with the reason if not.
- **buy_number** — purchase a number (`country` default US, `area_code`, `agent_id`). **Paid; requires `confirm: true`** — called without it, nothing is bought and it returns a confirmation prompt echoing the exact args to resend.

## Messages
- **send_message** — send SMS/iMessage/WhatsApp, or **react** to a message. **Requires `confirm: true`.** Sender: `agent_id` / `number_id` / `from_number`. Send: `to_number`, `body`, `media_url(s)`, `reply_to_message_id`, `send_style` (iMessage effect); `recipients` instead of `to_number` starts a new iMessage group; `channel: whatsapp` allows `buttons`, `list`, `cta` or `template`. React: set `reaction` (a classic tapback — `love`/`like`/`dislike`/`laugh`/`emphasize`/`question` — or a single emoji like `🔥`) + `react_to_message_id`; then `to_number`/`body` aren't needed. Reactions work on iMessage, and on WhatsApp for WhatsApp-bound messages (see the REST reaction endpoint for details).
- **get_messages** — messages for a number (`number_id`, `limit`; `cursor` for older pages).
- **watch_messages** — be told when a message arrives on your numbers, instead of calling `get_messages` again and again (`number_ids`: 1 to 50 number IDs, all in one call). This conversation is then told about each new message on a watched number, if this client can be (the tool says if it can't), and you read it with `get_messages`. A watch lasts until 24 hours pass with no new message on that number; calling again extends it; **unsubscribe_events** ends it early. See [Waiting for a reply](../SKILL.md#waiting-for-a-reply).

## Conversations
- **list_conversations** — threads (`agent_id` filter, `limit`, `offset`).
- **get_conversation** — one thread with message history (`conversation_id`, `message_limit`).
- **get_conversation_messages** — page through a conversation's full history (`conversation_id`, cursor pagination) when `get_conversation`'s recent window isn't enough.
- **update_conversation** — set/clear `metadata` on a conversation.

## Contacts
- **list_contacts** — address book (`search`, `limit`, `offset`).
- **manage_contact** — `action` = `create` \| `update` \| `delete` (+ `contact_id`, `phone_number`, `name`, `email`, `notes`). `delete` is permanent and **requires `confirm: true`**.

## Voice calls
Outbound calls placed via MCP always open by identifying the agent as an AI (added automatically; the caller can't disable it via `topic`/`initial_greeting`).
- **list_calls** — recent calls (`agent_id` / `number_id` scope, or `status`/`direction`/`search`).
- **get_call** — details + transcript so far (`call_id`). It returns at once and does not wait for the call to finish, so call it again while the status is still `in-progress`.
- **end_call** — hang up an in-progress call (`call_id`).
- **make_call** — outbound webhook-driven call (`agent_id`, `to_number`, `initial_greeting`, `from_number_id`, `voice`). **Requires `confirm: true`.** `wait_for_speaker: true` lets the other person speak first.
- **make_conversation_call** — outbound autonomous AI call, no webhook (`agent_id`, `to_number`, `topic`, `initial_greeting`, `wait_for_speaker`, `from_number_id`, `voice`). **Requires `confirm: true`.** Returns the call ID as soon as the call starts, not the transcript: fetch that with **get_call**.
- Both also take `disable_recording`, `variables`, `model_tier`, `call_screening_identity` and `call_screening_purpose`.

## Agents
- **list_agents** / **get_agent** — list / fetch (with numbers + voice config).
- **create_agent** — create (`name`; `voice_mode`, `system_prompt`, `begin_message`, `voice`, `model_tier`, `transfer_number`, `voicemail_message`, and voice tuning: `voice_speed`, `interruption_sensitivity`, `enable_backchannel`, `stt_mode`, `ambient_sound`, `denoising_mode`, `max_silence_ms`, `language`, `enable_messaging`).
- **update_agent** — partial update (same fields).
- **delete_agent** — delete (numbers kept, unassigned).
- **attach_number** / **detach_number** — assign/remove a number (`agent_id`, `number_id`).
- **list_voices** — available voices (`voice_id` for create/update).

## Webhooks
- **get_webhook** / **set_webhook** / **delete_webhook** — manage the webhook; pass `agent_id` for a per-agent webhook, omit for the project default.
- **update_webhook** — change `events`, `context_limit` or `timeout` without changing the URL or rotating the secret.
- **list_webhook_event_types** — valid names for `events`, and which are on by default.
- **test_webhook** — send a synthetic event (`agent_id` is required when the account has 2+ agents).
- **list_webhook_deliveries** — recent delivery history.

---

## Notes
- **Auth is per-request** — the MCP server forwards your OAuth token (or API key) to the AgentPhone API; it stores no credentials.
- **REST feature parity:** number lookup, verify, call transcript streaming, and conversation capabilities are available on the [REST API](./rest-api.md) and may not all have a dedicated MCP tool yet.
