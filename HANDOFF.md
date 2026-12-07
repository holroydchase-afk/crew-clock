# Handoff: Crew Clock (CRW)
<!-- status
stage: building
goal: portfolio
milestone: CRW-M2
now: TS-4 (issue #36 PR 4, M0.6) built on claude/project-thread-4p3a4i, not committed: the 5 repo-owned scripts are .mts in strict TypeScript, .node-version pins Node, studio scripts vendored (the unit-test phase merged in #68); qa-tdd 3x, architect and privacy-security review next, then PR
next: after merge TS4-13 (Pages run, live VERSION) and TS4-14 (language bar, close #36); then metrics and beta scorecard (portfolio review item 3)
waiting_on_chase:
  - Supabase project, SETUP steps 1.1 to 1.4 (unblocks M2.1)
blockers: []
-->

_Read this before starting work. Update it in the same commit whenever you make progress. It is the single source of truth for where things stand._

Updated: 2026-11-26 (TS-4 built: repo scripts in strict TypeScript, M0.6)

## What it is

A GPS clock-in and clock-out phone app for a small construction crew in rural West Virginia. Low-tech crew, cheap phones, weak signal. Beta is one team of 5 for two weeks,
then all 10 if the beta gate passes. Budget is $0, so everything runs on free tiers. It is also
a portfolio piece: a public demo on sample data at chaseholroyd.com/crew-clock/.

Plan and milestone IDs: [PLAN.md](PLAN.md). Hard rules: [CLAUDE.md](CLAUDE.md). Privacy
contract: [docs/PRIVACY.md](docs/PRIVACY.md).

## Done

- `M0.6.2`-`M0.6.4` TS-4 (2026-11-26, issue #36 PR 4, spec `docs/product/SPEC-TS-4.md`, built by
  engineer against qa-tdd's `tests/ts4.test.ts`; on the branch, not reviewed or merged yet).
  `git mv` of `scripts/build-site`, `scripts/build-ts`, `tests/sql/runner.test`,
  `evals/geofence/model` and `evals/geofence/run` from `.mjs` to `.mts`, JSDoc turned into inline
  types (erasable syntax only, 0 explicit `any`, no suppressions); tsconfig `include` names them and
  sets `allowImportingTsExtensions` (run.mts imports `./model.mts`). package.json `build`, `test:sql`
  and `eval:geofence`, `pages.yml` and `ci.yml` call the `.mts` files. `.node-version` (22.23.5)
  is read by setup-node `node-version-file` in ci, pages and agents-check, and by Cloudflare (SETUP
  step 5). ci.yml adds `deno check scripts/new-company.ts`. `.gitattributes` marks the 24
  studio-synced `scripts/*.mjs` linguist-vendored. Tests: path strings only (9 unit tests and 13
  e2e usage comments), plus ts3's two allowed edits (TS3-1 admits later ts<N> guards, TS3-9 runs
  whichever build-site main's archive has). Living docs and the generated `docs/evals/geofence.md`
  name the `.mts` files. Demo and crew dist byte-identical to main (VERSION `v3-b95449e9fb`),
  `js/*.js` unchanged. Left on purpose (QA-R1): `sw.js:2`'s comment still names the old
  build-site, since editing sw.js moves VERSION; fix it in the next PR that changes sw.js.
  ci.yml's test job checks out with `fetch-depth: 0`, so TS4-6 can compare against main's
  build-site from git history (also fixes TS-3 QA-R2's stale-pin fallback).
  Review fixes: PS-R1 (privacy-security, P2) build-site's filter now drops `.ts`, `.mts`, `.cts`
  and `.d.mts` sources from dist (`/\.[cm]?ts$/`), demo dist still byte-identical. Architect notes,
  open: ARCH-R2 when doing SETUP step 5, check Cloudflare does not run `npm install` before the build
  (the build needs no packages; set the skip-install variable if its log shows an install); ARCH-R4
  Node 22 reaches end of life on 2027-04-30, so bump `.node-version` to the next LTS before then and
  rerun all suites; ARCH-R1 agents-check.yml is studio-synced and now reads `.node-version`, so it
  drifts from studio-agents until upstream takes the change (INTAKE draft saved for studio-agents).
- `M0.5.2`-`M0.5.4` TS-3 (2026-11-26, issue #36 PR 3, spec `docs/product/SPEC-TS-3.md`, built by
  engineer against qa-tdd's `tests/ts3.test.ts`, merged in #68). The 29 unit tests
  are renamed with `git mv` to `tests/*.test.ts`, and qa-tdd's `ts3` test last: ESM `import` from
  `node:*`, `import.meta.dirname`/`filename`, and `createRequire` only to load the emitted `js/*.js`,
  each typed `as typeof import('../js/NAME.js')`. JSDoc types became inline TypeScript; every assert
  kept, no skip, only or todo, no suppression comments, 0 real explicit `any` (TS3-6's scan counts 1,
  the words "guard: any test" in a ts3 title). `npm test` is `node --test tests/*.test.ts` (Node's own
  type stripping, no build step for tests) and package.json pins `engines.node` `>=22.18`. tsconfig
  keeps `allowJs`/`checkJs` for the JS e2e. Stale `.test.js` names fixed in scripts, tests and fixture
  comments, `tests/sql/runner.test.mjs`, CLAUDE.md, README, PRIVACY, DESIGN, NOTES claims,
  CRW-RESTYLE and `.gitleaksignore`. ARCH-R3 (left on purpose): `css/app.css:2`'s comment still says
  `tests/theme.test.js`, because changing a shipped file moves the demo VERSION hash that TS3-9 pins;
  follow-up: fix that comment in the next PR that changes `css/app.css` anyway. ARCH-R1:
  `studio-checks.json` `agents.verify` is now `npm ci --ignore-scripts && npm test` (runs stays 3),
  since agents-check reruns it with no `npm ci` before it. Tests: `npm test` 295 of 295
  (282 pinned plus 13 TS3), `npm run typecheck` 0 errors. Not yet: qa-tdd 3x, architect review, PR,
  TS3-12 language bar after merge.
- TS-2 review fixes (2026-11-26, `tests/ts2-review.test.js`, each test-first by qa-tdd): ARCH-R1
  `scripts/build-ts.mjs` fails on any esbuild warning (printed as file:line:col, nothing written,
  exit 1); PS-R3 the root install is `npm ci --ignore-scripts` in CI, README and CLAUDE.md (esbuild
  still builds without its install script); PS-R1 PRIVACY's map-tiles row cites `sw.js:36-37,51-56`;
  PS-R2 the outbox row cites `js/app.ts:179-199,212-233`. ARCH-R2/R3 guards already green.
- `M0.4.2`-`M0.4.5` TS-2 (2026-11-25, issue #36 PR 2, spec `docs/product/SPEC-TS-2.md`, built, not
  committed or reviewed yet). The 14 hand-written `js/*.js` are now `js/*.ts` (renamed with `git mv`),
  JSDoc types turned into inline TypeScript (no `@ts-ignore`, 9 `any`, the same as the JSDoc on main).
  `npm run build` (`scripts/build-ts.mjs`, esbuild 0.28.2 pinned exact, devDependency) strips the types
  file by file (loader ts, es2022, no bundle or minify) into `js/*.js`, each with a "Generated from
  js/NAME.ts" banner; they are committed, marked `linguist-generated`, and CI runs
  `npm run build && git diff --exit-code -- js/` before the sync-shared step. CI now runs `npm ci`
  before `npm test`. tsconfig checks `js/*.ts` with `erasableSyntaxOnly`. The five modules the tests
  `require` (geo, report, chain, risk, ai) end in type-only `export declare` lines so `require()` and
  `globals.d.ts` keep their types; esbuild erases them, so the emitted files stay classic scripts
  (TS2-6). Emitted code is the same as main apart from whitespace and comments (checked with
  esbuild minifyWhitespace), except geo and report now fall back to `globalThis` instead of top-level
  `this` (esbuild turns `this` into `void 0` in a file with exports; see Decisions to review).
  Emitted total 173,361 bytes (budget 221,763). `build-site` no longer copies `.ts` into `dist/`.
  `tests/location.test.js` and `tests/demo.test.js` PS-M110-1 read `js/app.ts`, `js/geo.ts` and
  `js/messenger.ts` (source-text checks). CLAUDE.md, README, PLAN (M0.4), DESIGN, PRIVACY and
  AGENT-NOTES cite `js/*.ts`; three PRIVACY citations that had drifted were re-pointed. Tests:
  `tests/ts2.test.js` 23 of 23, `npm test`, `npm run typecheck`. Not yet: qa-tdd 3x, architect and
  privacy-security review, TS2-14 phone check and TS2-15 language bar after the deploy.
- `M1.18.2`-`M1.18.3` Studio demo bar (2026-11-25, intake #38, spec `docs/product/SPEC-DEMO-BAR.md`,
  built, not committed or reviewed yet). The old `.demo-banner` (its label, actions, "Reset sample
  data", the `confirm()` and their CSS) is gone. Every demo screen now opens with a 48px
  `section[aria-label="Demo"]` in the page flow: "← Portfolio" (to https://chaseholroyd.com/), a
  divider, then one "Demo details" toggle (`aria-expanded`, `aria-controls="demo-drawer"`) holding an
  ink-outline "Demo" badge, the muted summary ("Sample data", from 600px "Sample data · changes stay
  in this browser", hidden below 390px) and "Details" with a chevron (still under reduced motion). The
  toggle pushes down a drawer with the spec's copy and, in order, the No signal switch (same
  `data-action="demo-offline"`, `role="switch"`, demo build only), Reset demo (asks inline: "Put the
  sample data back? Your changes will be lost." Reset / Keep, focus on Keep) and "← More of Chase's
  work". Esc closes it and refocuses the toggle. Open state, the Reset question and focus survive an
  `#app` redraw (state in `demoBar` in `js/app.js`). Reset sets sessionStorage `crewclock.restored`;
  the next load removes it and opens the drawer once with "Sample data restored." The private banner
  sits right under the bar; the crew app gets no bar. Hint step 7: the dot sits on the toggle (in the
  chevron's place) while the drawer is closed, then on the switch; opening does not finish the step.
  Bar tokens `--demo-bg/fg/muted/line` read `--surface/--ink/--muted/--line`. The toggle's class is
  `.demo-bar-toggle`: `.demo-toggle` is already the "Pretend I'm at the job" label on worker Home
  (UX-R11 counts anything matching it as that checkbox). README step 2 and the
  Demo bar sentence, PRIVACY S4 evidence, SPEC-DEMO-HINTS I11/I12 and step 7, PLAN M1.18 updated.
  Old comments naming "Reset sample data" in `js/store.js`, `js/demo-backend.js`, `js/messenger.js`
  now say "Reset demo". Review fixes (2026-11-25, each test-first by qa-tdd): UX-R1 "← Portfolio" at
  every width (no "← Back", no `.demo-back-short`), summary hidden below 390px; UX-R2 the drawer copy,
  the No signal knob and the link's arrow share one left edge; UX-R3 from 592px the bar's and the
  drawer's content keep to the app column (centred, Details near the summary), background still edge
  to edge; UX-R4/R5 + PS-R1 the shorter drawer copy (Decisions to review), PRIVACY S4 updated;
  QA-R1 the long summary is no longer cut off at 600px (the bar's link and toggle step in by 12px
  from 600px); QA-R2 the spec's Design answers match; QA-R3 PRIVACY S4 says "Sample data" is hidden
  below 390px. Checked in light and dark at 390 and 1280. Tests: `npm test` and `npm run typecheck`
  green; `tests/e2e-demobar.js` all pass. Not yet: README screenshots retaken, ux-reviewer before/after shots (DEMOBAR-15), live check
  (DEMOBAR-16).
- `M0.3.2` LIC-1 license audit (2026-11-24, spec `docs/product/SPEC-LIC-1.md`). New
  `THIRD_PARTY_NOTICES.md` (9 sections: the 7 packages bundled in `js/vendor/crew-mls.js`, incl.
  nested @noble/hashes 2.0.1, plus Leaflet 1.9.4 and Atkinson Hyperlegible Next; copyright lines
  verbatim from each LICENSE), `vendor/leaflet/LICENSE` (from leaflet@1.9.4), README License link,
  `"license": "MIT"` in both package.json files and lockfile roots, build-site copies the notices.
  `messenger/src/mls.js` was checked and is not copied from Hearth: written 2026-10-22 in plain JS,
  while Hearth's messenger is TypeScript in `packages/messenger`, and code search finds none of
  mls.js's helpers in hearth; it now says so in lines 1-2 (bundle unchanged, LIC1-11 exit 0).
  Tests: `tests/license.test.js` (qa-tdd red first). Still to do: qa-tdd 3x, privacy-security, PR.
  PS-R1: the notices now end with the full MIT permission text (applies to every MIT section),
  and the Pages build copies `LICENSE` so the notices' link resolves; PS-R2 spec wording fixed.

- `M2.0.1`-`M2.0.3` Supabase pre-connect grants (2026-11-23, intake #35, spec
  `docs/product/SPEC-SUPABASE-GRANTS.md`). New migration `20261123000000_revoke_defaults.sql`
  revokes everything on public tables, sequences and (non-extension) functions from `anon` and
  `authenticated` (functions from PUBLIC too), grants back exactly the app's list (23 table, 16
  column grants, the chat id sequence, `shifts`, `crew_consent_status`, `erase_crew_data`), and
  alters default privileges so later objects start closed (functions lose PUBLIC execute
  globally, so a new function in any schema needs its own grant). `service_role` and
  `supabase_auth_admin` keep theirs. The SQL stub now grants like hosted Supabase (tables,
  sequences, functions: QA-R1). SQL tests renamed `10_rls_test.sql` .. `60_m19_test.sql` plus
  `70_grants_test.sql`; `tests/sql/run.sh` globs migrations then `tests/sql/[0-9]*_test.sql` in
  `LC_ALL=C` order, takes `--list` and `--skip <file>`, uses `PGHOST` when set; CI's SQL step runs
  `npm run test:sql` (= run.sh, then `tests/sql/runner.test.mjs`). `m19.test.js`'s run-in-CI check
  now asks `run.sh --list` (QA-R2). Schedules moved to `supabase/manual/schedules.sql` (SETUP 1.2
  and 6, digest header QA-R5, NOTES Accounts, PRIVACY S6, architecture map). Tests:
  `tests/grants.test.js`, `tests/sql/70_grants_test.sql`, `tests/sql/runner.test.mjs` (qa-tdd red
  first). Still to do: privacy-security (M2.0.4, GRANT-14), qa-tdd 3x, the PR, and GRANT-15 on the
  real project after M2.1. Note: `.gitleaksignore` fingerprints keep the old path
  `tests/sql/retention_test.sql` (they pin a past commit, so the rename does not change them).

- Studio standard (2026-11-23, intakes #39, #40 and #46). Re-synced the studio agents
  (`qa-tdd`, `staff-pm`, `ux-reviewer`) and `.claude/design-rules.md`; synced
  `scripts/check-findings.mjs`, `scripts/ux-rules.mjs` and the other studio tools into `scripts/`
  (with `docs/references/ux/`), leaving this repo's existing scripts as they were. `agents-check.yml`
  takes the template's stricter skip rule. New `docs/product/NOTES.md` (decisions `CRW-DEC-n`,
  lessons, accounts, marketing claims register) and `docs/architecture/README.md` (the data map,
  with PRIVACY as the contract), both linked from CLAUDE.md's "Read first". CLAUDE.md gets the #46
  self-check paragraph after the Studio standard line; hard rules unchanged. PLAN `M0.2`. Tests:
  `tests/studio-standard.test.js` (SS-1..SS-15, qa-tdd red first). Docs and CI only; no demo change.
- `M1.17` design doc and post-mortem (2026-11-22, second item of the portfolio review; M1.16
  merged as #41 on Chase's "merge"). `docs/DESIGN.md`: constraints, goals and non-goals, a component
  diagram, the life of one punch step by step, eight decisions with the option rejected and the cost
  accepted, a threat model with a "what does not stop it" column, failure handling, and what has not
  been proven. `docs/postmortems/2026-10-28-stale-service-worker.md`: a blameless write-up of the
  stale demo incident (root cause, why tests missed it, the fix in `1122130`, the guard in
  `tests/e2e-update.js`, follow-ups). Every claim cites a file; what the record doesn't say is marked
  "not recorded" (how many phones, when it was noticed, when the fix went live). Docs only, no code
  changed. Writing it turned up two things, both in Exact next step: the crew build can still be
  pointed at the Sheets backend, and `tests/e2e-update.js` still waits fixed times.

- AI-SHELF (2026-11-23, Chase shelved on-phone AI; reversible). `config.js` `onPhoneAi: false`;
  `scripts/build-site.mjs` forces it false in both builds (no env var turns it on).
  `AI.modelTier(config, nav)` is 0 unless `onPhoneAi === true`; `AI.labelPhoto` / `AI.writeSummary`
  reject before any import when it is off. `js/app.js` gates the summary button and photo labels on
  `AI.modelTier(cfg)`. Tier 0 (dark/blurry photo check, plain summary) unchanged. README, PRIVACY
  (Hugging Face: none) and PLAN "Not now" updated. Tests: `tests/aishelf.test.js` (qa-tdd red first).
  No demo change (the demo never offered AI).
- SHEETS-SHELF (2026-11-23, Chase, docs only): the Google Sheets nightly export is shelved; the
  Week view CSV covers it. PLAN M2.3 is photos and alerts only, "Not now" lists it, SETUP step 7
  says skip, Blockers 3 no longer asks for a Sheet, README marks it shelved. No code removed;
  push text and Sheets never carried coordinates, so no privacy change.
- TS-1 (2026-11-23, issue #36 PR 1): `npm run typecheck` runs `tsc` (TypeScript 7.0.2, exact pin,
  plus `@types/node`, both devDependencies) over the plain JS with JSDoc types; still no build step.
  `tsconfig.json` is strict over `js/*.js` and the unit tests; `tsconfig.e2e.json` (strict off) covers
  the Playwright files. Shared types and globals in `js/globals.d.ts`, `tests/sandbox.d.ts`,
  `tests/e2e.d.ts`. Errors 2690 before (js about 1150, tests about 1540), 0 after; no `@ts-nocheck`,
  no `@ts-expect-error`. `any` only at boundaries (API result rows, Supabase REST, IndexedDB
  promises, Leaflet `on`, the model pipeline output). Fixes are JSDoc and casts only, no runtime change; shared files
  re-synced. CI installs dev tools (`npm ci`) and runs the type check.
  `.gitattributes` marks `vendor/` and `js/vendor/` vendored. Tests: `tests/typecheck.test.js` (qa-tdd red first).
  Review fixes: ARCH-1 root `package-lock.json`, CI `npm ci`, dependabot covers root npm; PS-SHELF-3
  ci.yml top-level `permissions: contents: read`; PS-SHELF-1/2 PRIVACY marks the Sheet export shelved
  and says leave `REPORT_TOKEN` unset. Reviewed by architect (ARCH-1..3) and privacy-security
  (PS-SHELF-1..3). Tests: `tests/typecheck.test.js`, `tests/shelf-docs.test.js` (qa-tdd red first).
  First CI run: tsc could not find the sandbox-only Playwright path in `tests/browser.js` (CI has no `/opt/node22`); the path is now a variable so tsc skips it. Runtime unchanged.
  Second CI run: the MLS bundle check failed because esbuild picked up the new root `tsconfig.json` (strict) and added "use strict" to `js/vendor/crew-mls.js`; `messenger` now builds with `--tsconfig-raw={}`, so the bundle is byte-identical to main.

- Wired to studio-agents (2026-11-22, issue #43). Re-synced `.claude/agents/` (adds
  `release-captain` and `story-keeper`, refreshes `qa-tdd`, `ux-reviewer`, `privacy-security`) and
  the `review-rounds` skill and design rules. New `scripts/agent-prompt.sh` (runs a studio agent as
  general-purpose in cloud threads), `log-agent-run.sh` (with `--as`), `check-agent-runs.sh` and
  `check-handoff-status.sh`. `.claude/settings.json` logs every Agent call to
  `.claude/agent-runs/<branch>.log`; `agents-check` now fails a code PR that skips qa-tdd and checks
  the Agents: line against that log, rerunning `npm test` 3x (`studio-checks.json` `agents.verify`).
  `handoff-check` warns if the status header above is missing. CLAUDE.md's Studio agents section is
  the studio template (opening line, agents from studio-agents, Studio standard), keeping the crew
  privacy-security rule. Crew facts for agents: `docs/eng/AGENT-NOTES.md`. Tests:
  `tests/studio-wiring.test.js` (AC1..AC8, qa-tdd red first). Docs and CI only; no demo change.

- `M1.16` geofence fairness eval (2026-11-18, first item of the portfolio review below). The
  product's headline claim, "a fair geofence", had unit tests but no measurement. `evals/geofence/`
  is a seeded, offline simulation (no real location data): five GPS conditions (open sky, tree cover,
  a hollow, an overconfident cheap phone, cell towers only), the app's three fence sizes, 20,000
  trials per row, and three policies: `strict` (inside the circle or not), `fair` (the shipped
  `Geo.fenceStatus`, imported, not copied) and `capped` (a candidate). `npm run eval:geofence`
  writes `docs/evals/geofence.md` and `.json`; `node evals/geofence/run.mjs --check` fails if they
  are stale. `tests/eval-geofence.test.js` (EVAL-1..7, qa-tdd red first) runs in `npm test` and
  gates the shipped rule: at 300 ft it wrongly flags at most 1% of on-site workers in open sky,
  tree cover and a hollow. Headline numbers at 300 ft: a strict fence wrongly flags 10.5% of on-site
  workers under tree cover and 28.1% in a hollow; the shipped rule 0.1% and 0.2%. The price, now on
  the record: in a hollow the shipped rule passes 77.0% of people standing 1.5 times the radius
  away as on site (strict 5.8%), and 93.2% at the 150 ft fence. Nobody a mile away passes. The rule
  itself is not changed (see Decisions to review). The error model is assumed, not field data; the
  beta's real fixes replace it and never go in this repo.

- Portfolio review (2026-11-18, Chase's ask): a three-seat review (recruiter, staff PM, engineering
  manager) with one ranked backlog of 16 items is in the project's doc "Crew Clock portfolio
  review". Top five: 1 the geofence eval (above), 2 a design doc and a post-mortem of the stale
  service worker, 3 metrics and a beta scorecard written before the beta, 4 cut scope and clean
  the public record (waits on Chase's shelve answer), 5 a reliability pass. Found while reviewing:
  the boss's "Verified" check does not catch a deleted punch (`Chain.verifyAll` flags a repeated or
  mislinked seq, not a missing one; the server's `gap` check does), no persistent-storage request
  for the outbox and key, and no Content-Security-Policy. The live demo was loaded at 390x844,
  844x390 and 1280x800 (service worker `v3-e03b581749`); the map tiles stay blocked in the sandbox.
  PLAN.md statuses for M0.1, M1.1, M1.5, M1.8, M1.12 and M1.13 corrected to done.

- Live demo check and fixes (2026-10-29, Chase: "fix it all"). The live demo at chaseholroyd.com
  was loaded from the sandbox for the first time (github.io and the map tiles stay blocked): it
  served main `bbbc883` (service worker `v3-e1ada9485d`, same files as a fresh `--demo` build) and
  every core flow worked at 390x844 and 1280x800. Four bugs, each with a failing test first
  (`tests/livecheck.test.js`, LIVE-1..4 in `tests/e2e-enhance.js`): LIVE-1 the phone's message box
  sat below the screen under the demo banner (the chat now takes what is left of the screen);
  LIVE-2 "so far today" under "Yesterday (sample day)" (now "so far"); LIVE-3 8.45 h showed 8.4 on
  Today and 8.5 on Week (one rounding rule, `AI.tenths`, and the summary adds up the rows' tenths);
  LIVE-4 the demo banner was 143 px tall on a phone (now about 72 px: 13px text, one row of
  controls, the link reads "chaseholroyd.com" under 560px). Report:
  project files `crew-clock/live-check-2026-10-29/report.md`.
  Portfolio / public presence: the demo banner is shorter on phones; chat, Today and Week fixes.
  Merged 2026-10-31 after #34, which fixed the same four bugs: #34's code was kept; #32's tests
  (`tests/livecheck.test.js`, LIVE-1..4 in `tests/e2e-enhance.js`) all pass on it, with two small
  additions so they do: `AI.tenths` (same rule as `Report.fmtHours`) and the sample yesterday's
  summary says "so far" while a visitor is on the clock (still never "so far today").

- `M1.9` crew sign-in and server hardening (2026-10-29, Chase's "go"). The five open findings from
  `docs/reviews/2026-10-23-privacy-security.md`, each red first (`tests/edge/m19.test.ts` 21 cases,
  `tests/sql/m19_test.sql` 9, `tests/m19.test.js` 9 wiring checks), now marked closed there. New
  runtime-neutral `_shared/guard.ts`; migration `20261029000000_crew_auth.sql`.
  F-03: `new-company.ts ... random ...` makes an 8-character code (no 0/O/1/I) and refuses one under
  8; the old real code is gone from the whole repo, the review included (test matches it by hash).
  pin-login counts every try before checking the PIN: 20 an hour per IP and 40 per company
  (`public.rate_limit`, service role only, per-key advisory lock, keyed by an HMAC of the IP or company
  made with the new `RATE_HMAC_KEY` secret, rows kept a day by `apply_retention`); then the lock; a
  wrong PIN goes through `public.pin_fail` (one row-locked update): 5 lock 15 minutes, the third lock in
  24 h sets `pin_blocked` until the boss sets a new PIN (`PIN_RESET`), and the boss gets a push on every
  lockout (name only). crew-list allows 30 lists per IP per hour. The IP is `cf-connecting-ip`, else the
  last `x-forwarded-for` hop (a client controls the first); no IP means no per-IP limit.
  F-06: `corsFor` makes a function fail at start on a missing, `*` or http `APP_ORIGIN`. F-12:
  photo-upload refuses another person's or company's punch and one that already has its picture, and
  the key is now `org/day/uploader/punch.jpg`; sync keeps a punch's `photo_key` only when it is the
  caller's own key for that punch, so a leaked id can't get someone else's picture onto it.
  F-13: report token compared in constant time, under 32 characters counts as not set up, payload
  whitelisted to shift and name fields. F-15: CI `secrets` job runs gitleaks v8.28.0 over the whole
  history. Its first CI run found 5 hits, all made-up MLS key package labels in
  `tests/sql/retention_test.sql` (`kp-test-...`), checked by hand and listed by exact fingerprint in
  `.gitleaksignore` (a test fails if an entry points outside `tests/`). No real secret in the history.
  Open flake seen on this PR's first CI run (not this change): `tests/e2e-update.js` "after a
  redeploy, reopening the demo shows the new build" got 'old' once; it waits fixed 2 s / 1 s for the
  new service worker, too short on a slow runner. Green on the next run and 3x locally. Fix: wait for
  the new worker to activate instead of a fixed sleep (failing test first).
  PRIVACY: two new retention rows (rate hits, lock fields), S2 and S3 updated.
  privacy-security on the first build: 2 P1 (spoofable first `x-forwarded-for` entry; parallel
  guesses sharing one strike) and 4 P2 (one shared bucket with no IP; photo key before sync; HMAC key
  was the service-role key; the old code still in the review and a test); all fixed red first
  (PS-M19-1..6). Concurrency is proved by the row and advisory locks in the SQL (tested), not by a
  parallel load test. Check the real IP headers once at M2.1 (one request, read what arrives).
  Round 2: all six closed, 3 new P2: PS-M19-7 a right guess in the same burst as a locking one now
  signs in only through `public.pin_ok` (re-checks the lock); PS-M19-8 the boss gets one push an hour
  when the company cap pauses sign-ins; PS-M19-9 the old code stays in public git history and its hash
  in the test only detects it, so that code must never be used as a live one (S2).

- Week table at 360px (2026-10-31, found while testing Chase's "test and merge all"). UX-R29 went
  red on main on a Saturday: the sample week then has six days and totals like "49.1+", and the
  table was 321px in a 320px box, so it scrolled. The phone table's outer cell padding is 6px
  instead of 8 (now 317px). The existing UX-R29 test was the red test; it is green 3x at 360 and 390.
  Portfolio / public presence: the demo's Week table is 4px narrower on phones.
  CI's test job then failed before any test ran: GitHub's ubuntu-latest became Ubuntu 26.04 and
  Playwright 1.56.1 refuses to install Chromium there ("does not support chromium on
  ubuntu26.04-x64"). The test job is pinned to `ubuntu-24.04` (Decisions to review).

- Portfolio showcase review (2026-10-29, Product Studio INTAKE "get Crew Clock onto
  chaseholroyd.com"). The demo already existed at chaseholroyd.com/crew-clock/ with the link back
  to chaseholroyd.com on every screen (SEP-4), the sample-data label (SEP-3) and no backend calls
  (SEP-2); privacy-security re-checked all three on the new build: no findings. ux-reviewer ran
  showcase mode at 360, 390 and 1280 px, light and dark, for 4 rounds until nothing at P2 or above
  was left; every fix had a red test first (qa-tdd) in `tests/e2e-demo-chat.js`, `e2e-showcase.js`,
  `e2e-enhance.js`, `e2e-polish.js` and `enhance.test.js`. UX-R40 the chat message box fits on
  screen under the banner; R41/R48 own-bubble contrast in dark and light; R47/R52 the chat Back
  button has a name and is 48x48; R42 one hours format `Report.fmtHours` (shared, synced) so Today
  and Week agree (8.5, not 8.4 vs 8.5); R43/R49 on phones the banner is one 69px row and the first
  person row on boss Today is above the tab bar at 360x740 (Try tampering inside the verify card,
  Day/Week on the title row, the summary and hint below the list under 420px); R44 one sample
  punch (Cody M.) is seeded "Sent at 7:58 AM (no signal)" so the README's late-sync claim is
  visible; R45 48px header and Day/Week buttons; R46/R50/R51 the summary says "Not in yet" during
  the day and "Didn't clock in" after it, drops "so far today" on the sample yesterday, and totals
  match the Week cell; R53 README says **Reset** as the phone does and its 3 screenshots are
  retaken; R54 turning the phone keeps focus and scroll on boss Today. (CI: the R54 case first
  focused the button before the day finished loading, and the later redraw moved focus; it now
  waits for the Verified line, as UX-R31b's tests do. Its assertions are unchanged.)
  UI score (ux-reviewer): 6/10 before round 1, 8.5/10 after round 4. Next gap below P2: a phone
  held sideways (740x360) shows about one Today row under the banner and header.
  Portfolio / public presence: the demo's phone banner, boss Today layout, chat screen and the
  README screenshots changed. INTAKE sent to Product Studio with the demo URL, a 390px phone
  screenshot and 3 lines of page copy.

- Known-bug fixes (2026-10-29, Chase's "yes" after the bug list). UX-R36: before the first team list
  arrives, the foreman's "Which teammate?" screen shows "Loading the crew…" instead of a "Clock in"
  for everyone; after 4 s with no list (no signal) it shows the buttons from the crew list anyway, so
  a clock-in is never blocked. Red first in `tests/e2e-harden.js` (UX-R36, UX-R36b). That was also
  the UX-4 flake's likely cause (rows redrawn while measured); UX-4 now waits for the real buttons,
  assertions unchanged. The flake never reproduced here (55 runs, 30 of them 6 at a time), so the
  fix is by reading. esbuild 0.24 to 0.28 in `messenger/` (Dependabot #17, CI red): 0.28 refuses to
  lower ts-mls's default-value destructuring for Safari 14.0, so the chat bundle's target is now
  `safari14.1` and `js/vendor/crew-mls.js` is rebuilt. Asked Dependabot to rebase #10 and #13 so the
  fixed handoff check runs on them. Also found: `tests/e2e.js` failed whenever it ran before 9 AM
  (the sample day becomes yesterday's and says "Not in", not "Not in yet"), so CI went red
  overnight; it now runs on a 1:30 PM page clock like e2e-harden (red at 03:55Z before, green after).

- `M1.14` Demo verify (2026-10-28, release plan phase 6). The README matches tonight's demo
  (positioning: a 6-step walkthrough, the tamper check, "No signal" and the week view). Its three
  screenshots are recaptured from a local `--demo` build at 390x844@2x, light mode. Local load of
  the demo build: first screen in 320 ms, about 253 KB sent, 768 KB for the whole build. The live
  demo at chaseholroyd.com is **untested** from here because the build sandbox blocks that domain
  (and the map tile hosts tile.openstreetmap.org and basemap.nationalmap.gov).
  Portfolio / public presence: the README screenshots and walkthrough changed.
- `M1.13` Enhancements for a recruiter's 90-second visit (2026-10-28, staff-pm's picks). qa-tdd
  wrote red tests first (`tests/enhance.test.js` 17 cases, `tests/e2e-enhance.js` 8 cases, added
  to `test:e2e`; showcase axe walk now covers Today verified/tampered, Week and "No signal" on);
  engineer made them green. Why each was picked: **ENH-1** shows engineering depth no other
  time-clock demo has, in 10 seconds; **ENH-2** proves the headline "works with no signal";
  **ENH-3** is business value: it replaces paper timesheets.
  ENH-1 visible tamper check: `Chain.verifyAll` (shared, synced) checks every punch's hash,
  signature and link in the boss's browser. The demo seed is now signed and chained at seed time
  with one in-browser P-256 key per sample worker (private half never stored, store key v7); a
  visitor's own punches are signed by `Device.sign` as before and the demo learns this phone's
  public key on sync. Boss Today shows "Verified: N of N punches signed and chained" (lock icon) or,
  in red, "Jake R.'s 6:33 AM clock-in was changed after it was sent." (the time the record now says) with a "Punch was changed
  after it left the phone" flag on the row. Demo only: "Try tampering" moves one stored punch on
  the day shown 30 min earlier; "Undo the change" (or Reset sample data) puts it back. No hashes,
  keys or coordinates on screen. The crew app shows no line (its team view has no public keys) and
  never the demo controls (tested). ENH-2: a "No signal" switch in the demo banner makes the demo
  server fail like no signal; the outbox holds the punch ("Saved on your phone…", "1 waiting to
  send…"), turning it off sends it, and boss Today says "Sent at 8:18 AM (no signal)" for a punch
  sent over 5 min after the tap. ENH-3: Today has Day | Week; Week shows hours per person Mon–Sun
  with day and week totals, last week / this week, and "Download CSV" (Name, Date, In, Out, Hours
  only; cells starting = + - @ get a leading '). The demo has earlier sample days (weekdays in the
  9 days before the sample day, `db.earlier`, returned only in the boss's team view).
  Test fixes on the way (no test weakened): CON-6 looked the demo store up under a hard-coded v6
  key; it now finds whatever version is there.
  Portfolio / public presence: boss Today and the demo banner changed (new verify line, tamper
  button, "No signal" switch, Week view).
  **Round 2 (privacy-security and ux-reviewer findings on M1.13)**, each red first in
  `tests/enhance.test.js` (+7), `tests/e2e-enhance.js` (+9) and `tests/e2e-polish.js` (UX-R27 x2):
  PS-M113-1 `Report.dropOldGps` (shared, synced) drops lat, lng, accuracy, address and distance
  from team punches older than 8 days, in `SupabaseApi.team()` and again in `loadTeam()` before
  `state.team` / `cc.team`; PRIVACY row now "up to 13 days of times, GPS only for the last 8".
  PS-M113-2 PRIVACY row for the weekly CSV. PS-M113-3 `csvCell` escapes = + - @ after leading
  spaces. UX-R28 the demo's team view says which day it seeded (`sampleDay`); before 9 AM a
  visitor's own punches are added to "Yesterday (sample day)" with a line saying so. UX-R29 week
  table under 420px: one-letter days (full name in the heading's `abbr`), 2px cells, 14px, names
  may wrap, "Name" visually hidden; fits at 360 and 390 both weeks. UX-R30 "Sent at … (no
  signal)" is its own line with a cloud-off icon. UX-R27 the whole time range is one no-wrap
  piece; the Today avatar is 34px under 420px and hidden under 380px so it fits. UX-R31 no
  late-sent label on a punch that failed the check; red line "Jake R.'s clock-in was changed to
  6:33 AM after their phone signed it." with "Show me" (scrolls to and focuses the row). UX-R32
  "Verified: all N punches match what the phones sent." / "1 punch matches what the phone sent.";
  "signed on the phone and chained" moved to the demo hint. UX-R33 Week counts open shifts so far
  as "6.6+" (`weekTotals(..., { now })`; the CSV still leaves them out) with "+ still on the
  clock". UX-R34 worker Home (demo, switch off): "Demo: turn on No signal above, then clock in."
  UX-R35 "1 of 1 shift was". Test copy updated to the new words (ENH-1a/b verify regexes; ENH-3a
  reads full day names from the heading's text, since a phone now shows one letter); no case
  weakened or skipped.

- `M1.12` Harden (release run 2026-10-28). qa-tdd wrote red tests first (`tests/harden2.test.js`,
  `tests/check-logs.test.js` CRW-R3..R5, `tests/edge/harden.test.ts`, `tests/sql/harden_test.sql`,
  `tests/e2e-harden2.js`); engineer made them green. PS-4: a worker turned off before their
  offline clock-out syncs keeps that punch, flagged `crew_inactive` for the boss (Edge `Repo.crewMember`
  sees turned-off crew of the same company; another company is still refused; the demo does the
  same and still refuses their sign-in). HRD-7: Today keeps a shift clocked in last night
  (`Report.shiftsForDay`, used by `bossDay()`). HRD-8: NaN, negative or text accuracy and NaN
  coordinates are "no GPS" (photo), never off site. HRD-11: a second clock-out within 12 h of the
  one that closed a shift (worker and foreman both, offline) is kept on that shift as
  `duplicateOuts` / SQL note "Duplicate clock-out", no extra hours; Today says "clocked out twice".
  HRD-14: migration `20261028000000_harden.sql` (checks: names <= 60, address <= 200, lat/lng in
  range, accuracy >= 0, punch time 2020..2100; `shifts()` pairs duplicates); sync drops an
  impossible fix (flag `bad_location`) instead of refusing, caps a phone time over now + 10 min
  (flag `future_time`), refuses over-long or off-the-map boss edits with words that name no value,
  and strips control characters from names; the forms have maxlength 60/200. HRD-13: a plain
  "Private mode: keep this tab open until it says Sent." banner when storage writes fail.
  PS-M111-1: the toast's words (a new PIN) leave the page 3.4 s after it shows. CRW-R3..R5: the
  log check bans the whole words lat, lng, coords, pin, punch, claims, phone, photo
  (`bannedWords` in `studio-checks.json`), covers `sw.js` and `config.js`, and Edge logs start with
  a fixed `function:step` tag (`http:serve`, `sync:alert` plus the upstream status). CI and
  `tests/sql/run.sh` now also run the retention and harden SQL.
  privacy-security fixes on the branch, failing tests first: PS-M112-1: a turned-off worker's own
  punches are kept only up to 15 min after `deactivated_at`; later ones, any foreman's punch for
  them, and anything else from a turned-off caller (teammate punches, consent, edits) are refused
  "Turned off", which the phone drops like other permission refusals; photo-url, digest and
  geocode refuse a turned-off caller (`requireActive`); demo the same. PS-M112-2: when sync drops
  a punch's GPS (bad reading or no consent) it stores no hash or signature, the device row keeps
  `dropped` instead of that hash, and the next punch stores no `prev_hash` to it (PRIVACY L3a).
  PS-M112-3: the harden migration cleans old out-of-range rows (drops bad GPS with its hash, pulls
  times into 2020..2100, cuts long names/addresses) and adds the checks validated.

- `M1.11` UI to 8/10 (release run 2026-10-28). ux-reviewer scored the demo 6.5/10 before (0 P0,
  7 P1, 10 P2: `UX-R1..R17`). qa-tdd wrote `tests/e2e-polish.js` (16 cases, red first), engineer
  fixed: sign-in leads with the pitch and a full-width "Travis K. · Clock in as a worker" button in
  the first screen, pitch beside the app on a laptop; one gutter (20px) and one column (560px)
  everywhere; boss tabs become a top row at >= 960px; map and Today share one status per shift
  (`bossDay()`), clocked-out dots are hollow with a "Clocked out" legend chip; inline form errors
  (role="alert", aria-invalid, focus) and toasts cleared on screen change; clock-out done is blue
  and says "You worked X h Y min"; "Switch" is "Sign out"; Refresh is a real button; foreman
  photo screen says "Clock out Jake R."; Today times never wrap and "Check:" says why; 44px job
  pins, 15px labels; placeholders that aren't sample data; quieter dark banner.
  Round 2 after ux-reviewer's after-score (7.5): UX-R18 New group rows (sign-in class renamed
  `.signin-pick`), UX-R19 Travis K. in the sample chat, UX-R20 "less than a minute", UX-R21 "so far
  today" summary counts open shifts, UX-R22 placeholders, UX-R23 one word "Messages", UX-R24 hours
  under the status chip, UX-R25 contrast measured (ok). Flakes fixed: RST-1 (a demo request in
  flight after "Reset sample data" wrote the old visit back; `DemoBackend.reset()` now stops later
  saves, RST-2 unit test) and the UX-R10 test's team-list race. The UX-4 flake and the
  pick-teammate "Clock in for everyone before the team list loads" gap: fixed 2026-10-29 (UX-R36).
  Portfolio / public presence: the demo's first screen and laptop layout changed.

- `M1.10` works for real (release run 2026-10-28, Chase's 7-phase plan). Chase's 11:20 PM phone
  screenshots were the old cached build (fixed by #22); on current main the map pins, Today line
  and legend were already right. Fixed what was still real, test-first (qa-tdd red, engineer,
  green): the demo Chat tab has a sample encrypted group "Smith kitchen crew" (Ray T., Sam W.,
  Jake R., 4 made-up messages, MLS like any other group; the demo store holds only ciphertext;
  `tests/e2e-demo-chat.js` CHAT-SEED-1..5); from 6 PM the sample day is finished, so nobody is "on
  the clock" at night (store key v6, `tests/demo.test.js` EVENING); iPhone Safari in the browser
  pads the boss tab bar clear of Safari 26's floating toolbar (`ios-safari-tab` on `<html>`,
  `tests/e2e-works.js` IOS-TABBAR-1..3; real iPhone not checked); empty states HRD-12/UX-12 (Jobs
  has an Add job button, Home with no jobs says ask the boss, Today with no punches says "Today",
  crew chat says the boss or foreman can start a group; EMPTY-1..4). PIN sign-in was already
  covered (`tests/e2e.js` with `demoPin`, `tests/e2e-supabase.js`); the demo signs in by tapping a name.
  Portfolio / public presence: the demo's Chat tab now shows a real-looking crew thread.

- Studio refresh (2026-10-28, Chase's ask): re-synced `.claude/agents/` from studio-agents (adds
  `architect`, updates `engineer`) and ran its `install-rules.sh`. The CLAUDE.md "Studio agents"
  section is now the studio template: the main session is Chase's chief of staff and sends each
  piece of work to the agent the table names, in order (staff-pm, qa-tdd red, engineer, qa-tdd 3x,
  then ux-reviewer / privacy-security / positioning). New `agents-check` PR workflow fails a PR
  without an `Agents:` line (or one that changes code without naming qa-tdd), and
  `scripts/check-agents.sh` (in `npm test` and CI) fails if the table and `.claude/agents/` drift.
  Also installed `scripts/check-logs.mjs` + `studio-checks.json` (roots `js`, `supabase/functions`).
- Log check (2026-10-28): `check-logs.mjs` now runs in `npm test` (so CI), proved by
  `tests/check-logs.test.js`. Fixed CRW-R1 (`_shared/http.ts` catch-all) and CRW-R2 (`sync` push
  failure): Edge Functions log only the error's name, never the whole error (its message could
  carry punch data, URLs or keys).

- Stale live demo (2026-10-28): Pages had deployed `b410caa` (PRs #18-#21) fine, but phones
  that had opened an older deploy kept showing it ("Dad", old pins, no sample day). The service
  worker filled its new cache through the browser's HTTP cache (GitHub Pages: max-age=600), so a
  new version could be saved with the old files inside it. Now install uses `cache: 'reload'`, the
  background refresh uses `cache: 'no-cache'`, and the app version hash includes `sw.js` itself.
  `tests/e2e-update.js` (red before, green after) builds two deploys and checks a phone on the old
  one is on the new one by the second reopen. Live page not checked from the sandbox.
  Main CI then failed once on RST-1 ("Reset sample data": Travis still on the clock after reset),
  which blocked that deploy. Reset deleted IndexedDB without waiting and reloaded, so an unsent
  punch in the outbox could survive and sync back; Store also held its connection open, which
  blocks a delete. Now reset waits for the deletes and Store closes on `versionchange`. The race
  did not reproduce locally (e2e-demo green 3x before and after), so this fix is by reading.
- The whole MVP: three-tap clock-in, offline queue, fair geofence with the phone's GPS error
  counted in the worker's favor, photo fallback, boss Map / Today / Jobs / Crew tabs, "Not in
  yet", "Wrong job? Fix it", foreman "clock in a teammate".
- v2 (PR #1): Supabase Postgres with row-level security, Edge Functions, signed hash-chained
  punches, Backblaze B2 photos, web push alerts, MLS encrypted crew chat, on-phone AI tiers,
  Google Sheets reports.
- Sign-in (PR #2): Supabase Auth sessions signed with asymmetric (ES256) keys. Phones keep a
  refresh token, never the PIN. Don't go back to shared-secret tokens.
- Hosting (PR #3): `scripts/build-site.mjs` builds `dist/`; the repo is public and GitHub Pages
  is deployed by Actions (first manual deploy succeeded 2026-10-23).
- CI runs unit, SQL / row-level security, Edge Function, MLS and browser tests on every PR.

Demo mode runs with nothing configured: `npm run serve`. In the demo you sign in by tapping a
name (no PIN); `demoPin: true` in `config.js` brings the PIN screen back. The demo boss is "Sam W.",
never "Dad" (Chase's ask, 2026-10-23). The real app always asks for the PIN.

- `M1.3` location read only at the tap, done when tests pass (branch `m1.3-location-at-tap`, stacked on M1.2): every
  GPS watch now belongs to one screen (`watchGps` in `js/app.js`, `signal` in `Geo.bestFix`) and
  stops at once when the worker backs out of "Finding you", taps "Take a picture instead", or the
  app goes to the background; the boss's "Use where I'm standing" stops when they leave the job form.
  Tests: `tests/location.test.js` (no location read outside the allowed places, none in `sw.js`),
  `tests/e2e-location.js` LOC-1 (zero reads on Home, teammate list, every boss screen, both sizes)
  and LOC-2 (red before the fix, green after), 4 `bestFix` unit tests. privacy-security: 0 P0,
  1 P1 (the job list's rough reading and the primer's reading didn't stop on leaving; both now go
  through `watchGps`, tested), P2s fixed (a stopped reading is thrown away, not used; the static
  test also scans `js/vendor`, `messenger/src` and pages, and catches any `geolocation` mention).
  The job list's sort and the primer are now rough watches (not one-shot reads), so the hardening
  GPS fake answers rough watches on its own as it did the one-shot reads; assertions unchanged.
- `M1.2` location consent (branch `m1.2-location-consent`, stacked on M1.1): table
  `location_consents` (insert-only, RLS own + boss) and `crew_consent_status()` (foreman/boss see
  latest action only); the sync function takes `kind: 'consent'` items (only your own); the app asks
  before Home and before the phone permission screen, reads no GPS without consent (foreman for a
  teammate too: picture instead), Home has "Stop using my location" / "Use my location for
  clock-ins", the boss's Crew tab says "No location consent", a new `CONSENT_VERSION` asks again.
  Demo seed v4: everyone agreed except Billy S. Tests: `tests/e2e-consent.js` (12 cases),
  `tests/sql/consent_test.sql` (CON-4), Edge `core.test.ts`. Done when passes: CON-1..CON-7 green;
  privacy-security (0 P0, 2 P1 + 4 P2, all fixed: server strips coordinates without a current agree,
  a refused record is forgotten, column-level insert grant) and ux-reviewer (CON-7 pass after the
  PRIVACY wording fix; Back buttons 48px, "Location is off" line 17px). PR #8 ready for review. Found on the way: the local
  `npm run test:sql` never failed on an error (fixed) and CI didn't run newer SQL files (fixed).
  Edge tests now run locally with `npx deno` (deno.land reachable again).
- `M1.1` demo separation (branch `m1.1-demo-separation`, stacked on PR #6 with PR #5 merged in):
  SEP-2..SEP-6 tests in `tests/e2e-demo.js` and `tests/demo.test.js`, red first, now green. The demo
  address search uses four made-up sample places instead of Nominatim; `DemoBackend.forgetCrewApp()`
  drops crew-app session keys and any session whose worker isn't in the demo seed (demo only);
  one banner on every demo screen (its link's tap area stays inside the banner, tested; "Sample data, made-up crew, saved only in this browser · Back to
  chaseholroyd.com"); the demo hides the on-phone AI buttons; `forgetCrewApp()` runs only when
  `backend: 'demo'`; job pins rounded
  to 3 decimals (demo store key now `cc.demo.db.v3`). Hardening tests updated for the merge (boss
  Sam W., tap-to-sign-in, new store key and pins); assertions unchanged.
  CI-only e2e-demo failures (2026-10-23 morning) were two real app races, both fixed test-first:
  the sign-in list redrew after the crew list reloaded even when nothing changed (a tap during the
  redraw was lost), and a sync still running at "Not you?" refreshed with no session and signed the
  next person out with "Your PIN was changed" (`syncNow` now pins each sync to the session that
  started it). e2e-demo now blocks service workers (Playwright routes miss a worker's own fetches,
  so tiles were reaching the real tile servers), answers tiles with a 1x1 PNG, closes each case's
  pages, and prints the screen and frame state on failure. `PW_HEADLESS_SHELL=1` runs the e2e
  tests on Playwright's headless shell, the browser CI uses (that is how the races reproduced).
  privacy-security on the sync fix: no P0/P1; two P2 follow-ups under Known limits.
  `tests/e2e.js` now waits for the sync line to settle on "waiting" after the offline clock-out
  (CI read it while the earlier online sync still said "Sending…"; the check itself is unchanged).
- `M0.1` studio setup (branch `claude/project-thread-rewwa2`): CLAUDE.md, PLAN.md, studio agents
  in `.claude/agents/`, `handoff-check`, dependabot, MIT LICENSE, README CI badge and demo link,
  docs/PRIVACY.md and the privacy-security review (15 findings: two P0, four P1), this HANDOFF
  layout. SETUP no longer names the company code or sends the crew to the demo's address. `pages.yml` now deploys
  only after CI passes on `main` and always builds demo-only (`build-site.mjs --demo` ignores
  backend variables and fails if config.js points at a backend; tested in `tests/site.test.js`).
- `M1.5` hardening (PR #6, draft, stacked on M0.1; night shift 2026-10-23). All P0/P1 found are
  fixed with a test. HRD-1/2/3/4/5/6/9 fixed by engineer against qa-tdd's tests (`tests/harden.test.js`,
  `tests/e2e-harden.js`), then privacy-security follow-ups PS-2, PS-6, PS-7. Unit (50), SQL/RLS, MLS
  and full e2e passed 3x locally after one flaky test was root-caused (the sync line was redrawn
  after `syncing` cleared; fixed in `syncNow`). Edge Function tests run in CI only (no deno here).
  ux-reviewer findings fixed test-first the same night: UX-1 "Wrong job? Fix it" after sync
  (`Store.outbox.get` now resolves undefined for a missing id; a punch saved mid-sync is sent right
  after), UX-2 live "Sent to the boss" line on the done screen, UX-3 foreman clock-out uses the
  teammate's open job, UX-4 one 112x52 "Clock in"/"Clock out" button per teammate with an
  "On at … since …"/"Off" line, UX-5 boss tab bar fits under the demo banner, UX-6 map legend clear
  of the attribution, UX-7 demo seed slides back before ~12:30 PM so shifts have real hours,
  UX-8 Today summary names each person once with no "..", UX-9 Back on "Finding you" and the photo
  screen, UX-10 "GPS signal: weak (about …)"/"good", UX-16 contrast tokens (all text ≥ 4.5:1).
  HRD-9's browser case now clocks in Travis (Cody is on the clock in the seed, so his row only
  offers "Clock out"); its assertions are unchanged.
## In progress
- Dec 7 (Dependabot sweep): PR #73 (ts-mls 1.6.4 to 2.0.0) fails because 2.0 removed the state and message encode/decode functions the chat wraps, so it is a migration (saved group states on phones, vendored bundle), not a bump. Dependabot now skips ts-mls majors; #73 is closed. Next step, only if Chase wants it: a spec for the ts-mls 2.0 migration.

- Demo hints (2026-11-23, Chase's ask), `docs/product/SPEC-DEMO-HINTS.md`, on `claude/project-thread-wc5ywq`,
  not committed yet. Done: the demo's names screen is the crew app's ("Who are you?", Travis K. first);
  the pitch, proof list, "Try it", "Start here", "Clock in as a worker", "Or pick someone else",
  "Demo: turn on No signal" and the verify explainer are gone with their CSS; the checkbox reads
  "Pretend I'm at the job". One accent `.hint-dot` (CSS pulse, static under reduced motion) walks
  steps 1-7 (Travis K., Clock in, Not you?, Sam W., Today, Try tampering, No signal); progress in
  `localStorage` `crewclock.hints`, cleared by Reset; demo build only (`demoControls()` guard). The
  boss body is now a `<main>` landmark (HINT-9 reloads wait for `#app main`). README walkthrough
  and alt text follow the new first screen; `docs/screenshots/demo-signin.png` is now stale.
  Next, for qa-tdd (tests not edited by engineer): HINT-6 is red (its loop gives up after 500 ms on a
  screen with no dot, and the demo's pretend-GPS "locating" screen lasts 900 ms); UX-R25
  (e2e-polish, the Start-here avatar) and UX-R32/R35 (e2e-enhance, the removed verify explainer)
  still assert UI the spec removes and need rewriting like UX-R1/R17. Then qa-tdd 3x, ux-reviewer (HINT-14), privacy-security, PR.
  UX-R70..R73 (engineer, 2026-11-23, QA-R2 markup): `.hint-dot` is a 20px circle with a 2px --ink border
  (the stroke; no shadow or outline, so DS-5/DS-9 hold) holding `.hint-ring` (16px, --bg fill, 2px --accent
  edge, 6px accent ::after); pulse on `.hint-dot::before` up to 1.2x, off under reduced motion. Placement:
  8px in from top-right on boxed targets; after the last word on "Not you?", "Try tampering" and the laptop
  tab; on the No signal knob. npm test and test:e2e green once; qa-tdd 3x next.

- DS-1 studio design system restyle (2026-11-21, Chase), PR on `claude/project-thread-wc5ywq`. Spec
  `docs/design/CRW-RESTYLE.md`; source `docs/design/STUDIO-CORE.md` + `tokens.json` (copied from hearth).
  Paper theme (light, dark, high contrast light and dark), Atkinson Hyperlegible Next bundled in
  `vendor/fonts/` (OFL, cached by `sw.js`), 17/22/28/34 type, 4-px grid, 4/12/pill corners, no shadows
  but the map's, 2px accent focus rings, "Clock in"/"Clock out" in sentence case. Tests: `tests/theme.test.js`
  (tokens, contrast in all four modes), `tests/e2e-design.js` (font loads, nothing under 17px, 48px
  targets, UX-R60..R64), UX-16 renamed to the studio tokens. UX review fixes: done screen "Done" is a
  secondary button (R60), job pins in ink (R62), demo label in ink (R64). All suites 3x green at 97cc19e
  (Edge Functions run in CI only). Before/after: `docs/design/restyle-2026-11-21/`.
  R61 done, links are ink: text links ("Not you?", "Stop using my location", "Wrong job? Fix it",
  "Sign out", "Back") are `--ink` and underlined, 48px tall (Chase 2026-11-21); AC-R61 green.

- `M1.4` retention and delete rules, done when tests pass (branch `m1.4-retention`, stacked on M1.8;
  morning shift 2026-10-24). Migration `20261024000000_retention.sql`: `app.apply_retention(p_now)`
  does every server-side row of PRIVACY's retention table (hours deleted at 3 years, GPS nulled at
  90 days with status and distance kept, picture keys queued in `app.photo_purge` and nulled at 60
  days, chat ciphertext at 30 days, used key packages 30 days after `claimed_at`, phones 90 days
  after `revoked_at`, a worker who left anonymized to "Former crew member" once no hours are left).
  Only the owner can run it (pg_cron, M2.4): phones get 42501. Turning a worker off in the Crew
  tab now also revokes their phones, drops push, chat membership and unused key packages (trigger
  `crew_offboard`). `public.erase_crew_data(crew)` is the boss's "delete their data" action (GPS,
  pictures, phones, push, key packages, sent chat; hours and consent kept). FKs `punches.voids_id`
  and `punches.device_id` are now `on delete set null` so old rows can go. Tests:
  `tests/sql/retention_test.sql` (qa-tdd, 16 cases, red then green). privacy-security on M1.4:
  1 P1 and 3 P2, all fixed test-first: GPS removal now also removes the punch's hash, signature and
  the next punch's `prev_hash` (they cover the location, so it could be brute-forced back); a worker
  is anonymized 3 years after `deactivated_at`, not at the next run; rows revoked or claimed before
  this migration get `revoked_at`/`claimed_at` of today. Residual (logged, not fixed): the next
  punch's own hash still covers that pointer until it is trimmed too (days), and `devices.last_hash`
  holds the newest hash; a per-punch random salt in `js/chain.js` (chain v2) would close both. Demo: "Reset sample data" in
  the demo banner clears the visit and reloads the sample crew (`tests/e2e-demo.js` RST-1; SEP-4 now
  also checks the banner's two controls never cover each other; SEP-5 checks the crew app has no
  reset). Left for later: the B2 purge Edge Function that drains `app.photo_purge` (M2.3), deleting
  the Supabase Auth user at 3 years, the phone's 90-day chat trim, the delete-company script, the
  boss's "Erase their data" button in the Crew tab (the SQL is ready), and `hold_until` (R3).

- `M1.8` recruiter-ready review (branch `m1.8-recruiter-review`, stacked on M1.7):
  `docs/reviews/2026-10-24-recruiter-ready.md`, staff-pm's ranked findings from tonight's
  ux-reviewer, qa-tdd, privacy-security and positioning runs. Verdict: go with conditions. No P0/P1
  open in code; the two "P0 if true" rows are Chase's checks (demo pins, SEP-6 names). Done when
  Chase does the doc's three steps: confirm the demo data is made up, merge #18 then #19, open the
  live demo on his phone, then add the portfolio card (draft in the doc).
- `M1.7` README for recruiters (branch `m1.7-readme`, stacked on M1.6): positioning's rewrite.
  Leads with what it is, "Try the demo", three screenshots from the demo build
  (`docs/screenshots/`, 390x844 at 2x, 1:30 PM page clock), a "Why I built it", a 90-second
  walkthrough, the product decisions, and a table of what the demo shows versus what only the crew
  app does (push alerts, Sheets reports and on-phone AI are crew-app only; the crew app isn't live
  yet). Fixed claims the demo couldn't back up (alerts, Sheets, AI labels, "server sees only
  ciphertext" in the demo, Pages hosting for the crew app, `Code.gs` "still works").
  `tests/readme.test.js` fails if a README link or image is missing, the live link, badge or
  license goes, or the walkthrough names someone who isn't in the demo crew.
- `M1.6` showcase polish, done when tests pass, PR #18 ready (branch `m1.6-showcase-polish`, night shift 2026-10-24, Chase's steer:
  recruiter readiness first). `tests/e2e-showcase.js` runs axe-core (WCAG 2.2 A/AA) on every demo
  screen at 390x844 and 1280x800, light and dark, and fails on any same-origin console error;
  `tests/showcase.test.js` fails on TODO/"coming soon" in the shipped demo, broken same-site links,
  or an outside link that isn't chaseholroyd.com or this repo. Red first (38 violations), now green.
  Fixed: text on light-blue chips (`--blue-ink`), amber text (`--amber` #854d0e), the on-site map
  dot, dark fence hints, Leaflet's attribution link, map markers now named ("Jake R., On site")
  and laid out in a row above their job's pin so they never cover each other. Demo job "Scott
  Depot deck" moved so the four jobs don't overlap on a phone. CI installs `axe-core@4.11.3`
  (test only, `--no-save`, never shipped).
  ux-reviewer showcase sweep (22 screens x 4 setups): 0 P0, 3 P1, 9 P2. P1s fixed test-first
  (`tests/e2e-showcase.js` SHOW-2..4): the demo starts with "pretend I'm at the job" on, so it never
  reads a visitor's real location and the first clock-in lands "On site"; the sample day always
  runs in daytime hours (before 9 AM it's yesterday's, shown as "Yesterday (sample day)", store key
  v5); the first screen says what this is and marks Travis K. "Start here". P2s fixed: 15px banner
  with a 44px link, 44px boss-header buttons ("Refresh · time"), 44px map zoom buttons, 14px fence
  hints, focus outlines on inputs, job addresses wrap to two lines, stale map dots keep contrast.
  The harden suite runs on a 1:30 PM page clock because the seed now depends on the hour.
- Merged 2026-10-23: M0.1 (#4), M1.5 (#6), M1.1 (#7, with #5), M1.2 (#8), M1.3 (#9); their notes
  are under Done above.
- Left from `M1.5` (P2, logged, not fixed): PS-1 punches held for someone who never signs in again
  are invisible to the boss (send a content-free "N unsent on a phone" notice); PS-3 no retry
  backoff for transient failures; PS-4 "Unknown crew member" drops a turned-off worker's last
  clock-out silently; PS-5 server should check a late `replay_or_old` punch fills the recorded gap
  and clear the neighbor's `chain_gap`; HRD-7 Today hides a shift that started before midnight;
  HRD-8 GPS boundary unit tests; HRD-11 worker and foreman both closing one shift offline;
  HRD-12 empty states (no jobs, no crew); HRD-13 private mode keeps the outbox in memory only;
  UX-11 mark the current job in the fix picker; UX-12 chat "No groups yet" dead end; UX-13/14 Add
  job placeholder, inline error, 15px size labels; UX-15 boss header "Sign out" / "Refresh";
  UX-17 keypad Delete icon and key borders in dark; UX-18 "See photo" label on Today.

## Exact next step

Demo bar follow-ups (ux-reviewer round 2, P2, each with a failing test first): UX-R6 from 600px
align the bar's left edge with the app content (`.demo-in` padding); UX-R7 even 4px space each side
of the divider from 600px. After the deploy: DEMOBAR-16, walk the README steps on a real phone.

Before M2.1 connects real phones (intake #35 review follow-ups, each with a failing test first):
PS-R1 narrow the grant-back to what phones really use (boss edits go through the sync function as
service role, so `jobs` INSERT/UPDATE and `crew` UPDATE can go; `mls_key_packages` UPDATE only on
`claimed`, and narrow the `kp_claim` policy); PS-R2/ARCH-R1 a SQL test that `authenticated` can
execute every `app` function a policy calls; at M2.1, GRANT-15 plus `pg_default_acl` on the real
project (PS-R3, QA-R7) and Postgres 17's MAINTAIN privilege (QA-R6). ARCH-R3 goes to Product
Studio as an INTAKE (studio-agents `templates/supabase` lacks the default-privileges revoke).

From the 2026-11-18 portfolio review, in order: (3) `docs/METRICS.md`
with targets and the M2.6 go/no-go bar, then issue #35; (5) the reliability pass, each with a failing
test first: `Chain.verifyAll` flags a missing seq, retry backoff with jitter (PS-3),
`navigator.storage.persist()`, the session-refresh race. Item 4: Chase answered 2026-11-23: keep chat and push, shelve on-phone AI
(AI-SHELF) and the Sheets export (docs only), continue TypeScript (TS-1). Deleting `backend/Code.gs`
and shrinking this file are still open. This
file's "In progress" section above is stale (everything in it is merged) and goes in that cleanup.
`M2.1` still waits on Chase's Supabase project (Blockers 1).
Found while writing `docs/DESIGN.md` (2026-11-22), each needs a failing test first: the hard rule
"the crew app runs only the Supabase backend" is not enforced in code (`js/api.js:31-37` still
routes to Sheets when `backendUrl` is set and `scripts/build-site.mts:31` maps `SHEETS_BACKEND_URL`
into a non-demo build; `docs/PRIVACY.md` S5 marks the refusal "to build"); and
`tests/e2e-update.js:70-73` waits fixed times for the new service worker and should wait for it to
activate (it failed once in CI on timing).

## Decisions to review

- **TS-4 (2026-11-26): `.mts`, not `.ts`, for the 5 converted repo scripts.** package.json has no
  `"type": "module"` (the CommonJS e2e needs that), so a `.ts` with `import` prints
  MODULE_TYPELESS_PACKAGE_JSON and is parsed twice; `.mts` is ESM per file and runs clean. Reversible
  with a rename.
- **TS-4: the 24 studio-synced `scripts/*.mjs` are linguist-vendored.** studio-agents owns them and
  its sync overwrites them, so they are converted there if ever, and the language bar counts only
  this repo's own code. Remove the `.gitattributes` lines to undo.
- **TS-4: `sw.js:2` keeps its stale build-site comment** (QA-R1): sw.js is hashed whole into
  VERSION, so fixing a comment would make every phone refetch for nothing. Fix it in the next PR
  that changes sw.js anyway.
- **TS-4: agents-check.yml reads `.node-version`** (spec design answer 2). That workflow is
  studio-synced: the change should go upstream to studio-agents too, or the next sync puts
  `node-version: 22` back (TS4-4 would catch it).

- **TS-2 (2026-11-25): `no build step` now means no deploy-time build.** Emitted `js/*.js` are
  committed and CI-checked, not built on Pages or the crew host, so neither needs a toolchain and the
  demo build is unchanged. Revert the PR to undo.
- **TS-2: geo and report fall back to `globalThis`, not top-level `this`** (2026-11-25): the type-only
  exports make esbuild treat those files as modules and emit `void 0` for top-level `this`. In every
  place they run (browser, Deno, Node vm with `self`) `self` exists first, and a classic script's
  top-level `this` is `globalThis` anyway; chain, risk and ai already used `globalThis`.
- **Demo bar back link goes to the site root** (2026-11-25, #38, SPEC-DEMO-BAR decision 1): both
  "← Portfolio" and "← More of Chase's work" go to https://chaseholroyd.com/, not /crew-clock/ (where
  the demo itself lives, so it would loop). Reversible: change one URL when a case-study path exists.
- **Keep "← Portfolio" at every width, hide the summary below 390px** (2026-11-25, #38, UX-R1,
  replaces SPEC-DEMO-BAR's old "← Back below 390px" decision): "← Back" sat right above the app's own
  "‹ Back", so the back link always reads "← Portfolio" and the summary gives way instead: hidden
  below 390px, "Sample data" from 390 to 599px, "Sample data · changes stay in this browser" from
  600px. Reversible: bring back a short label in `css/app.css` and show the summary from 360px.
- **Demo drawer copy** (2026-11-25, #38, UX-R4/R5 + PS-R1): "This is the real Crew Clock with a
  made‑up crew. Changes stay in this browser, never sent anywhere. Map pictures come from map
  servers, which see the area. Reset demo starts over." ("made‑up" with a non-breaking hyphen). The
  decision allowed "which see the area" for "which see the area shown" only if the long form ran to
  5 lines at 390px; it did (5 lines), so the short form ships (4 lines). Reversible: one string in
  `demoCopy()` in `js/app.js`.

- **Hearth design docs are MIT here** (2026-11-24, LIC-1): `docs/design/STUDIO-CORE.md` and
  `docs/design/tokens.json` are Chase's own copies from hearth, licensed MIT in this
  repo by their author; noted in `THIRD_PARTY_NOTICES.md`. Reversible: drop the copies.
- **Demo hints have no word label (Chase, 2026-11-23, SPEC-DEMO-HINTS):** the pulsing dot carries no
  text, a deliberate demo-only exception to principle 3 ("Words, not puzzles"). Every dotted target
  already has its own words, and screen readers hear "Suggested next step". Not in the crew app.
- **Schedules moved out of migrations** (2026-11-23, #35): the old schedules migration (dated 2026-10-22) is now
  `supabase/manual/schedules.sql`, so `supabase db push` can never run its `PROJECT_REF` and
  `CRON_SECRET` placeholders or need pg_cron; SETUP step 6 runs it by hand in the SQL editor.
  Reversible: move it back (it created no tables). Scheduling through a secret-free migration is M2.4.
- **SQL tests renamed with numeric prefixes** (2026-11-23, #35): `10_rls_test.sql` ..
  `70_grants_test.sql`, so `run.sh` can glob them and keep today's order (the tests share one
  database and `10_rls_test.sql` seeds it). Reversible: rename back and list files again.

- **TS-1 e2e on a lighter config** (2026-11-23): the Playwright files run code inside the page and are
  checked with `strict: false` (`tsconfig.e2e.json`); everything else is strict. The root still has no
  lockfile, so CI installs the two pinned dev tools with `--no-package-lock`.
- **AI tier 0 kept (no download)** (2026-11-23): with on-phone AI shelved, the plain-JS photo
  too-dark/too-blurry check and the plain-words summary stay; only the model tiers (1 and 2) are off.

- **DS-10 exception to principle 6 (Chase, 2026-11-21, UX-R61): text links are ink, not accent.**
  "Not you?", "Stop using my location", "Wrong job? Fix it", "Sign out" and "Back" are `--ink`,
  underlined (3px offset), 48px tall, so rust/red on a crew screen only means Clock out.
  `.link.danger` stays `--danger-text`; buttons, the tab bar picked state and focus rings stay accent.
- **DS-1 restyle, engineer's calls (2026-11-21), for ux-reviewer:** small primary buttons ("Add job",
  "Add person", "New group", "Find") are the tinted capsule (accent on accent-soft); the chat Send
  button stays filled. Your own chat bubbles are ink on accent-soft (accent is for tapping, not
  decoration). Clock-out's done check is the accent circle. Warn amber is `#8A5300` light /
  `#F2B13C` dark (soft mixed 93%/82% into the page), so the demo banner is a near-page tint with a
  warn edge. Week table runs edge to edge on a phone (no card) so 17px fits at 360 (about 2px spare).
  At 360 only, the demo banner label wraps to two 20px lines (17px text) with a 4px top so it stays
  93px (UX-R43 asks <= 96); at 390 it is one line, 79px. Today rows drop the avatar under 420px.
  `manifest.webmanifest` theme_color is still the old `#0f172a` (outside this change's scope).
- **2026-11-18, M1.16: keep the shipped geofence rule, or tighten it?** The eval
  (`docs/evals/geofence.md`) shows the rule does what it promises for workers who are there, and is
  loose for someone close by: with a weak fix on a small fence, most people standing 1.5 times the
  radius away pass as on site. The simple fix tested, `capped`, barely helps at 300 ft (77.0% to
  74.5%) and costs fairness at 150 ft (0.6% to 8.8% of on-site workers flagged). Left unchanged, the
  simplest reversible option: nothing is ever blocked either way, a person a mile away never passes,
  and the fairness promise is the product. Options if Chase wants it tighter: lower the 152 m "weak"
  cut-off so a poor fix asks for a photo sooner, or show the boss "low-accuracy fix" on such punches.
  Either changes what is flagged, so it is Chase's call and needs privacy-security.

- **2026-10-31 merge of #32: the sample yesterday's summary says "so far"** while a visitor is on
  the clock ("5 people have worked 29.0 hours so far across 3 jobs"), never "so far today". #32's
  LIVE-2 asked for "so far", #34's UX-R46b for no "so far"; "so far" won because a shift is still
  running. UX-R46b's wording check now allows it.
- **M1.9: the third PIN lockout in a day blocks the PIN until the boss sets a new one** (the review's
  ask). Trade-off: someone guessing can block a worker's PIN on purpose; the per-IP limit (20 wrong
  PINs an hour) slows that to about 4 people an hour per network, and the boss is alerted each time.
- **M1.9: limits are 20 PIN tries and 30 name lists per IP per hour, 40 PIN tries per company.** A
  whole crew on one job-site hotspot shares an IP; 30 lists covers 10 phones signing in three times
  each. The company cap means a script can stop new sign-ins for an hour; phones already signed in
  keep working and clock-ins are never blocked.
- **M1.9: a picture link for a punch the server already has with a picture is refused (409).** If a
  phone's picture went up but it couldn't save that fact (storage full or private mode), and the punch
  also synced, its next retry is refused and it stays "waiting to send". Rare; logged, not fixed.
- **2026-10-31: CI's test job runs on `ubuntu-24.04`, not ubuntu-latest**, until Playwright
  supports Ubuntu 26.04. Other jobs stay on ubuntu-latest (no browser).
- **2026-10-29: chat bundle targets Safari 14.1, not 14.0** (esbuild 0.28 can't build for 14.0).
  iPhones still on iOS 14.0 (2020, all can update to 14.1+) lose crew chat; clock-in is unaffected.
- **2026-10-29: the teammate screen waits at most 4 s for the team list** before showing buttons.
- **M1.13 round 2: "after their phone signed it"** (engineer), not "his" as the review wrote, so the
  line fits any worker.
- **M1.13 round 2: Today avatars shrink (34px) under 420px and hide under 380px** (engineer), so
  "6:54 AM – on the clock" fits on one line beside the status chip (UX-R27); the name is beside it.
- **M1.13 round 2: GPS older than 8 days is dropped on the phone, not by the server query**
  (engineer), so the week view still gets times from one request; distance in feet goes too.
- **Live fixes: before 9 AM the demo's day summary says "so far"** (not "so far today") when the
  visitor is on the clock under "Yesterday (sample day)" (LIVE-2; replaces M1.13's "left as is").
- **Live fixes: the phone demo banner's link reads "chaseholroyd.com"**, dropping "Back to" under
  560px so the three controls fit one row (LIVE-4).
- **2026-10-29 showcase: the "so far today" decision above is reversed** (UX-R46b): under the
  "Yesterday (sample day)" heading the summary no longer says "so far today". ux-reviewer's
  recommendation; easy to put back.
- **2026-10-29 showcase: on phones the demo banner says "Reset" and "chaseholroyd.com"** (full
  words stay as their accessible names and on laptops), so the banner fits one row.
- **2026-10-29 showcase: on phones the boss's day summary sits below the people list**, so "who's
  here" is the first thing on Today; laptops keep it above.
- **2026-10-29 showcase: the demo seed has one late-sent punch** (Cody M., sent 7:58 AM for a 7:12
  clock-in). Returning visitors see it after Reset; the store key stays v7.
- **M1.13 CI fix: ENH-3a/3b wait for the team's punches before opening Week** (qa-tdd). CI clicked
  Week before the team list loaded and downloaded a CSV with no rows; the tests now wait for the
  verify line, as a person would see the day load first.
  CI then showed two real bugs, each with a red test first: (1) a redraw of the boss's Today (the
  team refreshing, then the check finishing) threw the list back toward the top, so "Show me" could
  land off screen (UX-R31b; `paint()` now keeps the boss's scroll spot across redraws of the same
  tab); (2) the Week total could read 16.1 while its days added to 16.0 (totals now add up the
  tenths shown; the CSV keeps hundredths). UX-R33 also waits for the team to load.
- **M1.13: the crew app shows no verify line yet** (engineer). Its team view has no phone public
  keys (RLS lets a worker read only their own `devices` row), so the boss's screen can't check
  signatures there; the server already checks each punch at sync (`sig_ok`, `bad_signature` flag).
  Showing keys to the boss would need an RLS change: architect and privacy-security first.
- **M1.13: "sent late (no signal)" means more than 5 minutes after the tap** (engineer), on Today
  rows and map popups (the popup said 15 min). Long enough that a phone clock a little off doesn't
  read as no signal.
- **M1.13: the boss's team view loads from the Monday a week before this week** (engineer), up to
  13 days instead of 7–8, so the week view can show last week. Same data the boss could already read.
- **M1.13: week hours count finished shifts on the day they started** (engineer); an open shift adds
  nothing; the CSV has one row per shift (open ones with no Out or Hours).
- **M1.13: the demo's earlier sample days live in `db.earlier`** (engineer), apart from the sample
  day's punches, and only the boss's team view returns them; Travis K. (the visitor's "Start here")
  has none, so the map and his Home stay as they were.
- **M1.13: "No signal" is a switch button (role="switch"), not a checkbox** (engineer), so the banner
  adds no form field to every screen.

- **M1.12: an impossible GPS reading is dropped, not refused** (qa-tdd). Sync keeps the punch with
  no location and flags `bad_location`; CLAUDE.md "never block a clock-in" wins over strict input
  checks. The database checks are the last line only.
- **M1.12: punch time bound 2020..2100 in SQL; the future cap lives in sync** (qa-tdd). No
  `phone_at <= now()` check, so a fast phone clock never becomes a server error and a stuck outbox;
  sync stores at most now + 10 min and flags `future_time`. The signed time stays in the hash.
- **M1.12: a second clock-out counts as a duplicate only within 12 hours** of the one that closed
  the shift and with no clock-in between (JS and SQL alike). Later than that it stays its own
  "No clock-in" row, so a forgotten clock-in the next day is not hidden.
- **M1.12: a turned-off worker's own punches are kept up to 15 min after they were turned off**
  (PS-M112-1), flagged `crew_inactive`; later ones and a foreman's punch for them are refused
  "Turned off" and dropped by the phone. A consent record from a turned-off worker is refused too,
  withdrawal included (they can't sign in, so no location is read anyway). photo-upload still
  answers a turned-off caller so their early punch can carry its photo; their refresh token died
  when they were turned off.
- **M1.12: a punch's `prev_hash` is stored only when it links to a punch kept with its hash**
  (PS-M112-2); after a dropped punch the next link is taken on trust (its signature still checks),
  and a chain gap stores no `prev_hash`.
- **M1.12: old out-of-range rows are cleaned by the migration, then the checks are validated**
  (PS-M112-3): a punch time before 2020 or from 2100 on moves to the nearest edge, a bad job pin
  is cleared (the boss re-pins it), long names and addresses are cut.
- **M1.12: the private-mode banner shows in the crew app too**, not only the demo (same risk).
- **M1.12: `scripts/check-logs.mjs` gained `bannedWords`** (whole-word, camelCase/underscore aware)
  in this repo's copy; it should go upstream to studio-agents so a re-sync doesn't drop it.

- **M1.11: laptop boss tabs move to the top** (≥ 960px), inside the 560px content column that the
  header, lists and forms now share (`--col`, `--gutter: 20px` in `css/app.css`). Phones keep the
  bottom bar. Undo: drop the `@media (min-width: 960px)` tabbar block.
- **M1.11: the Today summary's "Check" sentence groups people by reason**, worst first: "Check: no
  GPS for Billy S.; near the job for Cody M." (a name ending in "." can't be followed by "(why)"
  without reading as two sentences). Unit tests `ai.test.js` and `harden.test.js` match the new words.
- **M1.11: clock-out success is blue** (clock-in stays green), and the done screen says "You worked
  6 h 27 min" for the shift just closed. A clocked-out worker's map dot is hollow with a dashed ring.
- **M1.11: "Switch" is now "Sign out"** in the boss header (it always signed out).

- **M1.10: a demo visitor who already made chat groups doesn't get the sample group** (the seed
  marks their store done so nothing mixes); "Reset sample data" brings it back.
- **M1.10: the iPhone tab-bar padding comes from the user agent** (iOS and not installed), read
  on the phone only, never sent. Undo: drop `ios-safari-tab` in `js/app.js`.
- **M1.10: from 6 PM the demo's sample day is finished** (everyone out by about 3:30 PM).

- **Studio refresh: kept this repo's `handoff-check.yml`.** install-rules reported it as "kept
  existing"; ours is newer than the template (skips Dependabot, checkout@v7), so nothing to merge.
  `.claude/settings.json` was already identical. `agents-check.yml` bumped to checkout@v7 to match.
  Worth porting the Dependabot skip back to studio-agents' template.

- **M1.4: consent records are kept for good.** PRIVACY C6 said "on the crew + 3 years, then
  deleted", but CLAUDE.md's hard rule says consent records are never edited or deleted, and the
  hard rule wins. So a worker who left keeps their consent records, and their crew row is
  anonymized (name "Former crew member", no PIN) instead of deleted, because the records point at
  it. Chase's call: keep it, or change the hard rule so consents go at crew + 3 years (staff-pm
  recommends yes, wording by privacy-security).
- **M1.4: GPS removal also removes the punch's hash and signature**, because they cover the
  location and would let it be guessed back. Old punches can't be re-verified; `sig_ok` keeps the
  result from when the punch arrived. Proposed next: chain v2 with a per-punch random salt (M1.9
  or M2), so the residual guess through the next punch's hash goes away.
- **M1.4: "Reset sample data" sits in the demo banner** (every screen) and asks once before
  clearing. It clears only `cc.*` keys and the app's own IndexedDB stores, then reloads.

- **Demo (M1.6): "pretend I'm at the job" starts on**, so the demo never asks for or reads a
  visitor's location (a recruiter in another state would otherwise see "Off site, 444 mi"). The
  checkbox on Home turns it off. The consent and location tests opt out to cover the real path.
- **Demo (M1.6): before 9 AM the sample day is yesterday** (everyone clocked out by 3:30 PM) and the
  boss's list says "Yesterday (sample day)"; from 9 AM it's today from 6:54 AM. Replaces UX-7's
  slide-back, which showed 1 AM shifts; UX-7's unit test now checks the shown day and daytime hours.
- **Left from the showcase sweep (P2, logged):** SC-10 the Today summary's hours count only finished
  shifts; SC-11 caption the mock phone prompt (only seen with the fake off); SC-12 use the empty
  sides on a laptop for the pitch and a short tour; tab labels and legend chips stay 13px.
- **Demo (M1.6): on the boss map, everyone at a job sits in a row above that job's pin**, not at
  their exact GPS point, so dots never cover each other on a phone (WCAG target size). Off-site
  punches still sit where they were. The popup still shows distance and accuracy.
- **Location (M1.3): the GPS watch stops when the app goes to the background** during "Finding
  you", and the worker clocks in with a picture after. Stricter than "stops when they leave the
  screen"; if real phones background the app for the permission prompt, revisit.
- **Consent (M1.2): a foreman who clocks in a teammate in the first second after sign-in**, before
  the crew's consent status has loaded, gets the picture path even for a teammate who agreed (the
  safe side). Found as a CI-only race in the CON-2 guard; the test now waits for the status.
- **Consent (M1.2): "Not now" is not remembered across app reloads**, so a worker who never agreed
  is asked again each time the app opens (ux-reviewer P2: may feel like nagging). Simplest fix if Chase
  agrees: remember "Not now" on the phone and ask again only from CLOCK IN or the link. Check with a real user.
- **Consent (M1.2): the boss's Crew tab says "No location consent"** for both "never agreed" and
  "stopped". ux-reviewer suggests "Location off" (plainer). Kept for now because CON-5 names the words;
  changing them means updating PLAN CON-5 and the tests together.
- **Consent (M1.2): after "Stop using my location", the app asks again only at Clock in**, not every
  time it opens; a worker with no record, or one who agreed to older words, is asked at sign-in.
  "Not now" lasts until they sign out. Undo: ask on every open.
- **Consent: the phone keeps each worker's newest consent record** (`cc.consents`: action, text
  version, time) through sign-out, so someone who agreed with no signal isn't asked again before it
  sends. Undo: clear it on sign-out (they'd be asked again offline).
- **Consent: the server also drops coordinates** from a punch by a worker whose latest consent at
  that time isn't "agree" to `loc-v1` (privacy-security P1); the clock-in still counts. The punch's
  signature covers the original GPS, so a stored row with GPS dropped won't re-verify; nothing
  re-verifies stored rows today.
- **Consent: the witness field is not built** (always empty); the install-day helper isn't recorded.
- **Consent text says "on the home screen"** instead of "in the menu" (the app has no menu), still
  version `loc-v1` because no worker had seen it.
- **The app now sends a person's queued items right after they sign in** (before: on the next
  60-second tick, signal change or app focus).
- **The demo still loads map tiles** from OpenStreetMap and USGS (no crew data in those requests);
  every other off-site request is gone. Undo: a static map image, at the cost of a real map.
- **The demo hides on-phone AI** ("Write it up with AI", photo labels), because they download a
  model from another site. The plain-words summary stays.
- **Public demo and crew app are two builds.** GitHub Pages only ever serves the demo (sample
  data in the visitor's browser, no backend). The crew's real app will be a separate Cloudflare
  Pages build on its own address with the Supabase variables (SETUP step 5). Undo: drop `--demo`
  from `pages.yml`, but then recruiters and the crew share one site.
- **Pages waits for CI** via `workflow_run`, and deploys the exact commit CI tested.
  `workflow_dispatch` still deploys by hand.
- **handoff-check skips Dependabot PRs** (a version bump doesn't move the work, and Dependabot
  can't edit HANDOFF.md). Undo: drop the `dependabot[bot]` condition in `handoff-check.yml`.
- **Dependabot skips `@noble/curves`**: ts-mls 1.6.4 pins it to exactly 2.0.1 as a peer, so
  Dependabot's #14 (2.0.1 to 2.4.0) broke `npm ci`. #14 is closed; the curves version moves with ts-mls.
- **Dependabot** watches `messenger/` (the only npm dependencies) and Actions. A messenger bump
  also needs `npm run build:mls` committed, or CI's bundle check fails; that's intended.
- **Retention defaults** (docs/PRIVACY.md): hours 3 years, raw GPS 90 days, photos 60 days,
  chat ciphertext 30 days, based on federal FLSA minimums. Built in `M1.4`.
- **Company code is no longer written in the repo.** SETUP uses a `<CODE>` placeholder and tells
  Chase to pick random letters, because anyone with the code can see the crew name list (F-03).
- MLS: keep the open-source ts-mls library for the beta (recommended), or swap in Chase's own
  build behind the same interface in `messenger/`.
- Weekly report: hours only for the beta (recommended), or hours times pay rate.
- **HRD-1: a queued item sends only under the person who made it** (`byCrewId`). Someone else's
  punches stay queued until they sign in again; the sync line counts only yours. Job/crew edits now
  carry `byCrewId` too.
- **HRD-2: only permission refusals are dropped** (Only a foreman / Unknown crew member / Boss only /
  Not yours). Any other refusal stays queued and shows its reason on the sync line.
- **PS-2: a permanent refusal is cut to a stub and never resent** (supersedes "is retried" above).
  Every refusal the server returns is a 4xx (`Punch too old`, `Bad punch type`, `Bad id`, `unknown
  kind`), so the phone keeps only kind, id, crewId, byCrewId, type, at, jobId and the reason; GPS,
  photo, signature and edit data are deleted. Network, 5xx and photo-upload failures keep the full
  item and retry. Open: stubs stay until the app gets a "clear" action or a retention trim.
- **UX-7: before about 12:30 PM the demo seed slides the seeded day back** so the last punch is an hour old and shifts show real hours;
  a 1 AM visitor sees shifts that started around 1 AM. Undo in `js/demo-backend.js` seed anchor.
- **HRD-6: a punch whose photo won't upload stays queued with its photo; the rest send.** A later
  resend can then arrive out of chain order (server marks it `replay_or_old`, no new flag).
- **HRD-9: a foreman can finish a teammate punch with no picture; it is flagged high**
  (`teammate_no_photo`).
- **PS-6: "no picture" now means no `photoKey`, `photo` or `hasPhoto`**, fields present or not,
  because the server only ever gets `photoKey`. Before, a server-side foreman punch with no photo
  was never flagged. `hasPhoto` stays in the check so the boss's team view doesn't false-flag.

## Blockers

Waiting on Chase, in order (each unblocks an M2 task; nothing in M1 needs these):

1. Supabase project and SETUP steps 1.1 to 1.4 (about 25 minutes). Unblocks `M2.1`.
2. Cloudflare Pages for the crew app, SETUP step 5 "Crew app" (about 10 minutes). Unblocks `M2.2`.
3. Backblaze, secrets and alerts, SETUP steps 2, 3, 4 and 6 (about 30 minutes). Step 7 (Sheets) is
   shelved; skip it.
4. Install day on the crew's phones, SETUP step 8, after `M1.2` consent ships.
5. Check West Virginia's record-keeping and employee-monitoring rules (docs/PRIVACY.md "Needs
   Chase") with whoever does the company's payroll. Only the hours row could change.
6. Turn on secret scanning and push protection (2 minutes): repo **Settings > Advanced Security**
   (or **Code security**) > Secret Protection > Enable, then Push protection > Enable.
7. Confirm none of the demo's four made-up job pins (town level: Teays Valley, Cross Lanes, Scott
   Depot, Hurricane; rounded to about 100 m) sits near a real past or current job (privacy-security
   P2 on M1.6, 2026-10-24). Needed before the portfolio link (M1.8).

## Portfolio / public presence

- 2026-11-25 (studio demo bar, #38, built, not merged): the demo's tall banner becomes the studio's
  slim Demo bar ("← Portfolio", Demo badge, "Sample data", Details) with a push-down drawer holding
  No signal, Reset demo (asks inline) and the way back. README walkthrough step 2 and the bar
  sentence changed; README screenshots still show the old banner. Live demo unchanged until merge.

- 2026-11-24 (LIC-1, not deployed): the Pages build will serve `THIRD_PARTY_NOTICES.md` after the
  next deploy (Chase's go); LIC1-12 checks it then.
- 2026-11-23 (demo hints, in progress): the demo drops its pitch and "Demo:" explainers and opens on
  the crew app's own "Who are you?" screen; a single pulsing dot leads a visitor through clock-in,
  the boss map, the tamper check and No signal. README walkthrough updated; the sign-in screenshot
  is retaken. Live demo unchanged until merge.

- 2026-11-22: README links the new design doc and post-mortem. No change to the demo.
- 2026-11-21: the demo restyled to the studio design system (Paper theme, Atkinson Hyperlegible
  Next, bigger text, sentence-case "Clock in"). Live demo not loaded from the sandbox.
- 2026-11-18: README's "A fair geofence" decision links the new eval report
  (`docs/evals/geofence.md`). An INTAKE block for the case study page is in the review doc; Chase
  pastes it into Product Studio after this merges. No change to the demo itself.
- 2026-10-29: live demo loaded and walked end to end (chaseholroyd.com, latest main). Fixes: a
  shorter demo banner on phones, the message box always on screen, matching hours, no "today"
  under the yesterday sample day.
- 2026-10-28 (M1.10 to M1.14 release run): README and its screenshots match the demo after
  M1.13 (tamper check, "No signal" switch, Week view). Live demo not loaded from the sandbox.
- 2026-10-24 (M1.6, M1.7 night shift): the demo opens with what it is and a "Start here" name,
  never reads a visitor's location, keeps the sample crew in daytime hours, and passes axe on every
  screen; the README now matches what the demo shows, with screenshots.
- Portfolio page: not yet; Product Studio adds the card once the demo passes the recruiter-ready
  bar (`M1.8`).
- Live demo: https://chaseholroyd.com/crew-clock/ (GitHub Pages, deployed by
  `.github/workflows/pages.yml` after CI passes on `main`, demo-only build).
- Demo data: made-up crew (Sam W., Ray T., Jake R., Cody M. and others), jobs and sample
  address-search places, seeded in `js/demo-backend.js`, kept only in the visitor's browser. Job
  pins rounded to 3 decimals. No real people, accounts or keys.
- Studio status: https://github.com/holroydchase-afk/pm-tools/blob/main/STUDIO-STATUS.md
- 2026-10-23 (M1.1, merged): every demo screen gets "Sample data, made-up crew, saved only in
  this browser · Back to chaseholroyd.com"; no AI model downloads in the demo; the demo's address search is local; a stale crew-app session can't carry into
  the demo.
- 2026-10-23: first Pages deploy from `main` (manual run). M0.1 makes every later deploy wait for
  CI and forces demo mode.

## Known limits

- P2 (privacy-security, 2026-10-23): in the crew app, `refreshSession` in an old sync can finish
  after the next person signs in and overwrite their saved session (needs a token close to expiry).
  Needs its own test. Also worth a static test that `sw.js` reads no location and names no hosts.
- iPhones don't sync web apps in the background; the app tells crew to open it when they get
  signal.
- A GPS-spoofing app can still fake a location. Photos, addresses and spot checks cover it.
- AI model downloads have never been tested from a real phone (the build sandbox blocks
  Hugging Face), so those tiers are tested with the model step stubbed.
- The build sandbox reaches chaseholroyd.com (since 2026-10-29) but not the map tile hosts, so the
  live Map's street tiles have never been seen from a session.

## Links

- Setup guide: [docs/SETUP.md](docs/SETUP.md)
- Privacy review: [docs/reviews/2026-10-23-privacy-security.md](docs/reviews/2026-10-23-privacy-security.md)

## Repo best-practices pass (2026-11-25)
- Done: CONTRIBUTING.md CODE_OF_CONDUCT.md SECURITY.md PR-template issue-templates SUPPORT.md README-AI-line codeql(actions, javascript-typescript). Added from the GitHub, Linux Foundation and Syracuse checklists (studio-agents docs/repo-standards.md). Left for this project to review: CHANGELOG.md, THIRD_PARTY_NOTICES, wording of the README AI-use line against the claims register, repo description and topics.
