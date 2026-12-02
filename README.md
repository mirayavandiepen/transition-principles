# Transition principles

An agent skill that sets the four values of every UI transition: duration, easing, scale and movement.
It picks each value from the size of the element, so menus, tooltips and dialogs all open the same way.

| Rule | In one line |
| --- | --- |
| Duration | Smaller is faster |
| Easing | Entering means ease-out |
| Scale | Bigger means less scale |
| Movement | Bigger moves further, and never far |

## Install

Copy `skills/transition-principles` into your agent's skills folder, for example `~/.claude/skills/`.

```bash
cp -R skills/transition-principles ~/.claude/skills/
```

Then ask your agent to build or fix a menu, tooltip or dialog, or run `/transition-principles`.
