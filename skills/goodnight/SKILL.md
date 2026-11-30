---
name: goodnight
description: Long name for the gn overnight skill. Only the user starts it, with /goodnight.
argument-hint: "[goal]"
disable-model-invocation: true
---

# Goodnight (alias)

The user typed `/goodnight`. Read `${CLAUDE_SKILL_DIR}/../gn/SKILL.md` and
follow it exactly, including its limits. If you cannot read that file, say so
and stop. Do not improvise an overnight run.

Goal: $ARGUMENTS
