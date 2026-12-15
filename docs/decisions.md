# Decisions

Every decision someone could question later: a library, database, architecture,
hosting, data format, or an approach tried and rejected. Newest first.
Never edit an old entry: add a new one that supersedes it and say so.

<!--
## YYYY-MM-DD — <the decision, one line>
Why: <the reason, with the number or evidence that settled it>
Rejected: <alternatives and why not>
Revisit when: <the condition that would change it>
-->

## 2026-12-15 — PRD priorities stay as in the MoSCoW entry; answers 3 and 4 are aligned to the PRD (supersedes the entry directly below)
Why: The developer meant the opposite direction: the PRD is the reference and the earlier answers 3 and 4 are adjusted to it, not the PRD to the answers. So Mini App is Should again, bot and tenant cabinet are Could again. Everything stays in scope; the build order is Must first, then Should, then Could.
Rejected: Keeping the Mini App as Must (that changed the PRD to fit the answers).
Revisit when: The Must items are done early, or the customer answers OPEN_QUESTIONS #6 and #8.

## 2026-12-15 — Build order: site, admin panel and Telegram Mini App are Must (superseded by the entry above)
Why: The developer clarified answers 3 and 4: every module stays in scope, but the site, admin panel and Telegram Mini App come first and the rest only if time remains. So the Mini App moves from Should to Must; the bot and tenant cabinet move from Could to Should.
Rejected: Keeping the Mini App as Should (contradicts the developer's priority); dropping the bot and cabinet (the developer wants them if time remains).
Revisit when: The Must items are done, or research shows the Mini App needs more time than planned.

## 2026-12-15 — Light mode only on customer request (extends the design direction entry below)
Why: The developer decided to ship only the dark theme (B) and add a light mode if the customer asks. Fewer design variants to build and test in 1–2 weeks.
Rejected: Building both themes now (double the design and contrast testing).
Revisit when: The customer asks for a light mode (OPEN_QUESTIONS #12).

## 2026-12-15 — Design direction B "Night premium" (dark, warm gold accent)
Why: The developer chose B because they believe most people prefer a dark theme over a white background. This is an opinion, not measured data. B also suits the drone/night video the customer wants and the "premium" tone.
Rejected: A "White marble" (light, safest for readability and print) and C "Warm neutral" (softer, less premium feel). Neither was chosen by the developer.
Revisit when: Phase 2 research shows the referenced mall site and competitors, or a contrast/Lighthouse check fails (gold on dark must keep WCAG AA contrast); consider adding a light-mode toggle.

## 2026-12-15 — Scope prioritised with MoSCoW; marketplace excluded from the MVP
Why: The developer asked for "everything" but also said "the rest if time remains"; the assignment lasts 1–2 weeks. The customer's TZ also says a full marketplace is not part of the MVP. Must = site, map, catalog, promotions, admin panel; Should = Telegram Mini App, 2 languages, roles; Could = bot, tenant cabinet, analytics, CSV import.
Rejected: Building every module at once (risks an unfinished product); dropping the Mini App (the developer named it as a priority).
Revisit when: The Must items are done early, or the customer answers OPEN_QUESTIONS #6 and #8.

## 2026-12-15 — Design variants requested during Phase 1 (developer override)
Why: AGENTS.md says no design/code before Phase 3, but the developer explicitly asked for 3 design variants now. The developer's instruction takes precedence. Variants are only visual directions, with an invented mall name; no application code is written.
Rejected: Postponing the variants to Phase 3 (the developer wants to see directions early to guide the research).
Revisit when: Phase 2 research of the referenced site (Tashkent City Mall) is done; the chosen direction is then confirmed.
