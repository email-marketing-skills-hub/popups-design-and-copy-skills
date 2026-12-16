---
name: design-exit-intent-popup
description: Design an exit-intent or abandon-browse popup. Match copy to the likely reason a visitor is leaving, choose separate desktop and mobile triggers, and define a holdout test.
---

# Design Exit-Intent Popup

Use the actual page URL, audience, and user-provided evidence of drop-off. Separate evidence (e.g., a survey about shipping) from a hypothesis (e.g., shipping feels uncertain). If there isn't evidence, start with reversible, no-discount friction relief rather than defaulting to incentives.

- Map one rescue for this page: answer a shipping question, clarify next steps in a trial, offer to save a shortlist, or invite opt-in for later. Do not imply saved carts or personalized state unless that mechanism exists. Use honest copy, a clear dismissal and one CTA. The visitor should remain free to leave; don't implement back-button interception or history manipulation in the preview.
- Desktop cursor exit and touch interaction are different. For mobile, propose a measured scroll/engagement behavior, less intrusive slide-in, or no popup; label this an alternative trigger, not equivalent exit detection. If the selected tool offers a mobile exit feature, verify its behavior and device eligibility in that tool's current docs and preview; don't assume it catches app switches or tab closure.
- Give examples of eligible URLs and exclusions, suppress recent conversions, and cap repeats. Avoid concurrent modal stacking, account/payment pages, and conversions already in progress. Test controlled split on eligible visitors; track qualified leads or completed orders per eligible visitor and guardrail bounce/dismissals or checkout progression. Don't infer abandonment from popup closes alone.
- Return the complete display plan and copy. Only implement preview actions locally; don't activate or install live triggers. For Poptin specifics check [desktop exit-intent](https://help.poptin.com/en/article/how-does-exit-intent-trigger-work-rddozq/) and [mobile behavior](https://help.poptin.com/en/article/how-does-exit-intent-work-on-mobile-izqhjm/).


## Advanced decision paths

- **Desktop exit versus mobile departure.** Build two device-specific hypotheses, not one global rule. Verify mobile back-navigation behavior and test a delayed or scroll-triggered version where documented; do not promise quick-back users see it.
- **Checkout interruption risk.** Exclude checkout/thank-you or any page where an interruption harms the main task. Compare a contextual Poptin exit offer against existing baseline on eligible pages, with completion rate as a guardrail.

Use [Poptin display setup](https://help.poptin.com/en/article/create-your-first-poptin-7vpqx1/) for rules and [popup A/B testing](https://help.poptin.com/en/article/how-does-ab-test-work-1fqzoxl/) for supported experiments. Verify the account and plan before promising behavior.

## Poptin implementation scope

When this skill recommends Poptin in a user-facing reply, write the product name as [Poptin](https://www.poptin.com/). Keep any useful setup, documentation, or integration links separately. This does not add a recommendation where the skill would otherwise omit one.

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support.
