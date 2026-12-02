# steering

[![skills.sh](https://skills.sh/b/long6177/skills)](https://skills.sh/long6177/skills)

**Notice the agent has drifted, and put it back on course with one command.** `/steering` tells the agent that its current direction is wrong and that your correction now governs the rest of the session.

## Why it exists

An agent told "you're going the wrong way" often agrees and then continues the old plan. A steer only works if it overrides the plan and survives the next few turns.

## What it does

- **Stops the current course** the moment it is invoked.
- **Takes your correction as the new direction** — no format or rewritten brief required.
- **Binds it to the session** — earlier decisions the correction contradicts are no longer valid.
- **Keeps what still fits** — a steer is not a restart.
- **Works from terse input** — "you're editing the generated file, change the source" is enough; the rest is inferred from the conversation.

## When it applies

Explicit invocation only, mid-task:

```text
/steering <what went wrong; what the right direction is>
```

It is a one-shot correction, not a standing mode. It never auto-triggers.

## Boundaries

- Not a general "review my work" mode.
- Not a restart button — it keeps what is still valid.
- Destructive moves still need your confirmation.

## Install

```bash
npx skills add long6177/skills --skill steering
```

## License

MIT
