# AI as Your Chief of Staff — Practice Project

This is the hands-on practice project for the [AI as Your Chief of Staff](https://aicosworkshop.com) course. You'll use this project throughout the course to learn Claude Code skills with a realistic consulting scenario.

## The Scenario

You're a strategy consultant hired to research the wellness/meditation app market (Calm, Headspace, Insight Timer, BetterHelp) and prepare a strategy brief for a client considering entering this space.

**Your client:** Stillpoint, a wellness startup exploring the meditation app market.

**Your deliverable:** A competitive analysis and market entry recommendation.

## Quick Start

1. Open your terminal
2. `cd` into this project folder
3. Type `claude` to start Claude Code
4. Type `/start-0-2` to begin the first exercise

## Project Structure

```
ai-as-your-cos/
├── CLAUDE.md                # Project memory — Claude reads this automatically
├── who-am-i.md              # Your consultant identity
├── company-context.md       # Your client's business context
├── style-guide.md           # How you communicate
├── tasks.md                 # Current task list
├── priorities.md            # Quarterly priorities
│
├── research/                # Market research files
│   ├── calm-overview.md
│   ├── headspace-overview.md
│   ├── insight-timer-overview.md
│   ├── betterhelp-overview.md
│   ├── market-trends.md
│   └── pricing-comparison.csv
│
├── client/                  # Client-specific files
│   ├── client-brief.md
│   ├── meeting-notes-jan15.md
│   ├── meeting-notes-jan22.md
│   └── project-tracker.csv
│
├── deliverables/            # Your work products (mostly empty to start)
│   └── proposal-draft.md
│
├── workflows/               # Reusable workflow prompts
│   ├── morning-plan.md
│   ├── meeting-prep.md
│   ├── meeting-recap.md
│   └── weekly-review.md
│
└── .claude/
    ├── commands/            # Guided exercises (type /start-X-X)
    └── agents/              # Sub-agent definitions
```

## How It Connects to the Course

Each course lesson has a matching slash command you can run in Claude Code:

| Lesson | Command | What You'll Practice |
|--------|---------|---------------------|
| 0.2 Start & Clone | `/start-0-2` | Explore the project with Claude |
| 1.1 Define Identity | `/start-1-1` | Customize your consultant identity |
| 1.2 First Tasks | `/start-1-2` | Use @ to reference files and analyze data |
| 1.3 Project Memory | `/start-1-3` | Explore and modify CLAUDE.md |
| 1.4 Agents | `/start-1-4` | Run parallel research with sub-agents |
| 1.5 Workflows | `/start-1-5` | Use pre-built workflow prompts |
| 2.1 Who Am I | `/start-2-1` | Deepen your identity file |
| 2.2 Company Context | `/start-2-2` | Build your company context |
| 2.3 Style Guide | `/start-2-3` | Create your personal style guide |

## Tips

- **Read the course lesson first**, then run the slash command for hands-on practice
- Claude automatically reads `CLAUDE.md` when you start — that's your project memory
- Use `@filename` to point Claude at specific files (e.g., `@research/calm-overview.md`)
- Everything in this project is meant to be edited and customized by you