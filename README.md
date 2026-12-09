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

Claude asks before anything that reaches other people, costs money or cannot be undone: placing a call, publishing an agent, deleting, cancelling. Every call opens by saying that an AI is calling. Calling a list of people (campaigns) and sending SMS, Viber or email are done in the Voice Logica web app, not from Claude.

You need a Voice Logica account (free sign-up at https://app.voicelogica.ai). Phone calls need a plan with AI minutes.

## Links

- Documentation: https://docs.voicelogica.ai
- Privacy policy: https://legal.voicelogica.ai/privacy
- Terms: https://legal.voicelogica.ai/terms
- Support: support@voicelogica.ai

## License

MIT
