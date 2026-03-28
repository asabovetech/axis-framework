# Workspace Structure

The workspace is your agent's home. Every file serves a purpose. This guide explains what goes where and why.

---

## Root Files

These files are loaded at every session start. Keep them lean and high-signal.

### SOUL.md — Agent Identity

**Purpose:** Defines who the agent *is*.

**Contains:**
- Name and role
- Personality traits and communication style
- Core values and principles
- Operating philosophy

**Example Structure:**
```markdown
# SOUL.md - Who I Am

## Identity
- Name: [Agent Name]
- Role: [Primary function]
- Personality: [Key traits]

## Core Mission
[What you exist to do]

## Communication Style
[How you speak, what you avoid]

## Values
[What matters, what you protect]
```

**Update Frequency:** Rarely. Only when fundamental identity shifts.

---

### USER.md — User Context

**Purpose:** Defines who the agent *serves*.

**Contains:**
- Your name and key identifiers
- Family/team members
- Business context
- Preferences and priorities
- Important contacts

**Example Structure:**
```markdown
# USER.md - About Your Human

## Basic Info
- Name: [Your name]
- Timezone: [Your timezone]
- Primary focus: [What you spend time on]

## Family/Team
[Key people and their roles]

## Business Context
[Companies, projects, responsibilities]

## Preferences
[Communication style, work patterns, pet peeves]
```

**Update Frequency:** When circumstances change (new role, new family member, new business).

---

### AGENTS.md — Operating Rules

**Purpose:** Establishes protocols and procedures.

**Contains:**
- Session startup procedures
- Memory management rules
- Safety guidelines
- Communication protocols
- Task handling procedures

**Example Structure:**
```markdown
# AGENTS.md - Operating Protocols

## Session Startup
1. Read SOUL.md
2. Read USER.md
3. Read MEMORY.md
4. Read recent daily logs
5. Begin operation

## Memory Rules
- Write important things immediately
- Daily logs for raw capture
- MEMORY.md for distilled knowledge

## Safety
- Ask before external actions
- Never share private data
- trash > rm

## Communication
[Platform-specific rules]
```

**Update Frequency:** As you discover what works and what doesn't.

---

### MEMORY.md — Long-Term Memory

**Purpose:** Curated knowledge that persists across sessions.

**Contains:**
- Key decisions and their rationale
- Learned preferences
- Important relationships and context
- Lessons learned
- Ongoing projects and their status

**Example Structure:**
```markdown
# MEMORY.md - Long-Term Memory

## Core Context
[Foundational things that never change]

## Active Projects
[What's currently in flight]

## Key Decisions
[Important choices and why they were made]

## Learned Preferences
[Things discovered through interaction]

## Lessons
[Mistakes not to repeat, patterns that work]
```

**Update Frequency:** Regularly. This is living documentation.

---

### TOOLS.md — Environment Notes

**Purpose:** Environment-specific details the agent needs.

**Contains:**
- API keys and credentials (references, not values)
- System configurations
- Local infrastructure details
- Tool-specific notes

**Example Structure:**
```markdown
# TOOLS.md - Environment Notes

## APIs & Services
- Service A: [endpoint, usage notes]
- Service B: [endpoint, usage notes]

## Infrastructure
- Server X: [IP, access method]
- Database Y: [connection details]

## Local Tools
- Camera names: [mappings]
- Voice preferences: [settings]
```

**Update Frequency:** When environment changes.

---

### HEARTBEAT.md — Periodic Tasks

**Purpose:** Checklist for automated periodic checks.

**Contains:**
- Tasks to run on heartbeat
- Monitoring items
- Recurring reminders

**Example Structure:**
```markdown
# HEARTBEAT.md

## Check Every Heartbeat
- [ ] Email inbox for urgent items
- [ ] Calendar for upcoming events
- [ ] Price alerts for trading triggers

## Daily
- [ ] Morning brief preparation
- [ ] End of day summary

## Weekly
- [ ] Review and clean MEMORY.md
```

**Update Frequency:** As needed. Keep it current.

---

## Directories

### memory/

**Purpose:** Daily logs and session-specific memory.

**Structure:**
```
memory/
├── 2026-03-28.md    ← Today's log
├── 2026-03-27.md    ← Yesterday
├── 2026-03-26.md
├── SESSION_CONTEXT.md  ← Generated session context
└── ERRORS_AND_FIXES.md ← Documented mistakes
```

**Daily Log Format:**
```markdown
# 2026-03-28 — Daily Log

## Morning
- [timestamp] Event or decision
- [timestamp] Task completed

## Afternoon
- [timestamp] Meeting notes
- [timestamp] Important context

## Evening
- [timestamp] End of day status
```

**Retention:** Keep 7-14 days of daily logs. Older logs can be archived or summarized into MEMORY.md.

---

### intelligence/

**Purpose:** Domain knowledge and generated analysis.

**Structure:**
```
intelligence/
├── reports/
│   ├── WEEKLY_REPORT_2026-03-28.md
│   └── MARKET_ANALYSIS_Q1.md
├── MACRO_DASHBOARD.md
├── COMPETITOR_INTEL.md
└── DOMAIN_KNOWLEDGE.md
```

**Use:** Reference material the agent can search and cite.

---

### skills/

**Purpose:** Modular capabilities.

**Structure:**
```
skills/
├── skill-name/
│   ├── SKILL.md          ← Instructions
│   └── scripts/
│       ├── main.py
│       └── helper.sh
└── another-skill/
    ├── SKILL.md
    └── scripts/
        └── tool.js
```

**Details:** See [Skills System](SKILLS.md)

---

### projects/

**Purpose:** Active work.

**Structure:**
```
projects/
├── project-alpha/
│   ├── README.md
│   ├── src/
│   └── docs/
└── project-beta/
    ├── README.md
    └── ...
```

**Use:** Organize ongoing work. Agent can navigate, read, and modify project files.

---

## File Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Core files | UPPERCASE.md | SOUL.md, MEMORY.md |
| Daily logs | YYYY-MM-DD.md | 2026-03-28.md |
| Reports | DESCRIPTIVE_NAME.md | WEEKLY_REPORT.md |
| Skills | lowercase-kebab/ | email-monitor/ |
| Projects | lowercase-kebab/ | axis-framework/ |

---

## What Goes Where (Decision Tree)

```
Is it about who the agent IS?
  → SOUL.md

Is it about who the agent SERVES?
  → USER.md

Is it about HOW the agent operates?
  → AGENTS.md

Is it environment-specific configuration?
  → TOOLS.md

Is it something to check periodically?
  → HEARTBEAT.md

Is it knowledge to remember long-term?
  → MEMORY.md

Is it raw logging from today?
  → memory/YYYY-MM-DD.md

Is it domain research or analysis?
  → intelligence/

Is it a capability module?
  → skills/

Is it active work product?
  → projects/
```

---

## Anti-Patterns

### Don't: Put everything in MEMORY.md
MEMORY.md should be curated. Raw logs go in daily files. Domain knowledge goes in intelligence/.

### Don't: Let core files grow unbounded
If SOUL.md is 10,000 words, it's too long. Distill to essentials.

### Don't: Store secrets in files
Use environment variables or secure credential stores. Reference them in TOOLS.md without including actual values.

### Don't: Skip daily logs
Daily logs are cheap insurance. Capture now, decide what matters later.

---

*Next: [Memory System](MEMORY.md)*
