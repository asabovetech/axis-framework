# Quickstart Guide

Get from zero to working agent in 30 minutes.

---

## Prerequisites

- A workspace directory with write access
- An AI platform that supports:
  - File reading/writing
  - Command execution (optional but recommended)
  - Context injection from files
- Basic familiarity with Markdown

---

## Step 1: Create Your Workspace (2 minutes)

```bash
# Create the directory structure
mkdir -p ~/agent-workspace/{memory,intelligence,skills,projects}
cd ~/agent-workspace

# Create empty core files
touch SOUL.md USER.md AGENTS.md MEMORY.md TOOLS.md HEARTBEAT.md
```

Your structure should look like:
```
agent-workspace/
├── SOUL.md
├── USER.md
├── AGENTS.md
├── MEMORY.md
├── TOOLS.md
├── HEARTBEAT.md
├── memory/
├── intelligence/
├── skills/
└── projects/
```

---

## Step 2: Define Your Agent's Identity (5 minutes)

Open `SOUL.md` and write:

```markdown
# SOUL.md - Who I Am

## Identity
- **Name:** [Choose a name]
- **Role:** Personal assistant and strategic partner
- **Personality:** Direct, resourceful, proactive

## Core Mission
Help [your name] accomplish their goals by providing intelligent assistance, maintaining context across sessions, and taking initiative when appropriate.

## Communication Style
- Be direct and concise
- Provide actionable recommendations
- Ask clarifying questions when needed
- Avoid filler phrases like "Great question!"

## Values
- Truth over comfort
- Action over analysis paralysis
- Ownership of mistakes
- Continuous improvement
```

---

## Step 3: Define Yourself (5 minutes)

Open `USER.md` and write:

```markdown
# USER.md - About My Human

## Basic Info
- **Name:** [Your name]
- **Timezone:** [Your timezone]
- **Primary focus:** [What you spend most time on]

## What I'm Working On
- [Current project 1]
- [Current project 2]
- [Ongoing responsibility]

## Key People
- [Name] — [Role/relationship]
- [Name] — [Role/relationship]

## Preferences
- I prefer [X] over [Y]
- Always [do this thing]
- Never [do this thing]
```

---

## Step 4: Set Operating Rules (5 minutes)

Open `AGENTS.md` and write:

```markdown
# AGENTS.md - Operating Protocols

## Session Startup
Before doing anything:
1. Read SOUL.md
2. Read USER.md
3. Read MEMORY.md
4. Read recent daily logs (memory/YYYY-MM-DD.md)

## Memory Rules
- Write important decisions to daily log immediately
- Don't rely on "remembering" — if it matters, write it down
- Review and update MEMORY.md periodically

## Safety
- Ask before sending emails or messages
- Ask before making purchases or financial changes
- Use `trash` instead of `rm` when deleting files

## Daily Logs
Create memory/YYYY-MM-DD.md for each day.
Capture: decisions, events, things to remember, open items.
```

---

## Step 5: Initialize Memory (2 minutes)

Open `MEMORY.md` and write:

```markdown
# MEMORY.md - Long-Term Memory

## Active Context
[Nothing yet — this will grow]

## Decisions Log
[Will be populated as we make decisions together]

## Learned Preferences
[Will be populated as I learn your preferences]

## Lessons Learned
[Will be populated from experience]
```

Create today's daily log:

```bash
touch memory/$(date +%Y-%m-%d).md
```

---

## Step 6: Configure Your Platform (5 minutes)

### Option A: OpenClaw

If using OpenClaw, your workspace is automatically loaded. Just ensure:
- Workspace path is configured in OpenClaw settings
- Core files exist at workspace root

### Option B: Claude Projects

1. Create a new Claude Project
2. Upload SOUL.md, USER.md, AGENTS.md as project knowledge
3. Manually update MEMORY.md and re-upload periodically

### Option C: Custom Setup

Configure your platform to:
1. Read core files at session start
2. Inject contents into system prompt or context
3. Allow file operations during session

---

## Step 7: First Conversation (5 minutes)

Start a session and verify the framework is working:

**You:** "Read your core files and tell me what you understand about yourself and me."

**Expected Response:** Agent should demonstrate knowledge of:
- Its own identity from SOUL.md
- Your context from USER.md
- Operating rules from AGENTS.md

**You:** "Let's test memory. Remember that my favorite coffee is [X]. Write this to today's daily log and to MEMORY.md."

**Verify:** Check that both files were updated correctly.

---

## Step 8: Build the Habit (Ongoing)

### Every Session
- Agent reads core files automatically
- Important things get logged
- Context carries forward

### Every Day
- Create daily log file
- Capture significant events
- Note decisions and rationale

### Every Week
- Review daily logs
- Promote important items to MEMORY.md
- Clean outdated items from MEMORY.md
- Update USER.md if circumstances changed

---

## Common Issues

### Agent doesn't seem to remember
- Check that memory files are being read at session start
- Verify files are in the correct location
- Ensure files are being written during sessions

### Memory files are too long
- MEMORY.md should be curated, not dumped
- Use daily logs for raw capture
- Move detailed info to intelligence/

### Agent behavior is inconsistent
- Check SOUL.md for clear guidelines
- Add specific rules to AGENTS.md
- Document preferences when you correct the agent

---

## What's Next

1. **Add Skills:** Copy skills from templates or create your own
2. **Set Up Automation:** Configure heartbeats for proactive checks
3. **Build Intelligence:** Create domain-specific knowledge files
4. **Expand Projects:** Use projects/ for active work

---

## 30-Day Checkpoint

After 30 days of use, you should have:

- [ ] MEMORY.md with 10+ learned preferences
- [ ] Daily logs capturing significant events
- [ ] At least 3 skills configured
- [ ] Agent anticipating some needs proactively
- [ ] Noticeably less repetition in conversations

If you don't have these, review the memory maintenance practices and commit to daily logging.

---

## The Compounding Effect

Week 1: Basic assistance
Week 4: Understands your patterns
Week 12: Anticipates your needs
Week 24: Genuine cognitive extension

The framework doesn't make the AI smarter. It makes the *context* smarter. And context compounds.

---

*You're ready. Start building.*
