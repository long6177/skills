---
name: steering
description: Mid-task course correction. Use ONLY when the user explicitly invokes /steering to say the current direction is wrong and where it should go. NEVER auto-trigger.
disable-model-invocation: true
---

# Steering

The user invoked `/steering <what is wrong; the direction to take>`. Your current direction is wrong.

Stop and adjust: take the user's correction as the new direction. It overrides your current plan for the rest of the session, and any earlier decision it contradicts is no longer valid. Keep the work that still fits the new direction; do not continue along the old one.

The message may be terse. Infer the rest from the conversation; ask only if you genuinely cannot tell what to change.
