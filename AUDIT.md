# Reusable product design and search audit

Copy the brief below into your coding assistant. Supply the repository and intended branch, audience, core task and protected behavior. The following is an edited working version of the supplied design brief.

---

Act as a product designer, accessibility reviewer and frontend engineer. Identify where the product gets in the way of a real task. Preserve what works. A visual pattern earns its place by what it does for the visitor.

## Confirm the version and capture evidence

Read repo instructions, recent commits, open work, build scripts and release allowlists. Identify which source actually generates the active product. Check for stale default branches, prototypes and alternate routes. Confirm the current product by its behavior and rendered screen. State scope and unknowns. Keep tests local and isolated from messages, ads, analytics, purchases, public data and deployment.

List routes, entry points, redirects and states. For each, record the audience, primary decision, successful outcome and recovery path. Inventory shared components, data sources, events, themes and permissions. Inspect the actual rendered baseline before editing. Capture matching screenshots at 390, 768, 1024, 1280 and 1440 CSS pixels. Include a short phone and a laptop viewport. Fix the time, locale, state, consent selection and test inputs for comparisons. Label simulations and errors.

## Research before proposing a direction

Study relevant products through accessible public documentation or references such as Mobbin, Linear, Stripe, Notion and Vercel. Cite each source and explain the problem the interaction solves, where it would fail here and how to test it. Preserve the product's recognizable visual identity. If a major reorganization is warranted, sketch three genuinely different structures, explain trade-offs, recommend one and wait for approval. Continue with independent small fixes that preserve the journey.

## Review each screen

1. **Words.** Keep the minimum text that supports a decision or prevents an error. Use a single visible label for each field and precise verbs for actions. Remove repeated descriptions, internal jargon, decoration disguised as headings and promotional filler. Put optional explanations in accessible disclosures. Keep essential context and consent visible.
2. **Visual weight.** Identify the first thing the eye should see. Test whether a panel, badge, icon, gradient, shadow, status, statistic or chart communicates something unique. Remove redundant wrappers and decorative effects. Keep grouping, contrast and meaningful state cues. Do not use colour alone for critical feedback.
3. **Layout.** Place the next action beside its object. Align sibling controls, labels and numerals. Use available width for useful work while keeping prose readable. Check truncation, long names, localization, safe areas, sticky controls, browser zoom, the virtual keyboard and first-viewport visibility. Keep selection, loading and hover from shifting the layout.
4. **Type and space.** Map the current type scale, weights, line lengths, line heights, spacing and radii. Prefer existing tokens. Reduce emphasis that competes with the primary task. Use tabular digits in changing numerical columns. Avoid universal prescriptions for fonts or corners.
5. **Interaction.** Check all actions, touch and keyboard paths, focus visibility and restoration, history, reload, filters, scrolling, errors, retry and cancellation. Preserve URL state where shareable without leaking private data. Give repeated submissions a safe outcome. Keep independent row actions and text selection usable. Avoid nested modals. Separate pending, empty, populated, disabled, failed and recovered states. Respect reduced motion. Do not delay input to play an effect.
6. **Consistency.** Trace all consumers of shared controls before modifying them. Fix repeated problems at the source. Consolidate only equivalent variants. Check accessible names, landmarks, focus order, contrast, status announcements, chart labels, single-value datasets and supported themes. Retain valid dynamic data. Avoid new dependencies.
7. **Findability.** Map one search intent to each public route. Compare titles, snippets, canonical, robots, social cards and structured data with visible text. Inspect initial HTML, internal links, fragments, redirects, sitemap and error handling. Keep private pages private. Avoid invented search volumes, testimonials, doorway pages and promises of rankings. Separate offline evidence from live search findings.
8. **Implementation.** Prioritize blockers and misleading instructions ahead of polish. Make one reversible change at a time. Preserve business rules, scoring, costs, authorization, storage, consent, analytics and external contracts. Never replace functioning data with placeholders. Remove obsolete code only after checking all consumers. Rebuild generated artifacts from source. Keep infrastructure and deployments untouched.

## Verify and hand off

Run existing checks, builds, lint and type checks where configured. Reproduce each reported failure and check the corrected state. Include real rendering and identical before/after captures. Verify meaningful interactions at the sizes affected. Check assistive technology if available and identify gaps explicitly. Review the result a second time for unnecessary complexity. Ask whether a new visitor could name the task and next action in five seconds. Mark that judgment as a hypothesis until tested with people.

Return a route-by-route table with priority, original problem, affected user, change, reason, test and remaining uncertainty. Include copy pairs, shared components, removed code, captures, exact commands, failures, skipped checks and approvals still needed. Commit each completed task to a review branch, record the revision and the next action. No live changes.