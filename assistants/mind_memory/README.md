# Memory Assistant (MIND)

A voice assistant that remembers callers across calls. Two Function tools, `mind_recall` and `mind_remember`, read and write long-term memory in [MIND](https://m-i-n-d.ai) through the open-source [`@astramindapp/vapi`](https://github.com/theastraway/mind-vapi) server-URL webhook (MIT).

## Overview

Most assistants forget everything when the call ends. This one looks up what it already knows before answering ("Dana prefers morning appointments"), saves new facts the caller shares, and can optionally store a summary and transcript of every call.

## How It Works

1. You run the `@astramindapp/vapi` webhook (any Node 20+ host, or a fetch handler on Cloudflare Workers, Bun or Next.js).
2. Vapi calls the webhook for each `tool-calls` message. The webhook checks the request with your Bearer or HMAC credential, then:
   - `mind_recall` searches saved entries and the MIND knowledge graph together and returns one short, voice-friendly answer.
   - `mind_remember` saves the sentence as a private MIND entry tagged `vapi`.
3. With `MIND_SAVE_CALLS=1`, each `end-of-call-report` is saved once per call (summary plus transcript), so later calls can recall it.

Recall has a 12 second budget, inside Vapi's 20 second tool timeout. If memory fails, the tool returns a short error so the assistant carries on.

## Project Contents

- `assistant.json`: the assistant, with a system prompt that tells it when to recall and remember.
- `tools/mind_recall.json`, `tools/mind_remember.json`: the two Function tools.

## Setup

1. Get a MIND API key at [m-i-n-d.ai](https://m-i-n-d.ai) → Settings → Developer → API Keys.
2. Start the webhook on a public HTTPS host:

   ```bash
   MIND_API_KEY=mind_... VAPI_WEBHOOK_SECRET=$(openssl rand -hex 32) MIND_SAVE_CALLS=1 npx @astramindapp/vapi
   ```

3. In the Vapi Dashboard, open **Integrations → Server Configuration → Add Custom Credential**, choose **Bearer Token**, and paste the same `VAPI_WEBHOOK_SECRET`.
4. In the JSON files, replace `https://YOUR-MIND-VAPI-HOST/vapi` with your webhook URL and `YOUR_BEARER_CREDENTIAL_ID` with the credential id. Create the two tools, then the assistant, using the tool ids Vapi returns.

## Key Configuration

| Setting | Default | Notes |
|---------|---------|-------|
| `MIND_SAVE_CALLS` | off | Save end-of-call reports. Remove `server` and `serverMessages` from `assistant.json` if you leave it off. |
| `server.timeoutSeconds` | 20 | Recall finishes within 12 seconds. |
| `messages` (request-start) | "One moment, let me check." | Filler line spoken while the tool runs. |

## Notes

- Everyone who calls the assistant shares one MIND memory. For a public phone line, use a separate MIND account for the assistant rather than your personal one.
- Facts saved during a call can be recalled right away.
- Prefer the MCP route? MIND also has an MCP server, but it exposes about 45 tools, which is too many for a voice model. These two tools stay small on purpose.

## Documentation

- [`@astramindapp/vapi` README](https://github.com/theastraway/mind-vapi#readme)
- [Vapi custom tools](https://docs.vapi.ai/tools/custom-tools)
- [Vapi server authentication](https://docs.vapi.ai/server-url/server-authentication)
