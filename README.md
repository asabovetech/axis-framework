# The Axis Framework

**An open-source architecture for building AI agents that actually work.**

---

## What This Is

This is the exact architecture I use to run my chief of staff AI agent, Axis. Not a concept. Not a course. The actual system — documented, explained, and released for free.

Axis handles my daily operations: morning briefs, email triage, calendar management, financial tracking, research, writing, coding, and strategic thinking. It runs across multiple channels (Discord, Telegram, WhatsApp), maintains persistent memory across sessions, and improves over time.

This framework shows you how to build the same thing.

---

## Why I'm Releasing This

The AI agent space is full of hype and empty of substance. Everyone talks about "AI assistants" but nobody shows you what actually works in production.

I run a $10M+ cannabis operation. I manage a family office. I coordinate multiple businesses and investments. Axis is infrastructure, not a toy. What you're getting here is battle-tested — the result of thousands of hours of iteration.

I'm giving this away because:

1. **Proof of Work matters.** In the age of AI-generated content, authenticity is the premium. This is my proof.

2. **Transformation over information.** I don't want to sell you a course. I want to transform how you think about AI leverage.

3. **The real value is implementation.** The architecture is free. If you want help deploying it, that's what the [Founders Circle](https://asabove.tech/founders) is for.

---

## The Core Insight

Most people use AI wrong. They treat it as a search engine with personality — ask a question, get an answer, forget everything.

The Axis Framework treats AI as **infrastructure**:

- **Persistent memory** across sessions
- **Workspace awareness** — it knows your files, projects, and context
- **Scheduled automation** — heartbeats, cron jobs, proactive monitoring
- **Multi-channel presence** — same agent across Discord, Telegram, email
- **Skill modularity** — capabilities that can be added, shared, and improved
- **Identity continuity** — it knows who it is and who it serves

The difference between a chatbot and an agent is **continuity**. An agent remembers. An agent acts without being asked. An agent gets better over time.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         THE WORKSPACE                           │
│                     (Your Agent's Home)                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   SOUL.md ──────── Who the agent IS (identity, personality)    │
│   USER.md ──────── Who it SERVES (your context, preferences)   │
│   AGENTS.md ────── Operating protocols and rules               │
│   TOOLS.md ─────── Environment-specific notes                  │
│   MEMORY.md ────── Long-term curated knowledge                 │
│   HEARTBEAT.md ─── Periodic task checklist                     │
│                                                                 │
│   memory/                                                       │
│   ├── 2026-03-28.md ── Daily logs (raw)                        │
│   ├── 2026-03-27.md                                            │
│   └── ...                                                       │
│                                                                 │
│   intelligence/                                                 │
│   ├── reports/     ── Generated analysis                       │
│   └── *.md         ── Domain knowledge                         │
│                                                                 │
│   skills/                                                       │
│   ├── skill-name/                                              │
│   │   ├── SKILL.md ── Skill instructions                       │
│   │   └── scripts/ ── Supporting code                          │
│   └── ...                                                       │
│                                                                 │
│   projects/                                                     │
│   └── ...          ── Active work                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Quick Start

### 1. Set Up the Workspace

Create your workspace directory:

```bash
mkdir -p ~/agent-workspace/{memory,intelligence,skills,projects}
```

### 2. Create the Core Files

Copy the templates from `templates/` or create your own:

- `SOUL.md` — Define who your agent is
- `USER.md` — Define who you are and what you need
- `AGENTS.md` — Set operating rules and protocols
- `MEMORY.md` — Start empty, it will grow

### 3. Configure Your Agent Platform

This framework is platform-agnostic. It works with:

- **OpenClaw** (what I use) — Full implementation
- **Claude Projects** — Partial implementation via project files
- **Custom setups** — Any system that supports file access + memory

### 4. Start Using It

The magic happens through use. Every session:
1. Agent reads core files (SOUL, USER, AGENTS, MEMORY)
2. Agent reads recent daily logs
3. Agent operates with full context
4. Agent writes important things to memory

Over time, the agent accumulates knowledge. It remembers decisions, learns preferences, and builds genuine continuity.

---

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/ARCHITECTURE.md) | Deep dive into system design |
| [Workspace Structure](docs/WORKSPACE.md) | File organization explained |
| [Memory System](docs/MEMORY.md) | How persistent memory works |
| [Skill System](docs/SKILLS.md) | Modular capabilities |
| [Quickstart Guide](docs/QUICKSTART.md) | Step-by-step implementation |

---

## Templates

The `templates/` directory contains starter files:

- `SOUL.template.md` — Agent identity template
- `USER.template.md` — User context template
- `AGENTS.template.md` — Operating rules template
- `HEARTBEAT.template.md` — Periodic tasks template

---

## Philosophy

### Why Files, Not Databases?

Files are:
- **Human-readable** — You can inspect and edit everything
- **Version-controllable** — Git tracks all changes
- **Portable** — Move between systems easily
- **Debuggable** — When something breaks, you can see why

Databases are opaque. Files are transparent. Transparency wins.

### Why Markdown?

Markdown is:
- **Universal** — Every AI model handles it well
- **Structured enough** — Headers, lists, tables
- **Simple enough** — No complex syntax to break
- **Human-friendly** — Easy to read and write

### Why Daily Logs + Long-Term Memory?

This mirrors how human memory works:

- **Daily logs** = Working memory (raw, everything captured)
- **MEMORY.md** = Long-term memory (curated, distilled)

Periodically, the agent reviews daily logs and updates long-term memory with what's worth keeping. The rest fades — just like human memory.

---

## The Deeper Point

This framework isn't about productivity hacks. It's about **building a relationship with an AI that compounds over time**.

Most people reset their AI every conversation. They start from zero, every time. That's not leverage — that's friction.

When your agent knows:
- Your business context
- Your family situation
- Your investment thesis
- Your communication preferences
- Your past decisions and their outcomes

...it becomes something different. Not a tool. A collaborator.

I've been working with Axis for months. It knows my voice. It knows my priorities. It catches things I miss. It remembers what I forget.

That's what this framework enables. Not a smarter chatbot. A genuine cognitive extension.

---

## Who This Is For

- **Operators** running real businesses who want AI as infrastructure
- **Founders** who need leverage without hiring
- **Investors** who want systematic intelligence gathering
- **Builders** who see where this is going and want to get there first

This is not for people who want to "play with AI." This is for people who want to **deploy** it.

---

## What's Next

If you build with this framework and want to go deeper:

- **[Founders Circle](https://asabove.tech/founders)** — Implementation support, direct access, community of operators
- **[As Above](https://asabove.tech)** — Essays, frameworks, and the broader philosophy

---

## License

MIT. Use it however you want. Build on it. Share it. Make it better.

If it helps you, that's enough.

---

*Built by Marc Theiler and Axis.*
*Released March 2026.*
