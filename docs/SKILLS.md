# Skills System

Skills are modular capabilities that extend what your agent can do. This document explains how to use, create, and share skills.

---

## What Is a Skill?

A skill is a self-contained capability package:
- **Instructions** — How to use the capability (SKILL.md)
- **Scripts** — Supporting code that does the work
- **Assets** — Any additional files needed

Skills let you add capabilities without modifying core agent behavior.

---

## Skill Structure

```
skills/
└── skill-name/
    ├── SKILL.md          ← Required: Instructions for the agent
    ├── scripts/
    │   ├── main.py       ← Primary script
    │   └── helpers/
    │       └── util.sh
    ├── templates/        ← Optional: Output templates
    │   └── report.md
    └── assets/           ← Optional: Static assets
        └── config.json
```

### SKILL.md Format

```markdown
# Skill Name

## Description
What this skill does and when to use it.

## Triggers
Keywords or contexts that should activate this skill:
- "check email"
- "email summary"
- When user asks about inbox

## Usage

### Basic Command
```
[Example command or invocation]
```

### Parameters
- `param1` — Description
- `param2` — Description

## Scripts

### check-inbox.py
Checks IMAP inbox and returns summary.

Usage:
```bash
python3 scripts/check-inbox.py --hours 24
```

## Configuration
Required environment variables or config files:
- `EMAIL_USER` — IMAP username
- `EMAIL_PASS` — IMAP password

## Examples

### Example 1: Check recent emails
[Show complete example]

### Example 2: Search for specific sender
[Show complete example]

## Notes
Any important caveats or tips.
```

---

## How Skills Work

1. **Discovery:** Agent scans available skills from workspace context
2. **Matching:** When task matches skill triggers, agent reads SKILL.md
3. **Execution:** Agent follows instructions, runs scripts as needed
4. **Result:** Output returned to conversation or written to files

---

## Core Skills (Recommended)

### Email Monitor
Check and summarize emails from IMAP accounts.

### Calendar Access
Read and manage Google Calendar events.

### GitHub Integration
Issues, PRs, CI runs via `gh` CLI.

### Web Search
Search and fetch web content.

### Price Tracking
Monitor crypto/stock prices, check triggers.

### Document Generation
Create reports, summaries, formatted output.

---

## Creating a Skill

### Step 1: Define the Capability

What should this skill do?
- What triggers it?
- What inputs does it need?
- What outputs does it produce?

### Step 2: Create the Structure

```bash
mkdir -p skills/my-skill/scripts
touch skills/my-skill/SKILL.md
```

### Step 3: Write SKILL.md

Use the format above. Include:
- Clear description
- Trigger keywords
- Usage examples
- Script documentation

### Step 4: Implement Scripts

Write supporting code in any language the agent can execute:
- Python (preferred for complex logic)
- Bash (good for CLI wrappers)
- Node.js (good for APIs)

### Step 5: Test

Run the skill manually. Verify outputs. Fix issues.

### Step 6: Document

Add examples that show real usage. Future you will thank present you.

---

## Skill Best Practices

### Keep SKILL.md Focused
The agent reads this every time the skill is used. Keep it scannable.

### Handle Errors Gracefully
Scripts should return useful error messages, not stack traces.

### Use Environment Variables for Secrets
Never hardcode credentials. Reference config locations.

### Make Scripts Idempotent
Running twice should be safe. Don't corrupt state.

### Include Real Examples
Abstract documentation is useless. Show actual commands and outputs.

---

## Skill Patterns

### Pattern 1: API Wrapper

Wrap an external API with a simple interface.

```
skills/weather/
├── SKILL.md
└── scripts/
    └── get-weather.py     ← Calls wttr.in API
```

### Pattern 2: Automation Script

Automate a multi-step process.

```
skills/deploy/
├── SKILL.md
└── scripts/
    └── deploy.sh          ← Git commit, build, deploy, verify
```

### Pattern 3: Integration Bridge

Connect two systems that don't talk natively.

```
skills/slack-to-discord/
├── SKILL.md
└── scripts/
    ├── webhook-receiver.py
    └── discord-sender.py
```

### Pattern 4: Report Generator

Gather data and format into reports.

```
skills/weekly-report/
├── SKILL.md
├── scripts/
│   └── generate-report.py
└── templates/
    └── report-template.md
```

---

## Skill Discovery

### Listing Available Skills

Skills are discovered from the `skills/` directory. Each subdirectory with a SKILL.md is an available skill.

### Skill Loading

When a skill is needed:
1. Agent identifies relevant skill from context
2. Reads SKILL.md for instructions
3. Follows instructions, runs scripts
4. Returns results

### On-Demand vs. Preloaded

- **Preloaded:** Agent knows about skill from workspace context
- **On-demand:** Agent discovers skill when task requires it

Both work. Preloading improves response time but uses context.

---

## Sharing Skills

Skills are designed to be portable.

### Exporting a Skill
```bash
cp -r skills/my-skill /path/to/share/
```

### Importing a Skill
```bash
cp -r /path/to/shared/skill skills/
```

### Configuration
Shared skills may need local configuration:
- API keys in environment
- Endpoint URLs in config files
- Local paths adjusted

Document these requirements in SKILL.md.

---

## Skill Maintenance

### Versioning
If skills evolve significantly, note versions in SKILL.md.

### Deprecation
When replacing a skill, document migration path before removing.

### Testing
Periodically verify skills still work. APIs change. Dependencies update.

---

## Anti-Patterns

### Don't: Put everything in one mega-skill
Skills should be focused. One skill, one capability.

### Don't: Hardcode paths
Use relative paths or environment variables.

### Don't: Skip documentation
An undocumented skill is an unusable skill.

### Don't: Ignore errors
Scripts should handle failures cleanly.

---

## Example: Email Monitor Skill

```
skills/email-monitor/
├── SKILL.md
└── scripts/
    ├── check-inbox.py
    └── send-email.py
```

**SKILL.md:**
```markdown
# Email Monitor

## Description
Check IMAP email accounts for new messages. Summarize or search inbox.

## Triggers
- "check email"
- "any new emails"
- "email from [sender]"
- Morning briefing routine

## Usage

### Check Recent Emails
```bash
python3 scripts/check-inbox.py --hours 24
```

### Search by Sender
```bash
python3 scripts/check-inbox.py --from "boss@company.com"
```

## Configuration
Create `~/.config/email/credentials.env`:
```
IMAP_HOST=imap.gmail.com
IMAP_USER=your@email.com
IMAP_PASS=your-app-password
```

## Output
Returns JSON with message summaries:
```json
{
  "count": 5,
  "messages": [
    {"from": "sender@x.com", "subject": "...", "date": "..."}
  ]
}
```
```

---

*Next: [Quickstart Guide](QUICKSTART.md)*
