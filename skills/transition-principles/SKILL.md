---
name: transition-principles
description: Sets the four values of any UI transition (duration, easing, scale and movement) from the size of the element, so every menu, tooltip, popover, dialog and sheet opens and closes the same way. Use when building or fixing an element that appears, disappears or opens from a trigger, or when a transition feels slow, floaty, cheap or "off". Triggers on transition, open animation, enter, exit, popover, dropdown, menu, tooltip, dialog, modal, sheet, drawer, duration, easing, ease-out, scale, translate, "feels slow", "feels off".
---

# Transition principles

Every transition is four numbers: how long it takes, how it eases, what scale it starts from and how far it travels.
Pick all four from the element's size, using the tables below.
Never pick one by eye, and never copy a value from a different-sized element.

The rule behind all four: a small element is light, so it moves quickly and barely changes; a large element is heavy, so it takes a little longer and changes even less.
When a case is not in the tables, apply that rule.

## Classify the element first

| Size | Examples | Footprint |
| --- | --- | --- |
| Small | Tooltip, badge, toast icon, kbd hint | Under ~200px on its longest side |
| Medium | Dropdown, select list, popover, context menu, command menu item list | ~200–500px |
| Large | Dialog, modal, sheet content, full-height panel | Over ~500px, or covers a large part of the viewport |

Classify by the element that animates, never by the trigger.
If you cannot tell, use Medium.

## 1. Duration: smaller is faster

| Size | Enter | Exit |
| --- | --- | --- |
| Small | 150ms | 100ms |
| Medium | 200–250ms, default 250ms | 150ms |
| Large | 250ms | 150–200ms |

- Never go above 300ms for an element that opens from a user action. At 300ms the user is already waiting for it.
  The common rushed value is 300ms with linear easing; it reads as sluggish even though it sounds short.
- Exits are always shorter than enters. The user has already decided to leave; making them watch the exit is a delay they did not ask for.
- An element opened 100+ times a day, or from a keyboard shortcut, gets no transition at all. Repetition turns any duration into lag.

## 2. Easing: entering means ease-out

| Motion | Curve |
| --- | --- |
| Enter or exit | `cubic-bezier(0.23, 1, 0.32, 1)` (strong ease-out) |
| Moving between two on-screen positions | `cubic-bezier(0.77, 0, 0.175, 1)` (strong ease-in-out) |
| Sheet or drawer sliding in from an edge | `cubic-bezier(0.32, 0.72, 0, 1)` |

- Never use `linear` for UI. It starts and stops at full speed, which reads as mechanical.
- Never use `ease-in` on UI. It starts slow, so the first frames, the ones the user is watching, show almost nothing. That is what makes a transition feel late.
- Never use the built-in `ease-out` keyword. It is too weak to look different from linear at 250ms.
- Use the same curve for every element that enters. A product where each popover eases differently feels unfinished even when no single curve is wrong.

Why ease-out: the element moves fastest at the start, so it appears immediately, then slows into place the way a real object settles. It answers the click at once.

## 3. Scale: bigger means less scale

| Size | Start scale | End scale |
| --- | --- | --- |
| Small | 0.96 | 1 |
| Medium | 0.96 | 1 |
| Large | 0.98 | 1 |

- Never start from `scale(0)`, and never below 0.9. Nothing in the real world grows out of nothing; the element looks like it is being inflated.
  The common rushed value is 0.8, which makes a menu visibly balloon.
- A large element scales less because the same factor moves its edges further. 0.96 on a 720px dialog moves each edge about 14px; 0.98 moves it 7px, which reads as the same gentle settle a menu has.
- Always pair scale with opacity from 0 to 1 over the same duration. Scale alone shows a small hard-edged box first.
- Set `transform-origin` to the trigger for anything anchored to one: a dropdown under a button grows from its top edge, a tooltip above a button grows from its bottom center. Use `var(--transform-origin)` or the library's equivalent.
- Dialogs and modals are not anchored to a trigger. Keep their origin at the center.
- Exit scales to 0.97 at most, never back to the enter value. The exit only needs to signal leaving, not replay the entrance.

## 4. Movement: bigger moves further, and never far

| Size | Travel on enter |
| --- | --- |
| Small | 4px |
| Medium | 8px |
| Large | 0px (scale only), or 16px for a sheet's content |

- Travel toward the element's resting place from the side of its trigger: a menu below a button moves down into place, a tooltip above a button moves up into place.
- Never travel more than 16px for an element that opens in place. Long travel makes the element look like it came from somewhere else, and it breaks the link to the trigger.
  The common rushed value is 80px, which turns a menu into a slide-in.
- A dialog has no trigger to travel from, so it does not travel. Scale and opacity carry it.
- Sheets and drawers are the exception: they slide in fully from their edge, because the edge is where they live. Use `translateY(100%)` or `translateX(100%)`, not a pixel value.

## Fixed sets to copy

Use these exactly unless the element falls outside the table above.

| Element | Duration | Easing | Scale from | Travel |
| --- | --- | --- | --- | --- |
| Tooltip | 150ms | strong ease-out | 0.96 | 4px up |
| Dropdown, select, popover | 250ms | strong ease-out | 0.96 | 8px down |
| Dialog | 250ms | strong ease-out | 0.98 | 0px |
| Any exit | 150ms | strong ease-out | to 0.97 | none |
| Pressed trigger | 150ms | ease-out | 0.96 | none |

## Rules that hold for all four

- Animate only `transform` (or `scale` and `translate`) and `opacity`. Never animate `width`, `height`, `top`, `left`, `margin` or `padding`; they force layout on every frame and stutter.
- Name the properties: `transition-property: opacity, scale, translate`. Never `transition: all`.
- Use CSS transitions, not keyframes, for anything a user can open and close quickly. A transition reverses from where it is; a keyframe restarts from zero and jumps.
- Under `prefers-reduced-motion: reduce`, keep the opacity fade at the same duration and drop scale and travel. Reduced motion means less movement, not no feedback.
- Every part of one element arrives together. Never stagger a menu's rows or a dialog's buttons in one by one; the element is one thing, and a staggered open looks like it is loading.

## Before you finish

| You see | Change it to |
| --- | --- |
| `300ms` or more on a menu, tooltip or popover | The duration for its size |
| `linear`, `ease`, `ease-in` or bare `ease-out` on an enter | `cubic-bezier(0.23, 1, 0.32, 1)` |
| `scale(0)`, `scale(0.5)`, `scale(0.8)` | 0.96, or 0.98 for a dialog |
| `translateY(20px)` or more on something that opens in place | 4px, 8px or 0px by size |
| `transform-origin: center` on a dropdown or tooltip | The trigger side |
| An exit as long as or longer than its enter | 150ms |
| `transition: all` | The exact properties |
| No `prefers-reduced-motion` handling | An opacity-only variant |

Report each change as the value before, the value after and the rule it follows (duration, easing, scale or movement).
