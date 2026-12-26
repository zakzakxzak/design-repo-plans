# Agent review and feedback loop

Use this on an authorized product repository. It is a manual process. No autonomous job, live crawler or posting account is configured.

## Roles and sequence

| Ticket | Responsibility | Evidence |
|---|---|---|
| 01 Lead | Confirm product, repository, release branch, current commit and exclusions. Read AGENTS.md. | Version and route manifest with the correct source and build command |
| 02 Research | Study at least three distinct interaction patterns for this audience. | Links, date, observed interaction, transfer risk and acceptance test |
| 03 Search | Inspect the same revision for search intent, server HTML, metadata and index eligibility. | Findings per canonical route. Label unknown metrics. |
| 04 Browser QA | Capture the baseline independently before any changes. | Device sizes, screenshots, failure reproduction and test data policy |
| 05 Editor | Own shared source, copy and generated artifacts. Wait for 01–04. | Changes linked to problems and tests. Stop at sketches for major structural work. |
| 06 Reviewer | Rebuild from a clean revision, compare identical states and run tests. | Pass, fail, blocked or skipped for every check. Include second simplification pass. |
| 07 Lead | Resolve conflicting recommendations, verify remote files, link evidence and hand off. | Exact next step, rollback point, known risks and outstanding approvals |

Run 02–04 in parallel when authorized. Assign one writer per path. For an installed [Agent Playbook](https://github.com/zakzakxzak/agent-playbook), register corresponding tasks and dependencies, inspect matching lessons first and verify each clean revision. The local board does not move between clones. Keep the portable evidence inside the product review.

## Issue record

Copy once per finding.

- **ID and severity** · P0 blocks a critical task. P1 causes an incorrect action or major access problem. P2 adds friction. P3 is optional polish.
- **Visitor and state** · Route, device, mode, data, task and expected outcome.
- **Evidence** · Source location, observed behavior and screenshot link.
- **Change** · Old and new copy or component, alternatives rejected and risk.
- **Verification** · Method, browser, viewport, result, limitations and independent reviewer.
- **Next** · Keep, revise or defer. Owner and first action.

## Search and promotion

Start with the visitor's question. Check which page truly answers it. Link to a real action and explain what visitors will encounter. Compare initial HTML against rendered content, including scripts-off, empty and unavailable states. Keep internal navigation crawlable. Test preferred URLs, descriptive titles, headings, canonical tags, social cards, robots policy, sitemap and schema against the actual release. Do not put private screens in the index.

For a future approved campaign, draft one useful demonstration, disclose affiliation and respect the destination’s rules. Keep drafts private until approved. Report impressions, visits and first completed actions separately. Sessions, purchases and rankings cannot be inferred from successful code tests.

## Lessons to carry forward

- The newest game may be on a feature branch. Match the product name and packaging allowlist before capturing a baseline.
- A clipboard action, browser history change or press-and-hold interaction needs a functional test.
- Keep legal choices and error recovery visible. Favor short specific instructions over deleting them entirely.
- Record one failed assumption and one test that would catch it next time. Keep client details and raw logs out of shared lessons.
