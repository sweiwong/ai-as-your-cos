# Lesson 1.3 — Project Memory (CLAUDE.md)

**What this lesson teaches:** How CLAUDE.md works as persistent project memory that Claude reads automatically every time you start a conversation.

---

## Exercise

### Part 1: See It in Action

Start a new Claude Code conversation in this project and ask:

> What project am I working on and who is my client?

Claude should know the answer without you pointing to any files — because it automatically read CLAUDE.md.

### Part 2: Understand the Structure

> Read CLAUDE.md and explain each section. What is this file doing and why is each section there?

### Part 3: Modify It

Add something new to CLAUDE.md. For example, add a section like:

```markdown
## Things I've Learned So Far

- Calm dominates brand awareness but is shallow on clinical depth
- Priya (Head of Content) is a key ally — her clinical credibility is Stillpoint's biggest differentiator
- Sarah wants "clarity, not comprehensiveness" in deliverables
```

### Part 4: Verify It Persists

Close Claude Code (type `/exit` or close the terminal), then reopen it in this project:

```
claude
```

Now ask:

> What have I learned so far about this project?

Claude should reference the section you just added — that's project memory working.

---

## Check Your Work

Your CLAUDE.md is effective if:
- Claude knows your project context without being told each session
- You can add new learnings and they persist across conversations
- The file stays concise (under 100 lines) — it's a summary, not a journal
- It answers: Who am I? What am I working on? What are the rules?
