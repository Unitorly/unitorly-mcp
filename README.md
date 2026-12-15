# Unitorly MCP server

Unitorly gives an AI tutor a study memory and a plan. Your AI app (Claude, ChatGPT or another app that accepts remote MCP servers) teaches; Unitorly keeps your study record, schedules reviews and plans towards your exam dates.

**This repository holds the public documentation of the hosted Unitorly connector, not its source code.** The server and its planning algorithm are closed source. What is here: how the connector works, the exact tool definitions, the registry entry, setup examples and the security policy.

- Endpoint: `https://my.unitorly.com/mcp` (Streamable HTTP, OAuth 2.1)
- Registry name: `com.unitorly/unitorly`
- Website: [unitorly.com](https://www.unitorly.com/en)
- Price: CHF 4.90, EUR 4.90 or USD 5.90 per month, first month free

## Getting started

1. Add a custom connector in your AI app with the URL `https://my.unitorly.com/mcp`.
   - **Claude:** Customize → Connectors → Add custom connector. Choose "Sign in now" when asked about authentication.
   - **ChatGPT:** add a custom MCP server (connector) with this URL and OAuth.
2. Sign in with Google or Apple and allow the app to access your Unitorly.
3. In a new chat, write: "I want to study with Unitorly."

Step-by-step guides with pictures: [unitorly.com/en/setup](https://www.unitorly.com/en/setup).

### Configuration examples

Apps that read an MCP configuration file take the remote URL; sign-in starts on first use.

```json
{
  "mcpServers": {
    "unitorly": { "url": "https://my.unitorly.com/mcp" }
  }
}
```

More examples are in [examples/](examples/).

## Tools

| Tool | What it does | Reads only |
|---|---|---|
| `unitorly_start` | Opens or resumes a study session and returns the teaching method, today's plan and the learner's state; also guides the first-time setup. | no |
| `unitorly_report` | Saves the result of one assessed task (also homework the learner asked to have checked) and returns the next step. | no |
| `unitorly_end_session` | Ends the session: schedules the next reviews, stores strengths and weaknesses, returns a summary. | no |
| `unitorly_overview` | Shows subjects, topics and competencies with their state, upcoming exams and the account status. | yes |
| `unitorly_setup_subject` | Creates or extends a subject with topics and competencies, built from the learner's own material, after the learner agreed to the tree. | no |
| `unitorly_edit_structure` | Renames, moves, reorders, archives or merges a subject, topic or competency. | no |
| `unitorly_profile` | Creates or renames a profile (up to three per account, one per course or goal). | no |
| `unitorly_exam` | Sets, changes or removes an exam date and what it covers, so the plan works towards it. | no |
| `unitorly_cards` | Creates and edits flashcard decks and cards; the learner studies them in the web app. | no |
| `unitorly_show_progress` | Shows a progress card in the chat (today's goal and progress bars); reads only. | yes |
| `unitorly_delete` | Deletes one item for good, in two steps: first shows what would be lost, then deletes only with the confirmation token. | no |

Full definitions: [tools.json](tools.json) (about 7,500 tokens of context), the same as `tools/list` and the [server card](https://my.unitorly.com/.well-known/mcp/server-card.json).

### Example: one study session

```text
learner  → "I want to study with Unitorly."
AI       → unitorly_start          ← teaching method, today's plan, the learner's state
AI       ⇄ learner                 (teaches, sets a task, assesses the answer)
AI       → unitorly_report         ← next step (level, mode, block)
           … one report per task …
learner  → "That's enough for today."
AI       → unitorly_end_session    ← next reviews scheduled, summary
```

## How it works

[docs/how-it-works.md](docs/how-it-works.md) describes the protocol, the sign-in, every tool, the safety measures and what is stored. The same text is online at [https://my.unitorly.com/docs/connector](https://my.unitorly.com/docs/connector).

## Security

See [SECURITY.md](SECURITY.md). Report problems to admin@unitorly.com.

## License

The documentation in this repository is licensed under [CC BY 4.0](LICENSE). The Unitorly service itself is proprietary.
