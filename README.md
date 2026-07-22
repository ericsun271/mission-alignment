# Mission Alignment

> **A skill that stops AI from building the wrong thing — by aligning direction before a single line of work begins.**

When model capability is no longer the bottleneck, the real constraint is whether the AI knows what you actually want. Mission Alignment is a structured interview skill that closes the direction-layer information gap between you and your AI, producing a self-contained mission prompt that can be handed to any fresh session, on any platform.

---

## The Problem

AI is great at execution. It's terrible at guessing what's in your head.

You say "build me a landing page." The AI builds one. It looks fine. But it targets the wrong audience, solves the wrong problem, and misses the one thing that would actually move the needle. Three rounds of rewriting later, you're both exhausted.

The root cause: **AI doesn't know what you haven't told it.** Audience, ultimate goal, what success actually looks like — this all lives in your head, and the AI will never ask the right questions unless you teach it how.

## What This Skill Does

Mission Alignment is a PM-style intake interview. Before any design or implementation work begins, it:

1. **Assesses depth** — quick alignment (~3 questions) or full deep-dive, depending on stakes
2. **Interviews systematically** — audience, purpose, verifiable success criteria, V1 focus, explicit exclusions
3. **Stops on ambiguity** — "make it good" is not a criterion. Until criteria are verifiable, work does not proceed
4. **Recites understanding** — exposes where the AI's mental model diverges from yours, before it's too late
5. **Delivers a self-contained mission prompt** — usable across sessions, platforms, and models

The output is a single markdown document that any fresh AI session can read and immediately understand: who this is for, what success looks like, and what NOT to do.

## Quick Start

### Install as a Claude Code Skill

```bash
git clone https://github.com/ericsun271/mission-alignment.git
cp -r mission-alignment/SKILL.md ~/.claude/skills/mission-alignment/
```

### Use as a Standalone Prompt

Open `SKILL.md`, copy the content, and paste it as a system prompt or first message to any capable LLM. The skill itself is a single markdown file — no dependencies, no scripts, no platform lock-in.

### Supported Platforms

The skill follows the [Agent Skills open standard](https://agentskills.io) (SKILL.md format). It works with any client that supports the standard:

- **Claude Code** — native skill support
- **OpenAI Codex** — native skill support
- **GitHub Copilot** — native skill support
- **Cursor** — native skill support
- **Any LLM** — copy-paste as a system prompt

## Example

**Before:** "Help me design a game."

**After Mission Alignment:**

```markdown
# Mission: Puzzle Game for Non-Gamers

## Task
Design a casual puzzle game for mobile that can be played in under 3 minutes per session.

## Audience & Purpose
- Primary: 25–40 year old office workers who don't identify as "gamers"
- They want: mental stimulation during short breaks, not immersion or progression
- Ultimate goal: 30-day retention ≥ 40%

## Success Criteria
- A non-gamer can complete the tutorial and one full level without confusion
- 80% of playtesters voluntarily start a second round after finishing the first
- The core mechanic can be explained in one sentence

## V1 Focus
Nail a single core mechanic with 5 hand-crafted levels. No meta-progression, no social features.

## What We're NOT Doing
- Story, characters, or narrative
- Multiplayer or leaderboards
- In-app purchases or monetization (V1 is pure retention play)

## Information Gaps You Need to Know
- "Casual" here means low time commitment, NOT low difficulty — the puzzles should be genuinely challenging
- The audience actively dislikes "gamey" UI tropes (fantasy themes, exaggerated animations, reward fanfares)
```

## Why This Matters

Most prompt engineering focuses on making AI execute better. Mission Alignment focuses on making sure AI executes the **right thing**. It's the difference between optimizing the build and optimizing the brief.

This matters more as models get more capable. A more powerful model that builds the wrong thing faster is not an improvement.

## Author

**Eric Sun** ([@ericsun271](https://github.com/ericsun271))

Built out of frustration with AI that builds fast and aims wrong. If this skill saves you even one round of "no, that's not what I meant," it's done its job.

## License

MIT — use it, modify it, ship it. See [LICENSE](./LICENSE).