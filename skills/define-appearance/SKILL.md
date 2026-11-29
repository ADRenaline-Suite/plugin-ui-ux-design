---
name: define-appearance
description: Sets the visual direction of the interface in a moodboard and the UI kit with its tokens. If no kit is selected, the plain preset is used. Use it when someone asks how the interface looks, or asks for the components or the design tokens.
---

<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="SKILL.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 UI/UX Design](../../README.md)

# Define the appearance

Produce the moodboard or the UI kit. The kit governs the mock and the handoff. If the product already has a kit, start from that one and do not invent another. If it does not, use a preset from [references/presets.md](references/presets.md). When none is selected, the preset is `plain`.

Source of the tokens: Design Tokens Format Module 2025.10 and Color Module 2025.10 (W3C Design Tokens Community Group, Final Community Group Report, 28 October 2025). They are stable and they are not a W3C standard. Do not cite a later draft. Components follow the product's UI kit. Atomic Design (Brad Frost) is only a possible grouping model when the product does not have its own yet. The moodboard has no single standard in the sources: it records references, color, type, and tone applied to screens.

## Before writing

1. If this turn comes from a command, the piece is already fixed.
2. Read only `references/<piece>.md` for the piece they asked for. Do not read references from another skill. For the UI kit, also read `references/presets.md` and the one preset it selects.
3. Platform: web, or the native guide (Apple Human Interface Guidelines, Material Design 3, Fluent 2). If the guide contradicts the kit, say so and follow the kit.
4. Themes: only the ones the product has (light, dark, brand variants). Do not add a theme. The five presets are light only.
5. For the UI kit, follow `references/presets.md`. An accepted kit of the product wins. Values written in this turn win over a preset. A named preset is copied as it is. If none is selected, use `plain` and say so, and name `dense`, `material-3`, `hig`, and `fluent-2`. Do not invent a palette.
6. Do not draw the flow or audit WCAG. Do not write HTML or interface code.

| Request | Piece | Reference |
| --- | --- | --- |
| Visual direction | moodboard | [references/moodboard.md](references/moodboard.md) |
| Components, tokens, and rules | UI kit | [references/ui-kit.md](references/ui-kit.md) |

## Language

The instructions stay in English. Write the artifact in the language of the request. If the request names a language, use that one. Otherwise use the language the request is written in. Keep names the person already used. Translate the headings of the reference template and keep the same fields. The type in the file name stays the English piece id (`moodboard`, `ui-kit`). `$description` on a token follows the artifact language. `STATUS.md` columns stay `N`, `archivo`, `estado`, `sustituye`, `notas`. The reply uses that same language, including the Assumed block when a template was applied and the three parts when a prerequisite still stops the delivery. The prompts in the reference are the English wording: show them in the language of the request and keep the command names.

## When a prerequisite is missing

A prerequisite is met by an `accepted` file of that piece, or by the fact written in this turn. The piece reference names each prerequisite, the template that fills it, the state that template leaves, the command that replaces it, and the command that regenerates this piece.

Use sources in this order: an `accepted` file, then the fact written in this turn, then the template. Do not apply a template when a higher source exists.

When the reference gives a template, write the files. In the same turn, also write the earlier pieces that reference says to write, each with its own `<NNN>`, and only those. Do not write a piece this request does not need.

In the Markdown, add a heading `Assumed`, translated to the language of the request. One line per template: the gap, the template id, and the value used. `STATUS.md` `notas` for that row lists the template ids (`assumed: plain, linear-three`).

After the folder, the files, the `N`, and the state, close with this block, in the language of the request. One line per template. Omit the block when nothing was assumed.

```text
Assumed automatically (there was no accepted file and this message did not bring it):
- <gap>: template <id> (<value used>). Change it with <command>. Regenerate with <command>.
```

A template the reference marks `accepted` leaves the delivery `accepted`. A template the reference marks `proposed` leaves it `proposed`. Each line says the value is a starting point, taken automatically, and is not a fact from the user, from research, or from another plugin.

If the reference gives no template and does not stop, write the artifact as it says and, when you close, name the command that fills the gap. Say that the blank was left on purpose and that nothing was invented for it.

A missing input does not stop the task. Read the project first. When the copy, the notes, the kit, the task, or the path is missing, write it in this turn from the request and the practice, record it under Assumed, and continue. Do not reply with only "Missing:".

A review uses the built screen, the code, or the description in this turn. If none of those exist and the person asked to build, build first. A measurement nobody ran and a quote nobody said stay blank. The rest of the task is still delivered.

Copy and accessibility notes that the task needs are written in this turn from the request, the project's existing text, plain language, and WCAG 2.2 AA. A palette uses the project's tokens, a named preset, or plain. Do not invent a persona's biography or the winner of a sprint. Do not produce a sketch, a mock, or a handoff unless the person asked for that file.

## Finish the task

Deliver what was asked. Fill missing facts from the project and this skill's practice. Do not invent wireframes, mocks, handoffs, use cases, copy files, or accessibility notes unless the person asked for them. Do not stop with only a Missing list.

## Delivery

The folder is `adrenaline/ui-ux-design/` at the project root. If `.cursor/adrenaline.json` has `outputDirs["plugin-ui-ux-design"]` set to a relative path, without `..` and not absolute, use that path. If the file, the key, or a valid path is missing, use `adrenaline/ui-ux-design/` and, in the last case, say so. If `adrenaline/ui-ux-design/` does not exist yet and `ui-ux-design/` at the project root already has this plugin's `ORIGIN.json` or `STATUS.md`, keep writing there and say so. Create the folder if it does not exist. Do not write outside it. Do not choose another plugin's folder.

One subject is one subfolder, `<topic>` in kebab-case (`login`, `crud-usuarios-permisos`). Each piece of that subject goes in `<topic>/<type>/`, where `<type>` is the English piece id (`wireframe`, `sketch`, `mock`, `tasks`), including the files written in the same turn. A different subject gets a new subfolder. `<NNN>` is the next free number in the whole output folder, and it is not reused. `STATUS.md` and `ORIGIN.json` stay in the output folder. The `archivo` cell is `<topic>/<type>/<file>`.

`<NNN>` is the next free integer, three digits, and it is not reused. The moodboard is `<NNN>-moodboard-<topic>.md` plus one SVG per sample screen, `<NNN>-moodboard-<topic>-<screen>.svg`. The UI kit is `<NNN>-ui-kit-<topic>.md` and `<NNN>-ui-kit-<topic>.tokens.json`. Same delivery, same `<NNN>`.

Keep `<folder>/STATUS.md` with columns `N`, `archivo`, `estado`, `sustituye`, and `notas`. The states are `proposed`, `accepted`, `deprecated`, and `superseded`. When choosing what to follow, the order is `accepted`, then `proposed`, then `deprecated`, then `superseded`.

Keep `<folder>/ORIGIN.json` beside `STATUS.md`. It is not an `<NNN>` file and it has no row in `STATUS.md`. Write it when the folder is created. On a later delivery, write it again only when it is missing or a field differs. The fields are `suite` `ADRenaline-Suite`, `plugin` `plugin-ui-ux-design`, `repository` `https://github.com/ADRenaline-Suite/plugin-ui-ux-design`, and `convention` `adr-001`. The marker names the folder. It does not say that each file inside is unchanged.

If this subject already has this piece:

- A `proposed` file is edited. Keep the `<NNN>` and leave it `proposed`. Do not open another file. A `proposed` file is never marked `superseded`. A request for a new version of a `proposed` file still edits that file.
- An `accepted` file stays as it is unless this message is a direct instruction. The instruction names the `<NNN>` and one act: amend (`amend 012`, `enmienda el 012`) or a new version (`new version of 012`, `versión nueva del 012`). Amend edits that file, keeps the `<NNN>`, and keeps `accepted`. A new version takes the next `<NNN>` and leaves that new row `proposed`. The rows of the previous `<NNN>` become `superseded` (`sustituye` points at the new `N`). Delete the previous files. Keep those `STATUS.md` rows. Set `notas` to `file removed`, with no `|`.
- A change to an `accepted` file that does not name the `<NNN>` and the act writes nothing. The reply asks for one instruction: amend that `<NNN>`, or a new version.
- A `deprecated` file is deleted when the user asks to remove it. The `STATUS.md` row stays, state `deprecated`, `notas` `file removed`, with no `|`.
- A new subject, or a piece this subject does not have yet, takes the next `<NNN>`. Its state is the one this skill names for a new delivery.
- When more than one `proposed` file matches this piece and this subject, edit the one with the highest `<NNN>` and say which one.

A new delivery is `accepted`. It is `proposed` if the user asks for a draft, the kit does not cover the themes the product already has, or the moodboard used template `neutral`. When the kit comes from a preset, `notas` names the preset id (`plain`, `dense`, `material-3`, `hig`, `fluent-2`). When you close, say the folder, the files, the `N`, the state, and, if `plain` was used because none was selected, the other four presets in the Assumed block.

## Done

Before you close, evaluate this list and the `## Done` list in the reference for this situation. A command fixes the situation: use the reference that command names. Every item is true, or you fix the delivery in this turn. Do not leave a file that fails an item. Do not mark it `accepted` while an item fails. A template the reference names is applied and recorded under Assumed; the delivery uses the state that reference names. A missing input is written from what was read and from the request, then the piece continues.

- The situation of this turn is the only one written, unless the request asked for two. Each delivery has its own `<NNN>`.
- A `proposed` file of this piece is edited in place and stays `proposed`. An `accepted` file changes only when the message names its `<NNN>` and says amend or new version. A new version marks the previous row `superseded`, deletes that file, and keeps the row.
- Files are only in the output folder, under `<topic>/<type>/`, named as Delivery says. `<NNN>` is not reused. `STATUS.md` matches the files and the state this situation allows. A gap the reference leaves as `proposed` stays `proposed`.
- `ORIGIN.json` is in the output folder. Its four fields match this plugin. It has no row in `STATUS.md`.
- The artifact language matches the request. `STATUS.md` columns stay `N`, `archivo`, `estado`, `sustituye`, `notas`.
- Every field the template requires is filled. No placeholder remains (`#…`, `<task>`, `TBD`, lorem ipsum). A field the reference tells you to leave blank until data arrives is blank on purpose, and the state is the one the reference names.
- Nothing this skill forbids was added. The reference names what stays out.
- The reply names the folder, the files, the `N`, and the state. If a template was applied, the reply ends with the Assumed block, one line per template, naming the command that changes it and the command that regenerates this piece. A blank left on purpose names the command that fills it.

## Example

Input: "UI kit for the shop." Nothing else. No accepted kit yet.

Output: `012-ui-kit-shop.md` and `012-ui-kit-shop.tokens.json`, copied from preset `plain`. The reply says `plain` was used because none was selected, and names `dense`, `material-3`, `hig`, and `fluent-2`.

Input: "Minimal UI kit for the shop, light theme. Action blue #0066cc, white background, near-black text, 16 px space."

Output: the same two files, from those values, not from a preset. The values are not corrected toward `plain`.
