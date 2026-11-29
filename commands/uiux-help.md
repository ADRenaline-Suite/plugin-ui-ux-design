---
name: uiux-help
description: "ADRenaline. Help: catalog of plugin-ui-ux-design (skills, rules, commands, agents)."
---

# Help — ADRenaline UI/UX Design

Print this catalog as the reply. Do not run any skill or command. Do not invent entries that are not listed. If a component was added to the plugin and is missing here, add one line from its frontmatter `description` and say the catalog was refreshed.

When this help command is the first command in the message, every command, skill, or rule named after it is the subject of the help. Do not run those names. Do not print the full catalog. For each name, in the order given, print its catalog line (the linked id and the sentence). When the README has a heading for that command, also print the paragraphs under that heading, up to the next heading. A skill name uses the skill's catalog line and the README group that names that skill, up to its first command heading. A name that is not in this catalog is one line: it is not in this plugin. Do not invent what it does, and do not write a file.

Write the sentences in the language of the request. Keep command names, file ids, and every URL unchanged. Every id is a markdown link to the GitHub URL on its line. Do not print a repository `name` as the visible label of a plugin.

Keep the section headings, in this order: Plugin, Commands, Skills, Rules, Agents, Output, Not in this plugin. The title and the Plugin line show `ADRenaline` plus the `displayName`, then one sentence on what the plugin does. Under Commands, group the lines by the skill named in the line. Each group opens with that skill name linked to its SKILL.md. One line per item: the linked id, then the sentence. Output links this plugin's GitHub repository under that same label. A plugin under Not in this plugin uses `ADRenaline` plus its short name, and links to its GitHub repository only when that repository exists.

## Plugin

- [**ADRenaline UI/UX Design**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/README.md) — Designs the experience and the interface of screens, from the task through handoff and evaluation, and frames a design sprint, without writing the code.

## Commands

- [**/uiux-help**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/README.md) — This help (one-line catalog of the plugin).
- [**/uiux-tasks**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/understand-user/references/tasks.md) — Task analysis (skill understand-user): the person's goal, the tasks, the steps, and the order, before any screen is drawn.
- [**/uiux-journey-map**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/understand-user/references/journey-map.md) — Journey map (skill understand-user): one person's path through a scenario, with actions, thoughts, emotions, and opportunities, without proposing the interface.
- [**/uiux-brief**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/understand-user/references/brief.md) — Design brief (skill understand-user): the problem, who it is for, the constraints, and the measurable success criteria, before the form of the interface is chosen.
- [**/uiux-sprint-frame**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/facilitate-design-sprint/references/sprint-frame.md) — ⚠️ HEAVY — Design-sprint frame (skill facilitate-design-sprint): the long-term goal, the questions the week must answer, and the target moment, before any solution is drawn.
- [**/uiux-solution-sketch**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/facilitate-design-sprint/references/solution-sketch.md) — Solution sketch (skill facilitate-design-sprint): one competing idea in three beats, before a winner is picked. It is not the screen sketch.
- [**/uiux-sketch**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/specify-screen/references/sketch.md) — Sketch (skill specify-screen): the idea of a screen and its blocks (named zones), without measure, color, or final copy.
- [**/uiux-wireframe**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/specify-screen/references/wireframe.md) — Wireframe (skill specify-screen): hierarchy and layout of a screen by window size, without brand color or a final typeface.
- [**/uiux-mock**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/specify-screen/references/mock.md) — ⚠️ HEAVY — Mock (skill specify-screen): the visual appearance of a screen with the UI kit tokens, without the path or the specification for building it.
- [**/uiux-prototype**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/specify-screen/references/prototype.md) — ⚠️ HEAVY — Prototype (skill specify-screen): linked screens for walking a task in the browser, without measures or accessibility requirements.
- [**/uiux-handoff**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/specify-screen/references/handoff.md) — ⚠️ HEAVY — Handoff (skill specify-screen): measures, states, copy, behavior by window size, and accessibility, so the screen can be built without guessing.
- [**/uiux-user-flow**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/arrange-screens/references/user-flow.md) — User flow (skill arrange-screens): the path between screens to complete a task, with decisions and returns, without the layout of each screen.
- [**/uiux-wireflow**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/arrange-screens/references/wireflow.md) — ⚠️ HEAVY — Wireflow (skill arrange-screens): the same path of a task, with the hierarchy of each step in view, without color or build measures.
- [**/uiux-sitemap**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/arrange-screens/references/sitemap.md) — Sitemap (skill arrange-screens): which screens exist and how they are grouped, without the path of a task or the look of each screen.
- [**/uiux-moodboard**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/define-appearance/references/moodboard.md) — Moodboard (skill define-appearance): visual direction (references, color, type, and tone) on sample screens, before tokens and components are fixed.
- [**/uiux-ui-kit**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/define-appearance/references/ui-kit.md) — UI kit (skill define-appearance): components, tokens (color, typography, space, radius, and elevation), and rules for repeating the design, with presets plain (default), dense, material-3, hig, and fluent-2.
- [**/uiux-heuristics**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/evaluate-ui/references/heuristics.md) — Heuristic evaluation (skill evaluate-ui): usability problems visible on a screen, with the heuristic, the place, the severity, and the correction.
- [**/uiux-cognitive-walkthrough**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/evaluate-ui/references/cognitive-walkthrough.md) — Cognitive walkthrough (skill evaluate-ui): whether someone who knows the task, and does not know this interface, can take each step by exploring.
- [**/uiux-consistency**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/evaluate-ui/references/consistency.md) — Consistency (skill evaluate-ui): where a screen drifts from the UI kit's components and tokens.
- [**/uiux-flow-review**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/evaluate-ui/references/flow-review.md) — Flow review (skill evaluate-ui): problems in the path of a task, without judging the look or the code.
- [**/uiux-implementation-review**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/evaluate-ui/references/implementation-review.md) — Implementation review (skill evaluate-ui): differences between the built screen and the handoff in measures, tokens, states, window sizes, and copy.
- [**/uiux-usability-test**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/test-with-users/references/usability-test.md) — Usability test plan (skill test-with-users): scenario tasks, who takes part, what to observe, and how to record it, without running the session or calculating results.
- [**/uiux-test-analysis**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/test-with-users/references/test-analysis.md) — Usability test analysis (skill test-with-users): success rate per task, time, problems by severity, and the SUS score if there was one.
- [**/uiux-card-sorting**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/test-with-users/references/card-sorting.md) — Card sorting (skill test-with-users): a plan for how people group content and, when there is data, the groups that came out, without evaluating a sitemap that already exists.
- [**/uiux-tree-testing**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/test-with-users/references/tree-testing.md) — Tree testing (skill test-with-users): a plan and an analysis of whether people find a destination in the sitemap, without the visual appearance of the screen.
- [**/uiux-heart**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/test-with-users/references/heart.md) — HEART metrics (skill test-with-users) for a product already launched: experience goal, signal, and metric (attitude, engagement, adoption, return, and task success).
- [**/uiux-decision**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/record-decision/references/decision.md) — Design decision (skill record-decision): the context, the options, the decision, and the consequences, and whether that decision governs.

## Skills

- [**understand-user**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/understand-user/SKILL.md) — Analyzes the user's tasks, builds the journey map, and closes the design brief before any screen is drawn.
- [**facilitate-design-sprint**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/facilitate-design-sprint/SKILL.md) — Frames a design sprint and records one competing solution sketch.
- [**specify-screen**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/specify-screen/SKILL.md) — Produces the sketch, wireframe, mock, prototype, or handoff of a screen, from least to most concrete.
- [**arrange-screens**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/arrange-screens/SKILL.md) — Arranges the screens of a task into a user flow, a wireflow, or a sitemap.
- [**define-appearance**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/define-appearance/SKILL.md) — Sets the visual direction of the interface in a moodboard and the UI kit with its tokens. If no kit is selected, the plain preset is used.
- [**evaluate-ui**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/evaluate-ui/SKILL.md) — Evaluates an interface without users through heuristics, a cognitive walkthrough, consistency with the UI kit, a flow review, or an implementation review.
- [**test-with-users**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/test-with-users/SKILL.md) — Plans and analyzes a usability test, a card sort, a tree test, or HEART metrics.
- [**record-decision**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/skills/record-decision/SKILL.md) — Records a design decision with its context, the options, the decision, and the consequences.

## Rules


- [**output-folder**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/rules/output-folder.mdc) — Agent decides. Every file goes in `adrenaline/ui-ux-design/` (or outputDirs["plugin-ui-ux-design"] in .cursor/adrenaline.json).
- [**finish-the-task**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/rules/finish-the-task.mdc) — Agent decides. Finish the task. A missing input is created from the project and the practice. Plugins do not stop each other.

- [**ui-fidelity**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/rules/ui-fidelity.mdc) — Agent decides. A missing design input uses a named template and is recorded as assumed. Template `single-task` leaves that tasks file and the piece written from it `proposed`. A missing kit, copy file, or accessibility note is written in this turn and the task continues. A proposed piece is edited in place. An accepted piece changes only when the message names its number and says amend or new version.
- [**design-sprint**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/rules/design-sprint.mdc) — Agent decides. A design sprint writes the frame and one competing solution sketch, and asks the other commands for the rest of the week.

## Agents

- [**plugin-ui-ux-design**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design/blob/main/agents/plugin-ui-ux-design.md) — Use when the request asks for tasks, a journey, a brief, a screen, a UI kit, a design sprint, or a review of an interface.

## Token budget

- **FIXED-TAX** — This plugin: `0` tokens from `alwaysApply: true` rules (unless noted below). Suite target: under ~1500 tokens/turn across installed plugins. See `adrenaline/software-architect/012-adr-presupuesto-contexto-tokens.md`.
- Rules listed above are **Agent decides** (`alwaysApply: false`) unless a line says **Always**.
- **⚠️ HEAVY** — Prefer a dedicated chat for large references or multi-file design/architecture/context refreshes. Do not mix with unrelated implementation.
- Skills and subagents do not inject their full body every turn; cost appears when they are used.

## Output

- Repository: [**ADRenaline UI/UX Design**](https://github.com/ADRenaline-Suite/plugin-ui-ux-design).
- Folder: `adrenaline/ui-ux-design/<topic>/` (override via `.cursor/adrenaline.json`). One subject is one folder. An existing `ui-ux-design/` at the project root keeps receiving files.
- Name: `<NNN>-<type>-<topic>.<ext>`, with monotonic `<NNN>`. The prose follows the language of the request. The type stays the English piece id.

| Format | Description |
| --- | --- |
| `.md` | Specification of the piece. User flow and sitemap include Mermaid. |
| `.svg` | Sketch, wireframe, mock, prototype, handoff, moodboard, and wireflow, one per screen. |
| `.tokens.json` | UI kit tokens in DTCG 2025.10. |
| `.csv` | Test observations, SUS answers, card sorting, and tree testing. |
| `STATUS.md` | State of each file. Columns stay `N`, `archivo`, `estado`, `sustituye`, `notas`. |
| `ORIGIN.json` | Folder marker: `suite`, `plugin`, `repository`, `convention` `adr-001`. Not an `<NNN>` file |

## Not in this plugin

- UML diagrams → [**ADRenaline UML Diagrams**](https://github.com/ADRenaline-Suite/plugin-uml-diagrams).
- WCAG audit and accessibility notes → ADRenaline Accessibility.
- Interface copy → ADRenaline UX Writing.
- Use case → ADRenaline Project Manager.
- Test scenario → ADRenaline QA Engineer.
- Interface code, instrumentation, and Core Web Vitals → ADRenaline Frontend.
- The business outcome of a design sprint → ADRenaline Product. This plugin writes the frame and the solution sketch, and asks the commands that already exist for the rest of the week.

In Claude Code, commands use the prefix `/plugin-ui-ux-design:` (example: `/plugin-ui-ux-design:uiux-help`).

## Done

- With no names after this command, the reply is this catalog. Every id is a markdown link to the GitHub URL listed here. Commands are grouped by skill.
- With names after this command, the reply is only the help for those names, in that order: the catalog line and, when the README has it, the paragraphs under that heading. The other names were not run.
- No skill ran. No command ran. No file was written.
- No entry was invented. If a component exists in the plugin and is missing here, one line was added from its `description` and the reply says the catalog was refreshed.
