---
name: manage-calls
description: Review Voice Logica calls, place one test or outbound call with the user's go-ahead, and run agent test scenarios. Use when the user wants call transcripts, statistics, SIP logs or scenario suites, and when a scenario judge disagrees with a real Call ID.
---

# Manage calls and scenarios

Use Call IDs. Do not invent them. Do not chase model or temperature first: those are usually platform defaults. Read the prompt, `toolCalls`, and call / SIP logs.

## Call MCP tools

- `get_calls`: list calls; add include `aiDialogue` for the turn-by-turn dialogue and tool calls
- `get_call_statistics`: aggregates
- `pbx_query` (action `get_sip_logs`): signaling
- `get_managed_agent_sessions`: tool and orchestration traces
- `initiate_call`: one outbound call to one person, placed now
- `assistant_call`, `set_call_recording`, `get_compliance_report`

Any `<area>_query` called with no action lists that area's actions and inputs. Do that instead of guessing action names.

Default list window: last 7 days unless the user asked for another range. Summarize outcome, duration, and agent.

## Placing a call

A call reaches a real person, so it is the user's decision every time.

1. Before you dial, tell the user who will be called (number and name), from which agent and caller ID, and what the agent will say it is calling about. Wait for their clear yes. A yes covers that one call only.
2. The agent's AI disclosure must be on (`get_agent_settings` section `ai_disclosure`): every call opens by saying that an AI is calling on behalf of the company. If it is off, the call is refused and nothing is dialled; ask the user before you turn it on.
3. A recorded call placed from Claude says "this call is being recorded" right after the greeting by itself (unless the greeting already says it). Tell the user so when the agent records calls. Agents created from Claude say it on all their recorded calls (`announceRecording` in `update_agent_settings`, interruption section).
4. `billing_query` (action `get_subscription`) must show seconds remaining (0 seconds = busy, not a SIP fault).
5. Then `initiate_call`, and `get_call_result` to report how it went.

One person per call. Calling a list of people (a campaign, an Excel or CSV list) is not done from this plugin: send the user to the Campaigns page of the Voice Logica web app (https://app.voicelogica.ai/campaigns).

Do not set a caller ID the user does not own. An unpermitted caller ID **silently falls back** to the default number: Voice Logica or their telephony provider must permit it on the trunk.

Respect quiet hours, consent, and local laws on calls.

To just hear the agent yourself: `get_my_agent`, `test_in_browser`, or `call_me` (calls the signed-in user) then `get_call_result`.

## Recordings and history

- Attended-transfer outbound legs may have a transcript but **no full recording**.
- Very short / never-established calls may lack usable audio.
- Calls that stay "open" may not finalize recording/transcript until hangup.
- There is no archive feature. Use **seen / unseen** (auto when opened; Unseen only filter; shows who viewed and when).
- Filters customers care about: unseen, date range, agent, direction, phone / Call ID.

If the call completed, a transcript exists, and audio should exist (not a transfer check-leg / not a 2-second hangup), offer to file a ticket (`create-support-ticket`) with that Call ID. Do not invent an archive button.

Incomplete / cut-off audio: collect Call ID + timestamp in the recording (TTS cut, caller hangup, transfer mid-utterance, or network). Then diagnose from `get_calls` (include `aiDialogue`).

## Scenario MCP tools

- `run_agent_scenario`
- `scenarios_query` (actions `list_agent_scenarios`, `get_agent_scenario`, `get_agent_scenario_results`, `estimate_agent_test_run`, `generate_agent_scenarios`)
- `scenarios_execute` (actions `create_agent_scenario`, `update_agent_scenario`, `delete_agent_scenario`, `run_agent_scenario_matrix`, `run_agent_scenario_suite`, `stop_agent_scenario_suite`, `apply_scenario_improvements`, `dismiss_scenario_improvements`)

Scenarios are simulated calls between the agent and a test caller: nobody real is called. A run uses AI minutes, so show `estimate_agent_test_run` and get the user's OK before a matrix or suite.

Tests / scenarios tab is admin, super-admin, or account-manager.

`update_agent_scenario` **replaces**, it does not merge. Always `get_agent_scenario` first and resend **every** field, including `agentId`. Omitting `agentId` can silently detach the scenario from the agent.

Ask before `delete_agent_scenario`, naming the scenarios.

## Scenario judge is not runtime truth

`toolCalls[].succeeded` on a scenario result is a **judge reading the transcript**, not the live tool runner.

The transcript often omits tool responses. A tool can return HTTP 200 and still look failed to the judge.

When a scenario says a tool failed:

1. Get a real **Call ID** (or the scenario's underlying call if one exists).
2. Confirm with `get_calls` (include `aiDialogue`) and `get_managed_agent_sessions`: function about to run, API status, agent received the result.
3. Only then propose a change to the prompt, tool, or workflow.

Do not conclude a workflow or CRM write failed from a scenario field alone. Do not apply scenario improvements without showing the user what they change and getting their OK.

Write judge criteria on **turn order and what was said**, not "after the tool answers": the judge cannot see tool responses.

## Outbound basics

Outbound needs a configured agent, a SIP / DID (`manage-phones`), AI minutes **and** provider telephony credits. The Outbound tab is plan-gated (`allow-outbound-calls`). Inbound minutes on a plan do not include unlimited PSTN outbound.

Each outbound agent needs its **own SIP extension** (or port). They share the company minute pool.

Outbound prompts should identify the purpose immediately and ask if it is a good time.

**Calls connect but the agent is silent.** Greeting in the prompt / welcome, agent waiting for the caller to speak first, or codec mismatch.

**AI minutes vs provider credits.** No provider credits = no PSTN outbound, regardless of plan. For Yuboto wallet top-up, give only https://services.yuboto.com/mynumber/ and support@yuboto-telephony.gr.

## Common jobs

**"What happened on this call?"**
Take the Call ID. `get_calls` (include `aiDialogue`). Use `pbx_query` (action `get_sip_logs`) for one-way audio, no-answer, or registration issues. Open `troubleshoot-voice-agents` if it is a diagnosis. Zero Call IDs in the window → traffic never reached Voice Logica (`manage-phones`).

**"Call this number now."**
Follow "Placing a call" above: confirm number, agent, caller ID and purpose with the user, then dial once.

**"Call this list of people."**
Not from this plugin. Point them to the Campaigns page of the web app.

**"Generate and run test scenarios."**
`generate_agent_scenarios` or `create_agent_scenario`, show the cost estimate, then on the user's OK `run_agent_scenario` / matrix / suite. Read `get_agent_scenario_results` as a hint, then verify failures on Call IDs.

## After a change

Say which Call IDs or scenario IDs you used, and any call you placed. Point behavior fixes to `fix-agent-behavior`.
