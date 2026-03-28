# Architecture Deep Dive

This document explains the design decisions behind the Axis Framework and why it works.

---

## The Problem With AI Assistants

Most AI assistant implementations fail because they treat conversations as isolated events. Each session starts fresh. Context is lost. The AI never learns.

This creates three fundamental problems:

1. **Repetition Tax** — You explain the same things over and over
2. **Context Collapse** — Complex projects can't span sessions
3. **No Compounding** — The AI never gets better at serving you specifically

The Axis Framework solves all three.

---

## Core Architecture Principles

### 1. The Workspace as Truth

Everything lives in files. The workspace is the single source of truth for:
- Who the agent is (SOUL.md)
- Who it serves (USER.md)
- What it knows (MEMORY.md, intelligence/)
- What it can do (skills/)
- What it's working on (projects/)

Files are injected into context at session start. The agent reads its own identity, your context, and recent history before doing anything else.

**Why this works:** Language models are stateless by design. The workspace creates *synthetic state* — persistent context that survives across sessions.

### 2. Layered Memory

Memory is organized in layers, from volatile to permanent:

```
┌─────────────────────────────────────────┐
│           CONVERSATION CONTEXT          │  ← Dies when session ends
├─────────────────────────────────────────┤
│             DAILY LOGS                  │  ← Raw capture, recent days
│         (memory/YYYY-MM-DD.md)          │
├─────────────────────────────────────────┤
│            LONG-TERM MEMORY             │  ← Curated, distilled
│              (MEMORY.md)                │
├─────────────────────────────────────────┤
│           CORE IDENTITY                 │  ← Rarely changes
│     (SOUL.md, USER.md, AGENTS.md)       │
└─────────────────────────────────────────┘
```

Information flows downward over time:
- Important conversation details → Written to daily log
- Significant learnings from daily logs → Promoted to MEMORY.md
- Fundamental shifts in identity/purpose → Updated in core files

### 3. Separation of Identity and Knowledge

The framework separates:

- **SOUL.md** — Who the agent *is* (personality, values, style)
- **USER.md** — Who it *serves* (your context, preferences, relationships)
- **MEMORY.md** — What it *knows* (decisions, learnings, history)
- **TOOLS.md** — What it *can access* (environment-specific details)

This separation allows:
- Changing personality without losing knowledge
- Updating your context without rewriting identity
- Adding knowledge without affecting core behavior

### 4. Skill Modularity

Capabilities are packaged as **skills** — self-contained modules with:
- A SKILL.md file (instructions for the agent)
- Supporting scripts (Python, Node, bash)
- Any required assets

Skills can be:
- Added independently
- Shared between agents
- Updated without affecting other capabilities
- Discovered and loaded on-demand

```
skills/
├── github/
│   ├── SKILL.md          ← "How to use GitHub CLI"
│   └── scripts/
│       └── pr-review.sh
├── email-monitor/
│   ├── SKILL.md
│   └── scripts/
│       └── check-inbox.py
└── ...
```

### 5. Proactive Automation

The framework supports two automation patterns:

**Heartbeats** — Periodic polls where the agent checks a task list and acts:
```
HEARTBEAT.md contains:
- Check email for urgent items
- Review calendar for upcoming events
- Update price dashboard
```

**Cron Jobs** — Scheduled tasks that run independently:
```
- Daily brief at 5am
- Weekly report on Sundays
- Price alerts when thresholds hit
```

This transforms the agent from reactive (waits for you) to proactive (acts on your behalf).

---

## Data Flow

### Session Startup

```
1. Agent wakes up
2. Reads SOUL.md → Knows who it is
3. Reads USER.md → Knows who you are
4. Reads AGENTS.md → Knows operating rules
5. Reads MEMORY.md → Knows accumulated context
6. Reads recent daily logs → Knows recent history
7. Ready to operate with full context
```

### During Session

```
1. User sends message
2. Agent operates with full workspace context
3. Important information → Written to daily log
4. Files created/modified → Saved to workspace
5. Session continues with growing context
```

### Session End / Memory Maintenance

```
1. Agent reviews daily logs periodically
2. Significant items → Promoted to MEMORY.md
3. Outdated items → Removed from MEMORY.md
4. MEMORY.md stays lean and high-signal
```

---

## Why This Architecture Scales

### For You
- Context compounds over time
- Less repetition, more leverage
- Agent gets better at serving you specifically

### For the Agent
- Clear identity prevents drift
- Structured memory prevents confusion
- Modular skills enable growth

### For the System
- Files are debuggable and inspectable
- Git versioning tracks all changes
- Portable across platforms

---

## Platform Implementation

### OpenClaw (Full Implementation)

OpenClaw implements this architecture natively:
- Workspace files auto-injected at session start
- Heartbeat/cron systems built-in
- Multi-channel support (Discord, Telegram, etc.)
- Tool calling for file operations

### Claude Projects (Partial)

Claude Projects can approximate this:
- Upload SOUL.md, USER.md, AGENTS.md as project files
- Manually update MEMORY.md periodically
- No automation, but core memory works

### Custom Implementation

Any system with:
- File system access
- Context injection
- Scheduled execution

...can implement this architecture. The principles are platform-agnostic.

---

## Security Considerations

### What to Include
- Operational context (projects, decisions, preferences)
- Non-sensitive business information
- Learning and insights

### What to Exclude
- Passwords and API keys → Use environment variables
- Private financial details → Reference by category, not numbers
- Sensitive personal information → Summarize without specifics

### Access Control
- MEMORY.md contains general knowledge
- Sensitive details stay in secured locations
- Agent knows *that* sensitive data exists, not *what* it contains

---

## Evolution Over Time

The framework is designed to evolve:

**Week 1:** Basic setup — SOUL, USER, AGENTS
**Month 1:** Memory accumulating, patterns emerging
**Month 3:** Deep context, anticipatory behavior
**Month 6+:** Genuine cognitive extension

The agent that serves you in month six is fundamentally different from the one you started with — not because the model changed, but because the *context* changed.

This is the compounding effect. It's why the architecture matters more than the model.

---

*Next: [Workspace Structure](WORKSPACE.md)*
