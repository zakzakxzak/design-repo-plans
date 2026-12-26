# PG Reads · Free Throw Streak

**Review only.** These structural sketches require approval. Keep the current game and make small fixes independently. The first option is my candidate for testing because it keeps the player’s thumb in one place.

![Three layout studies for PG Reads](options.svg)

## Research · 26 December 2026

Source snapshot `2b31fac`, folder `production/`. In `line.html`, the opening screen has a starting court selector, goal, Play, leaderboards and resource links. The live view has one Shoot control and a status line. A miss brings back coaching, optional nickname, ranking, restart and sharing. In `practice.html`, a separate unranked drill lets a player try narrower targets. Do not imply that practice submits a score. Preserve the shrinking green arc, hold and release mechanics, court identities, daily position, storage and existing period rules.

The following product documentation was checked for transferable interactions. It does not establish what PG Reads players prefer.

- [Linear](https://linear.app/docs/start-guide) offers a demo before account setup. Preserve play before nickname entry.
- [Stripe Checkout](https://docs.stripe.com/payments/checkout/how-checkout-works) documents embedded and full-page interactions. Compare a persistent lower action area against a dedicated result screen.
- [Notion](https://www.notion.com/help/views-filters-and-sorts) offers a side view that keeps the main work area available. On wider screens, this suggests keeping the hoop visible beside a result.
- [Vercel](https://vercel.com/docs/deployments/managing-deployments) distinguishes current and previous deployments. Keep the current streak visually separate from personal best and published placement.

## Editorial · Three different structures

**A · Court first.** Open on the court with Play closest to the thumb. Reuse the same footprint for Shoot and Restart. Put secondary destinations below the court and keep the coaching line above the control after a miss. This preserves the quick replay loop. Reject if players trigger an unintended restart while releasing or lose sight of the hoop.

**B · Training split.** On a wide display, place the target drill and timing feedback beside the shooting surface. On phones, put the feedback directly below the meter in a single column. This makes practice and ranked play easier to distinguish but could divide attention. Test only on the practice page first. Reject if the player must scroll to release or mistakes a drill for a ranked streak.

**C · Scorebook.** After a miss, replace the court with a text-led result, one diagnosis, the recorded timing and a prominent Restart. Retain Share, Home and eligible nickname controls. Show pending and offline placement explicitly. This gives the explanation room but removes court context. Reject if replay takes another step or sharing obscures recovery.

## QA self-review and reusable method

1. Trace the real entry, action, error, recovery and exit states. Save a baseline before changing a shared element.
2. Document one interaction per reference, who benefits and how it might fail here. Sketch alternatives that change structure, then stop for approval.
3. Compare the same court, target, run and data at 390, 768, 1024, 1280 and 1440 CSS pixels. Test first action discovery, short-hold cancellation, mistimed release, submitted and offline results, then immediate restart.
4. Check input continuity using [game accessibility guidance](https://gameaccessibilityguidelines.com/ensure-that-all-areas-of-the-user-interface-can-be-accessed-using-the-same-input-method-as-the-gameplay/). Check [WCAG 2.2 target size](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html), including spacing exceptions. Prefer larger targets for repeated shooting.
5. Ask a new player what to do within five seconds, why the streak ended and whether the result was submitted. Remove a cue only when comprehension and access hold up.

Open questions include physical phone reach, accidental presses and whether missed shots are understood. These are research proposals. No gameplay change, public release, outreach or ranking claim is part of this study.
