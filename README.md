# Voice Logica plugin for Claude

Manage Voice Logica AI phone agents from Claude: agents and their prompts, calls with transcripts and summaries, test scenarios, workflows, phone numbers and SIP trunks, integrations, SMS setup and support tickets.

The plugin connects to the hosted Voice Logica MCP server at https://api.voicelogica.ai/api/v1/mcp/directory. You sign in with your Voice Logica account (OAuth) the first time a tool runs. Every tool acts only on your own company's account (resellers also on their own client companies); the server refuses any other company. Plan upgrades and seat purchases are never charged from Claude: the tools return a link to the Voice Logica billing page, where you review the price and pay.

## Install in Claude Code

```
claude plugin marketplace add voicelogica/claude-plugin
claude plugin install voice-logica@voicelogica
```

## What it includes

- The Voice Logica MCP server (remote, OAuth)
- 18 skills for building and fixing agents, phones, calls and test scenarios, workflows, CRM, e-shop and ERP lookups, calendars, SMS setup, integrations and support tickets, and for going through the instructions your team leaves on calls (`act-on-call-instructions`)

Claude asks before anything that reaches other people, costs money or cannot be undone: placing a call, publishing an agent, deleting, cancelling. Calling a list of people (campaigns) and sending SMS, Viber or email are done in the Voice Logica web app, not from Claude.

## Recordings, transcripts and the people on the call

The plugin reads calls, recordings, transcripts and summaries that are already stored in your Voice Logica account, and it can place one call at a time with your agent after you say yes. Those calls involve other people (your callers, customers and team members), so this is what they are told:

- **They hear that an AI is speaking.** Every call with a Voice Logica AI agent opens by saying that an AI is calling or answering on behalf of your company (AI disclosure, EU AI Act article 50). A call from Claude is refused if the agent's AI disclosure is off.
- **They are told when the call is recorded.** Recording is off unless your company turns it on. When it is on, you must tell the people on the call, as the Recording & Privacy page of the app reminds you: put a recording line in the agent's greeting ("this call is recorded"), turn on the spoken "this call is being recorded" notice for calls between people, and, if you want, give callers a key that stops the recording while the call goes on. Before placing a call, Claude checks that the agent's greeting says the call is recorded, and tells you if it does not.
- **They can ask for their data.** Your company is the controller of these recordings. Export or erase everything held about one person from their contact in the app; recordings follow the retention period you set. See https://docs.voicelogica.ai/agent-configuration/recording/ and https://legal.voicelogica.ai/privacy.

Claude does not start recording anyone on its own: the only recording control it has is pausing or resuming recording on your own live call.

You need a Voice Logica account (free sign-up at https://app.voicelogica.ai). Phone calls need a plan with AI minutes.

## Links

- Documentation: https://docs.voicelogica.ai
- Privacy policy: https://legal.voicelogica.ai/privacy
- Terms: https://legal.voicelogica.ai/terms
- Support: support@voicelogica.ai

## License

MIT
