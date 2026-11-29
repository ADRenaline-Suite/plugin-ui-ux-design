<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="user-flow.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 UI/UX Design](../../../README.md) / [Arrange screens](../SKILL.md)

# User flow

Source: Nielsen Norman Group, Task Analysis, for the task the path completes. The drawing is a screen flow in Mermaid, not a UML diagram.

## What it fixes

The path between screens to complete a task, including decisions and returns.

## What it leaves open

The layout of each screen. That is the wireframe or the wireflow.

## How to do it

1. A node is a screen. A decision is a diamond with named exits. The start is the first screen of the task.
2. Every path ends in success, in an error the person can leave, or in an exit the user asked for. If a node has no exit, it is a dead end: mark it and leave the delivery `proposed` until it is resolved.
3. The error of a task that keeps data returns to the screen where that data is.
4. Use `flowchart`. Do not use UML activity, state, or sequence syntax.
5. The Markdown names the task and lists the screens.

## Template

````markdown
# User flow — <task>

- Task or use case:
- Source: Nielsen Norman Group, Task Analysis. This flow is not UML.

```mermaid
flowchart TD
  details[Payment details] --> charge{Charge}
  charge -->|done| result[Result]
  charge -->|failed| error[Error]
  error --> details
```

## Screens

| Screen | Task it covers |
| --- | --- |
````

## Example

Pay with a card. From "Payment details" the path goes to "Result" if the charge succeeds, or to "Error" if it fails. "Error" returns to "Payment details".

## Prerequisites

- **Task.** An `accepted` task analysis, or the task in this turn. If neither exists, and this subject has no tasks file yet, write it with template `single-task`. State of that file: `proposed`. Do not open a second tasks file. This flow stays `proposed` when the task is that template or an existing `proposed` tasks file. This flow stays `accepted` when the task was stated in this turn or came from an `accepted` task analysis. Change it with `/uiux-tasks`. Regenerate this flow with `/uiux-user-flow`.
- **Screens.** The list of screens on the path, in this turn. If it is missing, template `linear-three`: screens named in the request, in that order; one screen becomes that screen then a result, and the error returns to it with the data kept; none named becomes form, wait, result. A payment or an irreversible action inserts confirm before the result. State: `accepted`. Change it with `/uiux-user-flow`. Regenerate with `/uiux-user-flow`.

## Prompts

In one message:

```text
/uiux-user-flow for pay with a card.
The task is pay with a card.
Screens: cart, payment, result. If the charge fails, it returns to payment with the data still filled in.
```

In order, omitting the ones already met:

```text
/uiux-tasks
The goal is to pay an order with a card. Tasks: review the amount, enter the card, confirm.
```

## Done

- The drawing is a Mermaid `flowchart`. Nodes are screens. Decisions have named exits. It is not UML activity, state, or sequence syntax.
- Every path ends in success, in an error the person can leave, or in an exit the user asked for. A node with no exit is marked and the delivery is `proposed`.
- An error that keeps data returns to the screen where that data is. Each screen names the task it covers. Layout is not drawn.
