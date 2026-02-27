# Lesson 1.4 — Agents & Sub-Agents

**What this lesson teaches:** How to use Claude Code's agent capabilities to do parallel research — like having a team of junior analysts working simultaneously.

---

## Exercise

### Part 1: Single Research Task

First, try a single research request:

> Read @research/calm-overview.md and write a SWOT analysis (Strengths, Weaknesses, Opportunities, Threats) for Calm, specifically from Stillpoint's perspective.

### Part 2: Parallel Research

Now ask Claude to analyze multiple competitors at once:

> I need a SWOT analysis for each of our four competitors from Stillpoint's perspective. Read the research files in the research/ folder and create a SWOT for each: Calm, Headspace, Insight Timer, and BetterHelp. Work on all four in parallel to save time.

Notice how Claude launches multiple sub-agents to research each competitor simultaneously, then compiles the results.

### Part 3: Agent-Driven Synthesis

Now ask for a synthesis that builds on the parallel research:

> Based on all four competitor profiles in the research/ folder, plus @research/market-trends.md, identify the top 3 market gaps that Stillpoint could exploit. For each gap, explain: what the gap is, which competitors miss it, and why Stillpoint is positioned to fill it.

---

## Check Your Work

You're using agents effectively if:
- Parallel tasks complete faster than doing them one at a time
- Each agent's output references specific data from the research files
- The synthesis connects findings across multiple sources
- You can see Claude coordinating work (launching tasks, compiling results)
