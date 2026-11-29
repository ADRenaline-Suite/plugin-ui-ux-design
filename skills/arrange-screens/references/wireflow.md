<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="wireflow.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 UI/UX Design](../../../README.md) / [Arrange screens](../SKILL.md)

# Wireflow

Source: the user flow of the same task, drawn with a wireframe at each step. It is still UX, not UML.

## What it fixes

The same path, with the hierarchy of each step in view.

## What it leaves open

Color, type, and build measures.

## How to do it

1. If there is an `accepted` user flow for that task, follow its screens and its returns. If there is none and the user describes the path in this turn, use it and cite it. If the path is not stated, write the user flow in this turn with template `linear-three`.
2. One SVG per screen, in gray, with the same visual rule as a wireframe: blocks, labels, no brand color. `xmlns="http://www.w3.org/2000/svg"`, `viewBox`, and `width` and `height` in `px` equal to that `viewBox`. Several frames sit in a row and wrap so the `viewBox` width is at least its height. Characters outside ASCII are numeric character references, so the file is valid UTF-8. No scripts and no `foreignObject`.
3. The Markdown orders the steps and points at each SVG. The SVGs do not have to be linked: the link between screens is the prototype. Here the order comes from the list.
4. Include the error step when the flow has one. The error frame keeps the data the person typed.
5. Each step names the task it covers.

## Template

```markdown
# Wireflow — <task>

- Task or use case:
- Origin user flow: <file> | described in this turn

## Steps

| Step | Screen | SVG |
| --- | --- | --- |
| 1 | Payment details | `<NNN>-wireflow-<topic>-details.svg` |
```

## Example

Three gray SVGs: details, result, and error. The error one shows the notice and the card fields still filled. The Markdown numbers them in the user flow's order.

## Prerequisites

- **Task.** An `accepted` task analysis, or the task in this turn. If neither exists, and this subject has no tasks file yet, write it with template `single-task`. State of that file: `proposed`. Do not open a second tasks file. This wireflow stays `proposed` when the task is that template or an existing `proposed` tasks file. This wireflow stays `accepted` when the task was stated in this turn or came from an `accepted` task analysis. Change it with `/uiux-tasks`. Regenerate this wireflow with `/uiux-wireflow`.
- **Path.** An `accepted` user flow, or the path in this turn. If neither exists, write it with template `linear-three`. State: `accepted`. Change it with `/uiux-user-flow`. Regenerate this wireflow with `/uiux-wireflow`.

## Prompts

In one message:

```text
/uiux-wireflow for pay with a card.
The task is pay with a card.
The path is cart, payment, result. If the charge fails, it returns to payment with the data still filled in.
```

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

## Done

- The steps follow the accepted user flow, the path described in this turn, or template `linear-three` written in this turn, in that order. Each step names the task and points at one gray SVG. Assumed names any template.
- Each SVG has `xmlns`, a `viewBox`, and `width` and `height` in `px` equal to that `viewBox`. Frames wrap so the width is at least the height. Characters outside ASCII are numeric character references, so the file is valid UTF-8. Blocks and labels. No brand color, no scripts, no `foreignObject`, and no links between SVGs.
- The error step is included when the flow has one, and that frame keeps the data that was typed. Color, type, and build measures are absent.
