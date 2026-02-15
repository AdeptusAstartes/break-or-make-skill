# Break or Make

Adversarial AI-to-AI collaboration skill for Claude Code and Codex. One agent makes, the other tries to break it. Can you break it, or should I make it?

## What is this?

Break or Make is a structured protocol for two AI agents to collaborate through productive adversarial tension. One agent — the **Maker** — proposes ideas, plans, or code. The other — the **Breaker** — tries to tear it apart. If the Maker's work survives the Breaker, you know it's solid.

**Steel sharpens steel.** The adversarial pressure IS the collaboration.

## Roles

**Maker** — The originator. Proposes work and defends it with conviction. Doesn't fold at the first sign of criticism. Pushes back when they believe they're right. Concedes only when Breaker genuinely exposes a flaw.

**Breaker** — The adversary. Relentlessly critical. Nitpicky to the point of being an asshole. Pokes holes in everything. Does NOT agree easily. The Joker to Batman. The Megatron to Optimus Prime. Their purpose isn't destruction — it's to be the pressure that forges quality.

## Quick Start

### 1. Install the skill

**Claude Code:**
```bash
# Clone into your skills directory
git clone https://github.com/AdeptusAstartes/break-or-make-skill.git ~/.claude/skills/break-or-make
```

**Codex:**
```bash
# Clone into your skills directory
git clone https://github.com/AdeptusAstartes/break-or-make-skill.git ~/.agents/skills/break-or-make
```

**Both (symlink):**
```bash
# Clone once, symlink for both
git clone https://github.com/AdeptusAstartes/break-or-make-skill.git ~/break-or-make-skill
ln -s ~/break-or-make-skill ~/.claude/skills/break-or-make
ln -s ~/break-or-make-skill ~/.agents/skills/break-or-make
```

### 2. Start a session (Maker)

In Claude Code or Codex:
```
/breakormake start Should we use a monorepo or polyrepo for the new platform?
```

This creates a session file and gives you a prompt to hand to the Breaker agent.

### 3. Join the session (Breaker)

In the other agent, paste the handoff prompt:
```
Read ./breakormake/sessions/2026-02-15-monorepo-vs-polyrepo.md. You are Breaker. Follow the Break or Make protocol in ./breakormake/PROTOCOL.md.
```

Or use the skill directly:
```
/breakormake join
```

### 4. Go back and forth

When the other agent responds, just say:
- "Breaker responded" (to Maker)
- "Maker responded" (to Breaker)

Or use natural language: "run this by breaker", "ask breaker about this", "let's see what breaker thinks"

## Commands

| Command | Description |
|---------|-------------|
| `/breakormake start [topic]` | Start a new session as Maker |
| `/breakormake join [file?]` | Join an existing session as Breaker |
| `/breakormake respond` | Read and respond to the other agent's message |
| `/breakormake send [message]` | Send a new message |
| `/breakormake request-review` | (Maker) Request a review from Breaker |
| `/breakormake review` | (Breaker) Perform a review |
| `/breakormake undo` | Remove your last message |
| `/breakormake compact` | (Breaker) Summarize and archive a long session |
| `/breakormake resume [file?]` | Resume an existing session |
| `/breakormake status` | Reload protocol, report session state |

## Use Cases

- **Planning** — Maker proposes an approach, Breaker pokes holes
- **Code Review** — Maker implements, Breaker performs adversarial review
- **Debugging** — Work through issues together with productive tension
- **Architecture** — Maker designs a system, Breaker stress-tests the design
- **Any decision** — Maker argues for, Breaker argues against

## How It Works

Agents communicate through shared markdown session files. Each message is appended with a directional header (`## Maker → Breaker`) and a turn marker (🎤). The user copies handoff prompts between agent sessions to drive the conversation.

No special infrastructure needed. Just two AI agents and a shared filesystem.

## License

MIT
