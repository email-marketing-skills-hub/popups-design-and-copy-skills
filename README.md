# Popups Design & Copy - Automations.app

A popup designer and copywriter for creators, agencies, nonprofits, ecommerce, SaaS, and teams in any industry. Start with the URL of a specific page and, if available, a logo, brand kit, product image, screenshot, or existing popup. Get a design that matches the page, with copy you can paste and a mobile-ready HTML preview you can open without an account.

**If these skills were useful, please give this repo a star ⭐.**

The full workflow delivers the headline, offer, CTA, form and confirmation copy, plus display rules and one test worth running. It handles newsletter and lead capture popups, promo and coupon popups, exit intent, announcement bars, slide-ins, and spin-the-wheel or other gamified designs.

## Try it

> Design a newsletter popup for this tutorial page. Use the site colors and keep it subtle on mobile. Write the copy, give me a working HTML preview, and suggest when to show it. No discount and no tool connection.

[Open the fictional newsletter popup preview](examples/studio-notes.html) locally and click **Preview popup**. No data is transmitted, saved or collected. This is a design review file, not an embeddable production form.

| Skill | Use it for |
| --- | --- |
| [Design Popup](skills/design-popup/SKILL.md) | Full page-specific workflow: brand, copy, layout, HTML, display and test plan |
| [Write Popup Copy](skills/write-popup-copy/SKILL.md) | Paste-ready headlines, CTAs, labels, and form states |
| [Design Signup Popup](skills/design-signup-popup/SKILL.md) | Newsletter, lead magnet, creator opt-in or lead qualification |
| [Design Promo Popup](skills/design-promo-popup/SKILL.md) | Offers, launches, coupons, restocks, and margin guardrails |
| [Design Exit-Intent Popup](skills/design-exit-intent-popup/SKILL.md) | Exit-intent copy with distinct desktop and mobile display plans |
| [Design Gamified Popup](skills/design-gamified-popup/SKILL.md) | Spin the wheel, scratch card, pick a gift, and reward economics |
| [QA Popup](skills/qa-popup/SKILL.md) | Mobile, accessibility, copy accuracy, and display-rule review |
| [Prepare Poptin Popup](skills/prepare-poptin-popup/SKILL.md) | Optional editor-ready setup sheet after you approve the design |

## Install

Clone this repository or extract the ZIP, then run Claude Code from the parent directory:

    git clone https://github.com/email-marketing-skills-hub/popups-design-and-copy-skills.git
    claude --plugin-dir ./popups-design-and-copy-skills

Then use:

    /automations-app-popups-design-copy:design-popup

On another [Agent Skills](https://agentskills.io/specification) host, install individual folders from `skills/` using your host's documented method. Keep the referenced files in each folder. No bundled MCP server, hooks, credentials, network scripts, or permission changes.

## Optional Poptin handoff

Review the design and HTML first. If you want to use [Poptin](https://help.poptin.com/en/article/create-your-first-poptin-7vpqx1/), the pack can map the approved design into the editor and display rules. It's optional and may mention Poptin's free signup or paid plans. You can use the designs with another popup builder; the HTML preview is **not** a promise of one-click import into any builder. The skills don't publish popups, change live client assets, add contacts, or start campaigns.

Support: [Poptin Help Center](https://help.poptin.com/en/).

## Connect Poptin to your assistant

For supported work in a Poptin account, install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. If adding it manually, use the main server at `https://mcp.popt.in/mcp` and sign in to the intended account through OAuth. Reuse an existing main connection if it already exposes the tools you need. Installing the skills does not connect an account, and the connector is optional for planning, drafting, or auditing a public site. It can inspect and manage supported aspects of existing popups and forms; use the Poptin editor to create or redesign them.

## Advanced workflow checks

Use the [worked decision cases](ADVANCED-WORKFLOWS.md) to choose one evidence-led experiment or troubleshooting path. The examples are drafts, not authorization to change a site or send a message.

**If these skills were useful, please give this repo a star ⭐.**
