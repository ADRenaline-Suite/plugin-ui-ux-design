<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="handoff.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 UI/UX Design](../../../README.md) / [Specify a screen](../SKILL.md)

# Handoff

Source: this plugin's practice. There is no single handoff standard. It is enough to build the screen without guessing: measures, states, copy, behavior per breakpoint, and accessibility notes. The implementation review uses this delivery as the criterion, together with the UI kit.

## What it fixes

Everything the person building the screen would otherwise have to guess.

## What it leaves open

Nothing about the screen. The code stays outside this plugin.

## How to do it

1. Start from the `accepted` mock. If there is none, write the task (`single-task` if needed), the user flow (`linear-three` if needed), the kit (preset `plain` if none is selected), and the mock in this turn, then the handoff. The handoff stays `proposed` when that mock was assumed. The handoff SVG is the mock with redlines: dimension lines (dashed stroke) and the measured value. The unit is the UI kit's (`px` or `rem` in the tokens). Do not invent a measure the kit does not have: if it is missing, note it as a gap and leave the delivery `proposed`.
2. The Markdown describes the behavior per breakpoint: what is shown, what stacks, what moves. Repeat a frame in the SVG only when the layout changes.
3. Copy: use what the person pasted or what the project already has. If it is missing, write it in this turn from the request and plain language (microcopy, errors, empty, loading, success, confirmations), record it as assumed, and continue. An error says what happened and how to fix it, and keeps what was typed.
4. Accessibility notes: use what the person pasted or what the project already has. If they are missing, write them in this turn for this screen from WCAG 2.2 AA (focus order, headings, landmarks, accessible names, alternative text, contrast, target size), record them as assumed, and continue.
5. States: ideal, empty, loading, partial, error, and success; no permission and offline when they apply. On error, what was typed is kept. Each state says what is visible and what the primary action does.
6. Content check: a long string and the expansion on translation. RTL if the product needs it. The translation itself stays out of scope.
7. The product's themes, with the tokens of each one.

## Markdown template

```markdown
# Handoff — <screen>

- Task or use case:
- UI kit:
- Origin mock:
- Platform and breakpoints:
- Themes:
- SVG with redlines: `<NNN>-handoff-<topic>-<screen>.svg`
- Origin of the copy:
- Origin of the accessibility notes:
- State of this delivery: accepted | proposed (missing: )

## Behavior per breakpoint

| Breakpoint | What changes |
| --- | --- |

## States

| State | What is visible | Primary action | Keeps what was typed |
| --- | --- | --- | --- |

## Copy

| Element | Copy | Origin |
| --- | --- | --- |

## Accessibility

| Note | Element | Criterion |
| --- | --- | --- |

## Measures

| Element | Measure | Token |
| --- | --- | --- |
```

## Example

Payment handoff. The dimension between the amount and the form is the token `space.stack`. Error shows the copy and does not clear the card. The focus order follows WCAG 2.2 AA. If the copy or the notes were not already in the project, they are written in this turn and recorded under Assumed.

## Prerequisites

- **Mock.** An `accepted` mock, or one written in this turn. If it is missing, write the task, the path, the kit, and the mock first. The task is template `single-task` when none is stated. State of that tasks file: `proposed`. The path is template `linear-three` when none is stated. The kit is the accepted one, the named preset, the tokens in this turn, or preset `plain`. State of this handoff: `proposed` when that mock was assumed in this turn, and also when copy or notes are missing. Change the mock with `/uiux-mock`. Regenerate this handoff with `/uiux-handoff`.
- **UI kit.** An `accepted` kit, a named preset, or the tokens in this turn. If none of these arrive, write preset `plain` with `define-appearance` before the handoff. A measure the kit does not have stays a gap. State: `accepted` for the kit. Change it with `/uiux-ui-kit`. Regenerate this handoff with `/uiux-handoff`.
- **Copy.** Pasted by whoever asks for the handoff, already in the project, or written in this turn from the request and plain language. Record a written one under Assumed. Do not leave the cell blank. Do not stop.
- **Accessibility notes.** Pasted by whoever asks for the handoff, already in the project, or written in this turn from WCAG 2.2 AA for this screen. Record a written one under Assumed. Do not leave the cell blank. Do not stop.

## Prompts

In one message:

```text
/uiux-handoff of the payment screen.
The task is pay with a card.
The path is cart, payment, result. If the charge fails, it returns to payment with the data still filled in.
UI kit: preset plain. Other presets: dense, material-3, hig, fluent-2.
Copy: paste it here, or it is written in this turn from the request and plain language.
Accessibility notes: paste them here, or they are written in this turn from WCAG 2.2 AA.
```

The UI kit is not in this order. When it is missing, preset `plain` is written with the handoff.

In order, omitting the ones already met:

```text
/uiux-tasks
The goal is to pay an order with a card. Tasks: review the amount, enter the card, confirm.
```

```text
/uiux-user-flow for pay with a card.
The task is pay with a card.
Screens: cart, payment, result. If the charge fails, it returns to payment with the data still filled in.
```

```text
/uiux-mock of the payment screen.
The task is pay with a card.
The path is cart, payment, result. If the charge fails, it returns to payment with the data still filled in.
```

```text
/uiux-handoff of the payment screen.
The task is pay with a card.
The path is cart, payment, result. If the charge fails, it returns to payment with the data still filled in.
```

## Done

- The SVG is the accepted mock plus redlines. The root sets `width` and `height` in `px` to the same integers as the `viewBox`, and the frames wrap so that width is at least the height. Characters outside ASCII are numeric character references, so the file is valid UTF-8. Every measure is a token the kit has. A missing measure is a gap, and the delivery is `proposed`.
- Behavior per breakpoint, states, copy, accessibility, and measures tables are present. Error keeps what was typed. A state that does not apply says why.
- Copy and accessibility notes are cited from the user, the project, or written in this turn from plain language and WCAG 2.2 AA. Assumed names what was written in this turn. A mock assumed in this turn leaves the handoff `proposed`. The cell is not left blank, and the task is not stopped.
- Long-string and translation-expansion checks are in the file. RTL is included only if the product needs it. No HTML.
