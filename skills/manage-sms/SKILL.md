---
name: manage-sms
description: Set up SMS sender IDs and the agent's send_sms tool so a Voice Logica agent can text the caller during or after a call, and fix SMS that do not arrive or show garbled Greek. Use when the user wants texts from an agent, a new sender ID, or garbled Greek / UTF-8 messages.
---

# Set up Voice Logica SMS

This plugin sets up how an **agent** texts the caller of its own call. It does not send messages from the chat: one-off SMS, Viber, WhatsApp or email are sent from the Voice Logica web app (https://app.voicelogica.ai).

## MCP tools

- `messages_query` (action `get_sms`): sent messages and their status
- `messages_query` (action `list_sms_senders`)
- `messages_execute` (action `add_sms_sender`): Voice Logica then verifies the sender

Call `messages_query` with no action to list its actions and inputs.

Agent tool: `send_sms` on the agent (`get_agent_settings` / `update_agent_settings` section `tools`) with a `senderId`. It texts the caller of the call it is on.

Sender management in the app is **admin or account-manager**.

## 3-layer rule

1. Add a sender (`messages_execute` action `add_sms_sender`). Voice Logica verifies it.
2. Set `senderId` on the agent's `send_sms` tool (`update_agent_settings` section `tools` replaces the list: read it first, show the change, and ask before saving).
3. Test with a call to the user's own phone (`call_me`), then `messages_query` (action `get_sms`).

Never paste live sender tokens, provider passwords, or API keys into chat.

Phone numbers need a valid format (country code). Workflow `sendSms` nodes have the same requirement.

## Not sending vs garbled UTF-8

These are different failures. Do not treat them as one.

**Not sending** (no message, provider error, pending verify):

1. `messages_query` (action `list_sms_senders`): is the sender there and verified?
2. Is `senderId` set on the agent tool?
3. `messages_query` (action `get_sms`) for the attempt: status and error.
4. Check the Call ID `toolCalls` if this was during a call.
5. If this is a workflow SMS: did execution reach the `sendSms` node? Any credit / balance issue?

**Garbled UTF-8** (Greek or other non-ASCII looks like `????` or mojibake):

The sender and route are working. The payload encoding is wrong: the text in the prompt, tool or workflow node needs proper UTF-8. Do not rotate the sender or rewrite the prompt as the first step. English-fine / Greek-broken is the signature.

## Text the caller after a call

Two routes. Notification SMS (`analysisSmsConfig` / `phoneNumbers` / `sendSmsCondition: "evaluate_condition"`) goes to the **business**, not the caller: wrong feature for this ask.

**Route A: an appointment was booked.** Built-in confirmation on appointment settings: `sendConfirmation`, `confirmationPrompt`, `confirmationSmsSenderId` (`manage-calendar-google-microsoft`). Sender fallback: appointment setting → agent `send_sms` sender → `VoiceLogica`. **Test a real call before promising it.**

**Route B: any other condition.**

1. Add analysis properties (`update_agent_settings` section `analysis` **replaces the whole array**: read it with `get_agent_settings` first). Typical pair: `booked` (boolean) + `messageToUser` (string). Types: `string | number | boolean | array | date | time | enum | object`. The property **description** is the model instruction.
2. `onCallEnd` workflow: `if` on `booked` → `sendSms` body `{{messageToUser}}` (`manage-workflows`).
3. Analysis properties interpolate **flat**: `{{booked}}`, `{{messageToUser}}`. `{{call.postAnalysisResults.booked}}` does **not** work.

Analysis tab is Power View only, not a subscription gate.

Letting the model write `messageToUser` beats stitching date/time fields.

## Common jobs

**"The agent should text the caller."**
List senders, pick a verified one, propose the `senderId` on the agent `send_sms` tool and a prompt rule for when to text, save on the user's OK, then test with a call to their own phone.

**"Add a sender."**
`messages_execute` (action `add_sms_sender`). Voice Logica verifies it. An unverified sender does not send.

**"Send an SMS / Viber to this number."**
Not from this plugin: send it from the Voice Logica web app.

## After a change

Say which sender ID is on which agent. Do not print tokens. Ask them to confirm the test SMS arrived.
