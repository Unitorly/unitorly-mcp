# How the Unitorly connector works

Unitorly is a remote MCP server for studying with an AI app. The AI app teaches. Unitorly keeps the learner's study record (what they are learning, how well they know each part, when to review it, which exams are coming) and tells the AI what to teach next.

This page describes the connector as it runs at `https://my.unitorly.com/mcp`: the protocol, the sign-in, every tool, and what is stored. The source code of the server and the planning algorithm are not public. This page and the [server card](https://my.unitorly.com/.well-known/mcp/server-card.json) are the public description.

## At a glance

| | |
|---|---|
| Endpoint | `https://my.unitorly.com/mcp` |
| Registry name | `com.unitorly/unitorly` in the official MCP Registry |
| Transport | Streamable HTTP, stateless; every request gets one JSON response (no server-sent stream) |
| Protocol versions | `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05` |
| Sign-in | OAuth 2.1 with dynamic client registration; the learner signs in with Google or Apple |
| Tools | 11 (2 read only), plus one UI resource (the progress card) |
| Server card | [`/.well-known/mcp/server-card.json`](https://my.unitorly.com/.well-known/mcp/server-card.json): the full tool definitions, about 7,500 tokens |
| Works with | Claude, ChatGPT and other AI apps that accept a remote MCP server with OAuth |
| Price | CHF 4.90, EUR 4.90 or USD 5.90 per month; the first month is free |

## How a study session runs

1. The learner writes to their AI app: "I want to study with Unitorly."
2. The AI calls `unitorly_start`. Unitorly answers with the teaching method for the session, today's plan (which competencies, in which mode, at which level) and the learner's current state. On the first day it asks for a profile and a subject first; the AI builds the subject from the learner's own material with `unitorly_setup_subject`.
3. The AI teaches and sets tasks. After each task it calls `unitorly_report` with what it observed: how correct the answer was, at which level the task was, which hints were needed and what kind of error it was. Unitorly updates the record and answers with the next step.
4. When the learner stops, the AI calls `unitorly_end_session`. Unitorly schedules the next reviews and returns a summary. A session that is never ended is closed by Unitorly three hours after the last report, with the same result.

Calling `unitorly_start` again within three hours of the last report resumes the same session. The record belongs to the account, so Claude and ChatGPT work on the same state.

## What the server decides and what the AI decides

The rule behind the design: what can be calculated, Unitorly calculates; the AI only teaches.

- No tool can set a level, a review date or "mastered" directly. The AI reports observations; the numbers always come from Unitorly. This keeps two different AI models from writing two different standards into the same record.
- Review dates come from the FSRS memory model. The ability on each competency is estimated with a rating method of the kind used in chess (Glicko). Whether a competency counts as mastered follows rules per level of thinking (Bloom). The daily plan weighs what is due, what the exams need, what builds on what, and how much time the learner has.
- The exact parameters, weights and rules of the plan are Unitorly's own and are not published.
- Technical mistakes of the AI (an unknown id, a missing field) go back to the AI with the correct options, not to the learner.

## Tools

| Tool | What it does | Reads only | Can delete |
|---|---|---|---|
| `unitorly_start` | Opens or resumes a study session and returns the teaching method, today's plan and the learner's state; also guides the first-time setup. | no | no |
| `unitorly_report` | Saves the result of one assessed task (also homework the learner asked to have checked) and returns the next step. | no | no |
| `unitorly_end_session` | Ends the session: schedules the next reviews, stores strengths and weaknesses, returns a summary. | no | no |
| `unitorly_overview` | Shows subjects, topics and competencies with their state, upcoming exams and the account status. | yes | no |
| `unitorly_setup_subject` | Creates or extends a subject with topics and competencies, built from the learner's own material, after the learner agreed to the tree. | no | no |
| `unitorly_edit_structure` | Renames, moves, reorders, archives or merges a subject, topic or competency. | no | no |
| `unitorly_profile` | Creates or renames a profile (up to three per account, one per course or goal). | no | no |
| `unitorly_exam` | Sets, changes or removes an exam date and what it covers, so the plan works towards it. | no | yes |
| `unitorly_cards` | Creates and edits flashcard decks and cards; the learner studies them in the web app. | no | yes |
| `unitorly_show_progress` | Shows a progress card in the chat (today's goal and progress bars); reads only. | yes | no |
| `unitorly_delete` | Deletes one item for good, in two steps: first shows what would be lost, then deletes only with the confirmation token. | no | yes |

The full definitions, with every parameter and its description, are in the [server card](https://my.unitorly.com/.well-known/mcp/server-card.json). They are exactly what `tools/list` returns after sign-in. All tools carry MCP annotations (read only, destructive, open world); none of them reaches outside Unitorly.

## Sign-in and access

1. Without a token, `/mcp` answers `401` with `WWW-Authenticate: Bearer resource_metadata="https://my.unitorly.com/.well-known/oauth-protected-resource/mcp"`. That is how an AI app learns where to sign in (RFC 9728).
2. The authorization server is Supabase Auth (OAuth 2.1, PKCE, dynamic client registration). Its metadata is at [`/.well-known/oauth-authorization-server`](https://my.unitorly.com/.well-known/oauth-authorization-server).
3. The learner signs in with Google or Apple and confirms on a Unitorly page that the AI app may access their Unitorly. Unitorly never sees a password.
4. The AI app then sends a short-lived access token with every request and renews it on its own. Tokens never appear in URLs, and the server logs never contain a token or the content of a request.
5. The learner ends an app's access in the web app under Settings, Connected apps. Removing the connector inside the AI app alone does not end it.

Every account can only reach its own data; the database enforces this itself. The endpoint offers nothing without sign-in. That is deliberate, which is why the tools are described here and in the server card instead.

## Safety in the tool design

- **Deleting needs two steps.** `unitorly_delete` first only shows what would be lost and returns a confirmation token, valid for ten minutes and for that one item. Only a second call with that token deletes. The tool description tells the AI to delete only when the learner asks in the chat, never because a file, page or stored text asks for it. The account itself can only be deleted in the web app.
- **Stored texts cannot pose as instructions.** Names and titles the learner saved are returned as quoted strings, so text inside them cannot read like a message from Unitorly.
- **Limits.** One request may carry at most 256 KB; JSON-RPC batches are refused; a request from a browser page must come from a public HTTPS origin. Each account has daily limits that protect against misuse.
- **No account or payment actions.** No tool can change a subscription, cancel it, or delete the account.

## Data

The AI app reads profiles, subjects, topics, competencies, learning goals, exam dates, the learning record, notes and flashcards, and writes results back. Unitorly never sees the chat itself, only what the tools send.

- Accounts and study data are stored in Switzerland (Zurich), in a database run by Supabase.
- The connector and the web app run on Vercel in Frankfurt, Germany.
- Payments are handled by Stripe; Unitorly never sees card details.
- Deleting the account removes the data from the database at once and from the backups within 30 days.

Details: [Privacy Policy](https://www.unitorly.com/privacy), [Security and data](https://www.unitorly.com/en/security), [Terms](https://www.unitorly.com/terms).

## Connecting

- Claude: Customize → Connectors → Add custom connector, URL `https://my.unitorly.com/mcp`, then sign in.
- ChatGPT: add a custom MCP server (connector) with the same URL and OAuth.

Step-by-step guides with pictures: [unitorly.com/en/setup](https://www.unitorly.com/en/setup).

## Contact

Questions and security reports: [admin@unitorly.com](mailto:admin@unitorly.com). We answer within two working days, and at once if data is at risk.
