# Transition principles

A skill for coding agents such as Claude Code, Cursor and Codex.
It makes every menu, tooltip and dialog your agent builds open with the same calm, fast motion.

Every transition is four values: duration, easing, scale and movement.
Without a skill, the agent guesses each one again every time.
With this skill, it picks all four from the size of the element.

[![The same four components without and with the skill](assets/transition-principles.gif)](assets/transition-principles.mp4)

Click the preview for the full 4K video with sound.

## What changes

The same dropdown, built by an agent without and with the skill:

| | Without | With |
| --- | --- | --- |
| Duration | 300ms | 250ms |
| Easing | linear | `cubic-bezier(0.23, 1, 0.32, 1)` |
| Scale from | 0.8 | 0.96 |
| Movement | 80px | 8px |

## The four rules

| Rule | In one line |
| --- | --- |
| Duration | Smaller is faster |
| Easing | Entering means ease-out |
| Scale | Bigger means less scale |
| Movement | Bigger moves further, and never far |

The skill has the exact value for each element size and explains why each rule holds.

## Install

```bash
npx skills add mirayavandiepen/transition-principles
```

The installer asks which agents to install it for.
To install it by hand instead, copy the `skills/transition-principles` folder into your agent's skills folder, such as `~/.claude/skills/`.

## Use it

You don't have to call it.
The agent loads it on its own when you ask for something that opens or closes:

- "Build a dropdown for the account button."
- "Add an enter animation to this dialog."
- "This tooltip feels slow, fix it."

To call it yourself, type `/transition-principles` in Claude Code, followed by what you want done.
For example: `/transition-principles review the popovers in src/components`.

When it reviews existing code, it lists each change as the old value, the new value and the rule behind it.

## What it covers

Elements that appear, disappear or open from a trigger: tooltips, dropdowns, selects, popovers, dialogs, modals, sheets and toasts.
It does not cover page transitions, scroll animations or layout animations.

## License

MIT
