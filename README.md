# Brief Before Build

> **Make your AI brief the job back before it builds.**

AI can build quickly. That does not mean it knows what you meant. Brief Before Build turns a vague request into a confirmed, self-contained brief before design or implementation starts.

---

## The Problem

AI is great at execution. It cannot reliably guess what is still in your head.

You say "build me a landing page." The AI builds one. It looks fine. But it targets the wrong audience, solves the wrong problem, and misses the one thing that would actually move the needle. Three rounds of rewriting later, you're both exhausted.

The missing information is usually the audience, desired outcome, success test, and first-version boundary. If those choices remain implicit, a capable model can produce the wrong thing faster.

## What This Skill Does

Brief Before Build is an intake interview for work whose direction is still unclear. Before any design or implementation work begins, it:

1. **Assesses depth** — quick alignment (~3 questions) or full deep-dive, depending on stakes
2. **Interviews systematically** — audience, purpose, verifiable success criteria, V1 focus, explicit exclusions
3. **Surfaces material ambiguity** — turns "make it good" into a decision, a verifiable criterion, or an explicitly accepted assumption
4. **Briefs back its understanding** — exposes where the AI's mental model diverges from yours, before it builds
5. **Delivers a self-contained brief** — usable in a fresh session or another capable agent

The output is a single markdown brief: who this is for, what success looks like, the first version's boundary, and the assumptions that matter.

## Quick Start

### Install as a Claude Code Skill

```bash
git clone https://github.com/ericsun271/mission-alignment.git
cp -r mission-alignment/SKILL.md ~/.claude/skills/brief-before-build/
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

**After Brief Before Build:**

```markdown
# Brief: Puzzle Game for Non-Gamers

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

## What Makes It Different

Most prompt engineering tells AI how to execute. Brief Before Build checks whether the brief is actually shared. The crucial move is the brief-back: the AI states its consequential assumptions, including the one it is least certain about, so the client can correct it before work becomes expensive.

It does not design the solution or prescribe the process. It makes the direction explicit, then hands the work to the right next skill or agent.

## Author

**Eric Sun** ([@ericsun271](https://github.com/ericsun271))

Built out of frustration with AI that builds fast and aims wrong. If it prevents one round of "no, that's not what I meant," it has done its job.

## License

MIT — use it, modify it, ship it. See [LICENSE](./LICENSE).
