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

The plugin reads calls, recordings, transcripts and summaries that are already stored in your Voice Logica account, and it can place one call at a time with your agent after you say yes. Those calls involve other people (your callers, customers and team members). This is what they are told, and what the server enforces for this plugin:

- **They hear that an AI is speaking.** Every call placed from Claude opens by saying that an AI is calling on behalf of your company. The server refuses the call, and dials nothing, if the agent's AI disclosure is off.
- **They hear that the call is recorded.** A recorded call placed from Claude says "this call is being recorded" right after the greeting, unless the greeting already says it. Agents created from Claude say the same sentence on every recorded call they take or make. A call that is not recorded never says it.
- **Recording goes on only with its notice.** From Claude, recording of calls between people (for the whole company, one user or one extension) is turned on only together with the spoken notice "this call is being recorded", which both sides hear when the call connects. While recording stays on, Claude cannot turn that notice off, nor an agent's recording sentence.
- **They can stop or ask about the recording.** You can give callers a key that stops the recording while the call goes on, and they can ask your company for what is held about them: export or erase everything for one person from their contact in the app. Recordings are deleted after the retention period you set.

Your company decides which calls are recorded and is the controller of those recordings. For calls set up outside Claude (agents created in the web app, existing settings), the Recording & Privacy page of the app reminds you to tell callers, and the same notices are available there. Claude never records anyone by itself: it can turn recording on only together with its notice, and pause or resume recording on your own live call. See https://docs.voicelogica.ai/agent-configuration/recording/ and https://legal.voicelogica.ai/privacy.

## Links

- Documentation: https://docs.voicelogica.ai
- Privacy policy: https://legal.voicelogica.ai/privacy
- Terms: https://legal.voicelogica.ai/terms
- Support: support@voicelogica.ai

## License

MIT
