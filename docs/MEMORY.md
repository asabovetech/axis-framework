# Memory System

The memory system is what separates an agent from a chatbot. This document explains how persistent memory works and how to maintain it.

---

## The Memory Problem

Language models have no native memory. Every conversation starts fresh. Without intervention, your AI forgets:
- Decisions you made together
- Context about your business
- Your preferences
- What worked and what didn't

The Axis Framework solves this with **synthetic memory** — files that persist between sessions and get loaded into context.

---

## Memory Layers

### Layer 1: Conversation Context (Ephemeral)

What's in the current conversation window. Dies when the session ends.

**Role:** Working memory for the current task.
**Persistence:** None.
**Action:** Important items must be written to files before session ends.

### Layer 2: Daily Logs (Short-Term)

Raw capture of what happened each day.

**Location:** `memory/YYYY-MM-DD.md`
**Role:** Detailed record of recent events.
**Persistence:** 7-14 days typically.
**Action:** Review periodically, promote important items to MEMORY.md.

### Layer 3: Long-Term Memory (Curated)

Distilled knowledge that matters across time.

**Location:** `MEMORY.md`
**Role:** Core context loaded every session.
**Persistence:** Indefinite (with maintenance).
**Action:** Keep lean, update regularly, remove outdated items.

### Layer 4: Core Identity (Stable)

Who the agent is and who it serves.

**Location:** `SOUL.md`, `USER.md`, `AGENTS.md`
**Role:** Foundational context.
**Persistence:** Changes rarely.
**Action:** Update only when fundamental shifts occur.

---

## Daily Log Format

Daily logs capture raw events. Don't overthink structure — just write.

```markdown
# 2026-03-28 — Daily Log

## Key Events
- 9:15 AM: Reviewed Q1 financial summary with Marc
- 10:30 AM: Deployed CannaOps worker update (fixed softphone bug)
- 2:00 PM: Manus research tasks completed (6 reports)

## Decisions Made
- Chose "House of Brands" architecture for As Above ecosystem
- Set Founders Circle pricing at $297/month (application-based)

## Things to Remember
- Marc prefers Buffer for social posting (not manual)
- JKD Fire Eater order due April 1 (~$3,850)

## Open Items
- [ ] Configure Manus persona with knowledge injection
- [ ] Connect Stripe to membership site

## Notes
[Free-form capture of anything relevant]
```

**Writing Triggers:**
- Important decision made
- New information learned
- Task completed
- Context that might matter later

**Rule:** If you're unsure whether to log it, log it. Storage is cheap. Lost context is expensive.

---

## MEMORY.md Structure

MEMORY.md is curated long-term memory. It should be:
- **Lean:** Only what matters
- **Organized:** Easy to scan
- **Current:** No outdated information

**Recommended Structure:**

```markdown
# MEMORY.md - Long-Term Memory

## Prime Directive
[Core mission / guiding principle]

## Active Context
[Current priorities, ongoing projects, key deadlines]

## Key People
[Important contacts with relevant context]

## Decisions Log
[Major decisions and their rationale]

## Learned Preferences
[Things discovered through interaction]
- Prefers X over Y
- Always do Z before A
- Never assume B

## Lessons Learned
[Mistakes not to repeat]
- 2026-03-17: Always commit before deploy
- 2026-03-22: Deploy to main branch, not master

## Domain Knowledge
[Important facts about business/life]

## Compliance & Deadlines
[Recurring obligations]
```

---

## Memory Maintenance

### Daily Practice

At end of significant sessions:
1. Scan conversation for important items
2. Write key decisions/learnings to daily log
3. Note any urgent follow-ups

### Weekly Practice

Once per week (or during heartbeats):
1. Review daily logs from the past week
2. Identify items worth keeping long-term
3. Add to appropriate section of MEMORY.md
4. Remove outdated items from MEMORY.md

### The Curation Question

For each item in MEMORY.md, ask:
> "If I started a fresh session tomorrow, would I need to know this?"

If yes → Keep it.
If no → Remove it or move to intelligence/ for reference.

---

## What Goes Where

| Information Type | Location | Example |
|-----------------|----------|---------|
| Today's events | Daily log | "Met with Tim about retail ops" |
| Ongoing project status | MEMORY.md | "CannaOps: Phase 2 active" |
| One-time decision | MEMORY.md (briefly) | "Chose Stripe over Paddle" |
| Detailed analysis | intelligence/ | Full competitive analysis |
| Person's contact info | USER.md | "Tim: tim@company.com" |
| Person's preferences learned | MEMORY.md | "Tim prefers SMS over email" |
| System configuration | TOOLS.md | "API endpoint: https://..." |

---

## Memory Search

As memory grows, you need retrieval. Two approaches:

### Structured Search
Organize MEMORY.md with clear headers. Agent can scan sections.

### Semantic Search
Tools like `memory_search` enable semantic queries across all memory files.

**Best Practice:** Use both. Structure for known categories, search for discovery.

---

## Memory Patterns

### Pattern 1: The Decision Log

Every significant decision gets logged with rationale:

```markdown
## Decisions Log

### 2026-03-28: Chose House of Brands Architecture
- Options considered: Single brand, endorsed brands, house of brands
- Decision: House of brands with sovereign hub
- Rationale: Different audiences need different aesthetics
- Outcome: [Updated after results known]
```

**Why:** When you revisit decisions later, you remember why you made them.

### Pattern 2: The Preference Capture

When you correct the agent, log the preference:

```markdown
## Learned Preferences

- Social posting: Use Buffer API, never manual copy-paste
- Reports: White background, clean tables, no dark themes
- Deployment: Always commit first, never raw wrangler deploy
```

**Why:** The agent won't make the same mistake twice.

### Pattern 3: The Lesson Archive

Mistakes become documented lessons:

```markdown
## Lessons Learned

### Deploy Discipline (2026-03-17)
Lost hours of work by deploying without committing.
Rule: ALWAYS commit before deploy. Use deploy.sh script.

### Branch Targeting (2026-03-22)
Deployed to master instead of main. Site didn't update.
Rule: marctheiler.com uses main branch, always specify.
```

**Why:** Failures become institutional knowledge.

---

## Anti-Patterns

### Don't: Dump everything into MEMORY.md
If MEMORY.md is 50 pages, it's too long. Ruthlessly curate.

### Don't: Let daily logs rot
Old daily logs should be reviewed and archived. Don't keep 100 days of logs.

### Don't: Forget to write things down
"Mental notes" don't survive session restart. If it matters, write it.

### Don't: Include sensitive data verbatim
Store references, not values. "API key stored in ~/.config/service/" not the key itself.

---

## The Compounding Effect

Memory compounds. Every week, your agent knows more:
- More about your preferences
- More about your business
- More about your patterns
- More about what works

After 3 months, the agent that serves you is fundamentally different from the one you started with — not because the model improved, but because the *memory* grew.

This is the power of the framework. Not smarter AI. Smarter *context*.

---

*Next: [Skills System](SKILLS.md)*
