# PG Reads · Free Throw Streak

[Draft PR #6](https://github.com/zakzakxzak/pgreads-redesign/pull/6) · [All screenshots and issue list](https://github.com/zakzakxzak/pgreads-redesign/blob/design/free-throw-audit/review/design/README.md) · [Technical search review](https://github.com/zakzakxzak/pgreads-redesign/blob/design/free-throw-audit/review/design/SEO.md) · [Three possible directions](DIRECTIONS.md)

26 December 2026 · Baseline `2b31fac` · Source changes `993c63a` · Screenshots `b4867a9`. Product repo access is required to view the PR and screenshots.

## What mattered most

The control responds to a hold. A tap shorter than 200 ms cancels. The initial wording suggested touching Shoot might be enough. The revised instruction says **Hold Shoot or Space. Release in green.** That is a small change with a direct connection to the input code. Keep the illustrated court and single shooting button.

| Surface | Evidence and change |
|---|---|
| Home and shooting | Corrected hold language after cancellation and removed an arrow that rendered as a box. Preserved all five starting courts. |
| Practice | Removed a repeated list of targets. Put the unranked status beside the action. Shoot moved about 90 CSS pixels higher in the 390×844 sample. |
| Guide | Shorter lead, unchanged scoring rules and questions matched to visible answers. |
| Challenge | Describe the optional three-run contest with friends in search. Reduce emphasis on the slider container so the changing green zone carries the information. |
| Standings | Preserve All-Time in the standalone page URL. Test reload and Back/Forward as well as the selected button. Preserve the weekly canonical. |
| Privacy | Reuse the guide's reading styles and describe advertising choices in search. Keep the full disclosures. |

## What this taught the review team

The repository's default branch described a different game. Check active branches, packaging and rendered behavior before collecting evidence. Discard the old conclusions if the product changes. Do not port preview-only indexing rules to a public build.

Reviewers compared all six routes at 390, 768, 1024, 1280 and 1440 CSS pixels and added four phone pairs for the board dialog, ready, holding and miss states. In screenshots the API is intentionally unavailable. Populated standings use local fixtures in separate tests. No screenshots prove a traffic increase, real-device reach or faster human comprehension.

## Next decision

Test option A against the current controls with real players before rebuilding anything. Ask a first-time visitor to start, take a shot and restart. Watch whether the visitor taps instead of holding, can explain an early release and can separate practice results from ranked play. Keep the existing design if the proposal adds accidental restarts or obscures the hoop.

No structural redesign approved. No release, campaign, score submission, ad activation or external outreach performed.
