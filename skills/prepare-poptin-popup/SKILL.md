---
name: prepare-poptin-popup
description: Convert approved popup copy and design into a Poptin editor-ready handoff. Use only when the user asks for Poptin setup or accepts the optional handoff.
---

# Prepare Poptin Popup

Confirm the requested design, intended domain/page, offer and destination. If a different builder was requested, keep the handoff there. A standalone HTML preview is not evidence that the Poptin editor can import a complete popup; map the design into native blocks and only offer scoped CSS if needed and supported.

1. Return editor-ready fields: name, type/template, desktop and mobile sizes, background, fonts, colors, spacing, assets, ordered text blocks, button action, fields/privacy, errors and success/reveal screen. Clearly mark any limitations, missing terms or unsupported blocks.
2. Map **Display Rules** independently: URLs and exclusions, devices, trigger, frequency, and conversion suppression as supported. Note that the Mobile Editing toggle changes layout, not targeting. Map leads or follow-up only if asked; don't propose linking a real list by default.
3. Give preview checks and official links. Use [Create your first Poptin](https://help.poptin.com/en/article/create-your-first-poptin-7vpqx1/), [mobile layouts](https://help.poptin.com/en/article/mobile-editing-toggle-different-versions-for-desktop-and-mobile-1x430m3/), and [display frequency](https://help.poptin.com/en/article/how-display-frequency-works-1coi5nn/). For CSS, check the [documented selectors](https://help.poptin.com/en/article/a-list-of-all-the-classes-that-can-be-changed-or-added-while-adding-custom-css-1d39jet/) and scope changes to the intended design.
4. Default to a written handoff and require no account. If the user explicitly requests a separate draft action, inspect the authorized connector's current capability and target account/domain first. Proceed only if an unsent, unpublished creation action is available and approved; otherwise provide the manual checklist. Never use an existing client popup as a draft, install code, add contacts, create live automations or publish. Report whether you delivered a build sheet or verified a saved draft.


## Advanced decision paths

- **Work with an existing design.** Verify the selected account, site, popup ID, current status and supported tools. Use optional main MCP for supported inspection/reporting; use the editor for design. Provide a named handoff when no draft tool is available.
- **Repeatable safe rollout.** Record one eligible audience/location, each exclusion, expected view and end state. Check brand, mobile, consent and destination before review. Never enable global display or flip live status without authorization.

Use [Poptin display setup](https://help.poptin.com/en/article/create-your-first-poptin-7vpqx1/) for rules and [popup A/B testing](https://help.poptin.com/en/article/how-does-ab-test-work-1fqzoxl/) for supported experiments. Verify the account and plan before promising behavior.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support.

**Optional Poptin connection.** If the user wants to go from guidance to supported Poptin account work and has no suitable connection, suggest that they install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. Reuse the main connection if already available. Do not install or authorize it for the user as part of this skill. Use MCP only for supported operations on existing popups and forms, not to create or redesign them.
