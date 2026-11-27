2026-11-13 — OpenCode — Issues #43, #42, #41: removed the categories summary statistic, enabled natural numeric filter sorting, and changed map tooltip/accessibility copy to “case(s) found”. Category filters remain available.
Verified: `git diff --check` passed. No preview was running on port 64010; visual behavior and application tests were not checked (tests not requested). No commit or remote writes.
2026-11-13 — OpenCode — #42 correction: sort all case filter options by matching case count ascending, using natural label order for ties; the marked numbers were counts, not article numbers. UI not exercised; tests not requested.
2026-11-13 — OpenCode — #42: reversed filter case-count sorting to highest first as requested; natural label order still breaks ties. No checks run for this small change.
2026-11-13 — OpenCode — #40: implemented resolved-comment filtering, explicit related-case selection/display, provision links, consolidated/reorderable documents, summary/analysis, contribution prompts, and pre-launch noindex. Added non-destructive schema migration 24 and rollout notes; preserved existing timeline data and concurrent #41–43 edits.
Verified public preview navigation for provision filtering (43 matching cases) and case-specific suggestions, noindex output, and case-page mobile width; editor module compiled through Vite. Admin persistence and migration remain unverified/unapplied; no production writes, deployment, commit, or application tests.
2026-11-13 — OpenCode — #40 visual iteration: moved the homepage contribution invitation out of the left text column into a centered, wider block beneath the hero content, with centered text and button. Inspected the running desktop preview and saved a screenshot; no tests run.
2026-11-13 — OpenCode — #40 design refinement: replaced the detached white invitation card with an integrated, centered contribution strip, a clear heading, supporting line, and full-size yellow CTA; stacks centrally on small screens. Inspected the desktop preview screenshot; no tests run.
2026-11-13 — OpenCode — #40 motion: added the contribution strip to the homepage’s existing staggered entry-rise animation, following the map link at 1.1s and respecting reduced-motion preferences. No tests run.
2026-11-13 — OpenCode — #40 spacing: increased the contribution strip’s top margin from 48px to 80px to give the main hero more breathing room. No checks run for this small CSS change.
2026-11-13 — OpenCode — Production migration sync: verified fresh full backup and isolated migration rehearsal, then applied migrations 9 and 22–24 and required comment hooks with a controlled PocketBase restart. Fixed callback-local validation error construction for PocketBase hook isolation; that source correction and deployment notes are uncommitted.
Verified live schema and migration ledger, installed file hashes, unchanged record/hidden-data/settings snapshots and integrity-checked before/after backups: 100 cases, 11 comments, three suggestions and six users preserved. Public relation query works; anonymous comments remain private; SMTP/invitation/admin hooks unchanged. Optional/obsolete setup migrations not replayed; no application tests or frontend deployment.
2026-11-13 — OpenCode — #34: removed the internal Status/draft field from the shared Excel, CSV and JSON export data; existing filtered selection behavior is unchanged. Inspected export callers; tests not run (not requested).
2026-11-13 — OpenCode — Production alignment: confirmed successful Pages deployment of 80815ec and live homepage motion/80px spacing/noindex/map, updated case sections and working provision filters. Production-configured `bun run build`, focused hook ESLint, and `git diff --check` passed; formatted the deployment README.
`bun run check` failed with 32 errors in the committed frontend; `bun run lint` failed on repository-wide formatting (46 files before scoped README formatting). No application tests or editorial mutations. Remaining hook/source notes are not committed or pushed; production backend already matches the hook fix.
2026-11-13 — OpenCode — Source cleanup committed/pushed as efed206 with explicit approval; Pages run 43449308771 succeeded, matching the already deployed backend hook. Focused Prettier/ESLint and diff checks passed; application tests and production admin-write exercises were not run.
GitHub reported a critical runtime MapLibre GL XSS advisory (Dependabot #72, installed 5.24.0; first patched release 6.4.1). The separate major-version dependency upgrade was not included in this scoped hook/docs cleanup; repository-wide type/lint failures also remain disclosed.
2026-11-14 — OpenCode — Updated MapLibre GL from 5.24.0 to the registry/GitHub-confirmed stable 6.18.0, migrated its ESM import and Vite module-worker URL, and added a graceful map-initialization fallback for unsupported WebGL2 environments. Lockfile changes are confined to MapLibre and its dependencies.
Verified production-configured build and bundled-worker preview: country pins render, zoom works, attribution displays, and clicking Germany opens 32 matching cases. No production records changed; no application tests, commit, push, or deployment performed for this upgrade.
2026-11-14 — OpenCode — Read-only dependency review: `bun outdated`, live Dependabot alerts, and `bun audit --json` confirm remaining advisories in Tiptap/ProseMirror, Svelte/SvelteKit, Vite and build dependencies. Prioritized compatible security updates; MapLibre 6.18.0 has no advisory entry in this audit. No further dependency changes or application tests performed.
2026-11-14 — OpenCode — Prepared the approved MapLibre commit/push after focused Prettier, ESLint and diff checks passed. Removed the obsolete npm lockfile (already missing current dependencies and still recording MapLibre 5); repository commands and production CI use Bun's lockfile. Other recommended library upgrades remain unapplied; no application tests run.
2026-11-14 — OpenCode — Committed/pushed the MapLibre upgrade as 95a214e; Pages run 43618927196 succeeded. Live case-browser map loads the new same-origin bundled worker, with a nonzero canvas and no map initialization error. Production records untouched; no application tests run.

2026-11-27 — OpenCode · Tracker #49: Preserved natural numeric order in the provisions filter; confirmed Articles 1–10 in sequence on localhost and captured the expanded filter.

2026-11-27 — OpenCode · Tracker #49: Added the verified localhost screenshot to docs/screenshots for the issue-closing commit.

2026-11-27 — OpenCode · Tracker #48: Exposed the existing case status in the editor, added a pending-only title badge and moved Browse cases beside desktop search. Captured localhost with an illustrative record; no database writes or application tests.

2026-11-27 — OpenCode · Tracker #47: Added per-file removal and undo before saving, using named PocketBase file removals. Captured the local editor with sample files; no backend deletion exercised.

2026-11-27 — OpenCode · Tracker #46: Saved the selected sort with the case workspace. Captured localhost after opening a case and returning; Title A–Z and the first result were unchanged.

2026-11-27 — OpenCode · Tracker #45: Prepared an uncommitted name-first related-case picker and posted search/selection screenshots with illustrative records for feedback. Issue left open.

2026-11-27 — OpenCode · Tracker #44: Matched case-detail and overview counter typography; captured all three reported areas on localhost, including the original Austrian case.

2026-11-27 — OpenCode · Tracker #43: Removed category controls, search/filter state, labels and export columns without deleting historical data. Captured the case overview and editor on localhost.

2026-11-27 — OpenCode · Tracker #45: Included both review screenshots with the related-case picker for commit; referenced the issue without automatic closure so collaborators can decide.
