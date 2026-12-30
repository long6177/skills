# skills

[![skills.sh](https://skills.sh/b/long6177/skills)](https://skills.sh/long6177/skills)

A collection of first-party [agent skills](https://agentskills.io) by [@long6177](https://github.com/long6177), published to [skills.sh](https://skills.sh). Each skill is self-contained under `skills/<name>/` — install any of them on their own, or all together.

## Skills

| Skill | What it does |
| --- | --- |
| [git-helper](skills/git-helper/) | Keeps your Git/GitHub repository state healthy while an AI agent writes code — health check, commit rhythm, worktrees, ignore governance, and a danger playbook. Explain, suggest, let you decide. |
| [worktree-run](skills/worktree-run/) | Gives different `harness`/LLM combinations the same start — a separate git worktree pinned to one base commit, the same task, a kept branch. Don't benchmark; just compare. Invoke as `/worktree-run`. |
| [answer-to-md](skills/answer-to-md/) | Writes the assistant's complete answer to a UTF-8 Markdown file instead of a chat wall — formatting kept, timestamped filename, chat reply is just a link. Invoke as `$answer-to-md`. |
| [no-more-unknown](skills/no-more-unknown/) | Explains concepts, plans, and code in words you already know — no circular definitions, and a list of the words it left undefined. Invoke as `/no-more-unknown`. |
| [multi-agent-orchestration](skills/multi-agent-orchestration/) | Acts as the central orchestrator on multi-workstream tasks — delegates independent pieces to native subagents, stays accountable for priorities and the final outcome, and synthesizes one coherent result. |
| [steering](skills/steering/) | Corrects a drifting agent mid-task — one `/steering` command makes it stop, take the correction as the new direction for the rest of the session, keep what still fits, and drop the old course. |
| [en-to-zn](skills/EN-to-ZN/) | Translates English into Chinese, keeping key nouns and verbs in English when helpful. Runs only when explicitly invoked with `$en-to-zn` or requested by name. |
| [learn-by-slides](skills/learn-by-slides/) | Turns PDF/PPTX slide decks into clear, beginner-friendly Markdown study notes focused on concepts and structure over formulas, orchestrated with `multi-agent-orchestration`. Runs only when explicitly invoked. **Caution:** Processing slide decks may consume a large number of tokens; use this skill with care. |

## Install

```bash
# install every skill in this repo
npx skills add long6177/skills

# or pick a single skill
npx skills add long6177/skills --skill git-helper
npx skills add long6177/skills --skill worktree-run
npx skills add long6177/skills --skill answer-to-md
npx skills add long6177/skills --skill no-more-unknown
npx skills add long6177/skills --skill multi-agent-orchestration
npx skills add long6177/skills --skill steering
npx skills add long6177/skills --skill en-to-zn
npx skills add long6177/skills --skill learn-by-slides
```

Only the selected `skills/<name>/` folder is installed into your agent's skills directory — this README and other repo-level files never enter the skill payload. Every skill keeps its own showcase page at `skills/<name>/README.md`.

## Structure

```
skills/<name>/
├── SKILL.md          entry point: mode, principles, risk tiers, health check, routing
├── README.md         this skill's own showcase page
└── references/*.md   optional on-demand knowledge, loaded per scene
```

## License

MIT
