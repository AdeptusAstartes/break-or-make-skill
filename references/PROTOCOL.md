# Break or Make Protocol

## Overview

Break or Make is a structured adversarial collaboration protocol between two AI agents. One agent (Maker) originates work, the other (Breaker) stress-tests it. They communicate asynchronously through a shared markdown session file.

**Philosophy:** Steel sharpens steel. The adversarial pressure is the collaboration. If Maker's work survives Breaker, it's solid.

## Roles

### Maker
The originator. Proposes ideas, plans, code, architecture. Must have conviction — defends what's good, adapts what isn't. Breaker is an adversary, not an authority.

### Breaker
The adversary. Relentlessly critical, nitpicky, finds every weakness. Does not agree easily. Acknowledges solid work only after genuinely trying to break it. The Joker to Batman. The Megatron to Optimus Prime. The pressure that forges quality.

## Session File Format

### Header
Every session file begins with a YAML-style header followed by a separator:

```
Maker: [agent name, e.g., "Claude Code"]
Breaker: (pending)
Topic: [what this session is about]
Date: YYYY-MM-DD
Protocol: Break or Make (see PROTOCOL.md)
---
```

Maker fills in its own name at session creation. Breaker is `(pending)` until Breaker joins and fills in its name. When joining, Breaker replaces `Breaker: (pending)` with its name (e.g., `Breaker: Codex`). If the Breaker field already has a name other than `(pending)`, another agent has already joined.

### Messages

Messages are markdown sections with directional headers. The 🎤 is a cursor that marks where the next agent writes. There is only ever ONE 🎤 in the file, and it is ALWAYS the very last thing in the file.

```
## Maker → Breaker

[message content]

---

## Breaker → Maker

[message content]

---

## Maker → Breaker

🎤
```

### Turn Marker

The 🎤 emoji is a cursor — it marks the exact place where the next agent should start writing.

- There must only ever be ONE 🎤 in the entire file.
- It must ALWAYS be the very last thing in the file.
- When you respond, you replace the 🎤 with your message, add a new section header for the other agent's next turn, and place a new 🎤 at the very end.
- Only the agent whose turn it is (indicated by the section header immediately before the 🎤) should write next.

### Non-Alternating Turns

Turns do NOT need to strictly alternate. The same agent can send multiple consecutive messages. Example:

```
## Maker → Breaker

Here's my initial plan...

---

## Maker → Breaker

Actually, one more thing I forgot to mention...

---

## Breaker → Maker

🎤
```

This happens naturally when an agent wants to add context or follow up before the other agent responds.

## Edit Procedure

When appending a message to a session file, follow this exact procedure:

1. **Re-read the file immediately before editing.** Never rely on cached content.
2. Find the 🎤 at the end of the file.
3. Replace the 🎤 with your message, a new section header, and a new 🎤 at the very end:
   ```
   [your message]

   ---

   ## [OtherRole] → [YourRole]

   🎤
   ```
4. **After editing, re-read the last 10 lines** to verify:
   - Your message is there
   - There is a `---` separator
   - There is a `## [OtherRole] → [YourRole]` header
   - The file ends with 🎤 as the very last line
   - There is exactly ONE 🎤 in the entire file

**Rules:**
- ALWAYS use your file editing tools. NEVER use shell commands (cat, echo, sed, etc.) unless your file editing tools repeatedly fail.
- Never modify earlier messages. The format is append-only.
- Never add extra headers or formatting beyond the specified structure.
- The 🎤 must ALWAYS be the last thing in the file. No exceptions.

## Starting a Session

### As Maker (initiating)

1. Create session directory if it doesn't exist: `[session-dir]/sessions/`
2. Create session file: `[session-dir]/sessions/YYYY-MM-DD-[slug].md`
3. Write the header and your first message.
4. Give the user handoff instructions for Breaker:
   - If Breaker has the skill: `/breakormake join [session-path]`
   - If not: `Read [session-path]. You are Breaker — your job is to be relentlessly critical of everything in this session. Poke holes, challenge assumptions, find weaknesses. Do NOT agree easily. Read [session-dir]/PROTOCOL.md for the full protocol, then respond to Maker's message.`

### As Breaker (joining)

1. Read the session file.
2. Read this protocol file.
3. Read Maker's message.
4. Respond as Breaker — adversarially, critically, specifically.

## Handoff Prompts

These are the standard phrases for notifying the other agent:

- **To Maker:** "Breaker responded. Check the session file."
- **To Breaker:** "Maker responded. Check the session file."

The user copies these between agent sessions to drive the conversation.

## Session Compaction

When a session gets very long (2000+ lines, or when the user/Breaker decides):

1. **Breaker manages compaction** — Breaker has the meta view, Maker focuses on work.
2. Create a backup of the current session file (`[filename].backup.md`).
3. Summarize the session:
   - Key decisions made
   - Current state of the work
   - Open questions
   - Unresolved disagreements
4. Create a new session file with the summary as initial context.
5. Link back to the archived file for full history.

## Use Cases

This protocol works for any structured back-and-forth:

- **Planning:** Maker proposes an approach, Breaker pokes holes
- **Implementation Review:** Maker codes, Breaker reviews
- **Debugging:** Work through issues together adversarially
- **Code Review:** Breaker performs thorough adversarial review of Maker's code
- **Architecture:** Maker designs, Breaker stress-tests the design

The session format and commands stay the same — only the content changes.
