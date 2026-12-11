# Offer Calc — context for Claude Code

## 1. Purpose and principles
A job-offer calculator, live at https://offer-calc.vercel.app. It works an offer out the way it would pay out: gross pay → after tax →
after rent and local prices → per hour worked, year by year over the stay you expect (1-10 years, default 4), and shows the work
behind every figure.
- **Correctness and a clear methodology matter more than features.** Every figure opens its derivation ("Show the work"), and every
  derivation adds up as displayed.
- **The tool informs the decision and shows its work; you make the call** (v2's D1). It never recommends a job, calls an offer low,
  or gives financial advice.
- **The direction: evaluator-first** (approved 2026-10-15, `docs/v2-plan.md` item 5, B1). Every offer gets its own standalone
  breakdown, the primary view, and the comparison is a layer that appears with two or more offers. **Built** (stops 5A-5C,
  2026-10-15 and 16): one offer is enough, a first visit opens on one sample offer, every offer has its breakdown over its own stay,
  A-1 (its bottom line) to A-7 (the work), and Copy as document copies one offer's breakdown, the comparison or both.
- **No backend, no login.** The engine runs in a Web Worker in the browser; the session is saved in that browser only.

## 2. Current state (2026-11-23)
- **Engine:** complete for v1 (`src/tax`, `src/offer`, `src/col`). Tax law is 2026's, validated against PolicyEngine-US; later
  years are projected from it, except amounts published for them (every federal amount for 2027: the brackets, standard
  deduction, 127, 132(f), 401(k) and HSA limits, and the Social Security wage base).
- **UI:** v1 complete: UI slices 1-8, Copy as document, and v2's step 0 (the bundle trim); v2's item 5, stop 5A (one offer works:
  A-1 pinned, the per-offer worker job, the ledger's "On its own" row, the breakdowns' section, the label rules and their test),
  stop 5B (every offer's A-2 to A-7; L-5 and L-6 folded in and retired, the bridge in A-2) and stop 5C (Copy as document for one
  offer and its choice with two or more, the first visit's single sample, a CSV for every breakdown table); v2's 4a (days off:
  vacation, holidays and sick days set the weeks worked; unused vacation paid on leaving where the employer's state requires it,
  2026-10-19); v2's 4i (an employee stock purchase plan, each lot sold the day it's bought, 2026-10-22); v2's 4j (other benefits,
  taxable or tax-free, and tax-free benefits, the perks among them, on a line of their own, 2026-10-23); v2's 4h (commission, paid
  monthly or quarterly after a lag, with a range, a draw against it and what's paid when you leave, merged 2026-11-06; its review
  stop, section 3); and a flat local income tax, entered under Where you'd live (2026-11-20, from the November audit). How each
  differs from the design: `docs/ui-design.md` §12.
- **The October 2026 audit** (`docs/audit-2026-10.md`): its fixes are merged for spouse wages (C1), Philadelphia's resident tax
  (C2), a later start's days, money before day one and guaranteed bonuses (C3-C5), every derivation footing as displayed (C12-C15),
  recovery from a bad or newer saved session (C22, C23), the tax baselines committed and the grid's checked in CI (T1), the e2e
  shards (T3), the property tests (T4), frozen law for the tests
  (T2), the performance gates (P1-P4), a defaults test that sees what it checks (T5), the hooks linter (H1), CI hygiene and
  `npm audit` in CI (S2; #110), this file (D2, D5, D6), the design docs marked historical (D7), v2's plan brought up to date (D8),
  per hour documented as the code works it out (D1) and the methodology's lines the code didn't bear out (D3); S1: the `main`
  ruleset, and Vercel waiting for the CI checks (2026-11-22); and, on 2026-11-22, L-1's and L-4's values below zero (C17, #107),
  the joint Medicare threshold in A-7 (C18, #108), L-3's city names (C19, #109) and recovery when a chunk or the worker won't load
  (C24, #91 and #111); and, on 2026-11-23, at the user's word to use judgment on what was left: the tax base year as `BASE_YEAR`
  (C28, #113), HUD's rent grown to the start's fiscal year and the data that's due said (C27, #116), PolicyEngine-US named as a
  source (D9, #114), a schedule being worked out at full contrast (P5, #115), axe's needs-review list reviewed (P6, #117), the
  NVDA script's missing steps (D11, #118), the interactions no browser test drove (T7, #119), a pinned clock and WebKit (T9, #120)
  and speed and layout-shift budgets (T6, #121). What's left: P7, the NVDA pass (section 3).
- **The November 2026 audit** (`docs/audit-2026-11.md`, of `main` at `09c2ea6`, 2026-11-10; its table keeps each finding's
  status): fixed in #83-#95, all merged by 2026-11-21, are the IRS's 2027 amounts (N1), tax-free benefits when leaving early (N2),
  pay due after the last day (N3, October's C6), a cliff's own value (N4), one tax figure a year in A-6 and A-7 (N5), an engine error
  with one offer (N6, part of October's C24), the minus zero (N7, October's C16), the flat local tax (N10) and the ESPP after the
  last day (N14); the ranges' order (N8, October's C7) in #97; and the bounds on every amount, rate, list and import, and areas and
  states by own key (N9, the rest of October's C25) in #98. Of its should-fix items, fixed on 2026-11-22: Massachusetts' surtax
  (N26) in #99, breakeven with no tie (N15) in #100, L-4, L-1 and A-3 past year 5 (N16) in #101, whole months, years and days
  (N17) in #102 and commission's problems' names (N18) in #103. What's left: its table; the fix-before-launch items are in
  section 3's checklist.
- **The repository is public on GitHub** (since its creation, 2026-10-07), and stays public: decided 2026-11-22, the user leaving
  it to Claude's judgment, over the 2026-10-08 record of "private until launch" (section 7). The owner's offer's details are out
  of `docs/user-testing.md` since #105 (the November audit's N11).
- **The numbers come from commands, not from this file:** `npm test` (unit tests), `npm run e2e` (Playwright and the scan),
  `npm run check-bundle` (sizes), `npm run lighthouse` (load time), `npm run bench` (engine timings). What they were at each
  milestone is in `docs/history.md`.

## 3. Now
**Ask before starting anything new.** The user is putting the tool, and v2's tester questions, in front of testers; record each
finding in `docs/user-testing.md` as it comes in.

**4h, commission, is merged and live** (stop 4h, pull request #78, merged 2026-11-06; `docs/v2-plan.md`, item 4h, approved on
2026-11-05 at the user's review of pull request #74: D24-D27 as recommended, D24 in the user's words; D28 changed: a recoverable draw
kept or repaid on leaving is an input). Whether that merge was the stop's review is the user's word: ask. Then item 2 (market
benchmarks, as A-8), waiting on testers' answers (`docs/v2-plan.md`, "Questions for testers"). Stops 4a (days off, #70), 4i (the
ESPP, #71) and 4j (other benefits, #72) are approved and live (approved 2026-10-22, 23 and 23). Decisions D16-D23 are recorded in
the plan; at stop 4j the user moved today's perks to the tax-free line too (D22).

v2's item 5 is built (stops 5A-5C, 2026-10-15 and 16), before the testers' answer to its first question ("how many offers did you
actually have?"), at the user's word; record the answer when it comes. After 4h, the plan's order puts item 2 (market benchmarks,
as A-8) next, after the testers' answers to its questions (`docs/v2-plan.md`, "Questions for testers"). 4h came from the owner's own
use (finding 3).

**The audit's other open "fix before v2" item**, which doesn't block the breakdown (`scripts/lib/plan.test.ts` keeps this list,
section 2's and the plan's in step):
- **D4** (data vintages typed in: `docs/data-refresh.md` now lists where): due before BEA's refresh, December to February.

**The November audit's open items** (`docs/audit-2026-11.md`, its table): the fix-before-launch ones are in the pre-launch
checklist (item 4); the should-fix ones (the engine, tax data, commission's UI, the app's robustness, CI hygiene) wait for the user
to pick.

**The next data checks** (`docs/data-refresh.md` has the calendar):
- December: FTB's 2026 amounts for California (the November audit's N27). (Massachusetts' 2026 surtax threshold, $1,107,750, is
  in since 2026-11-22: N26.)
- December to February: BEA's 2025 RPPs, Pub. 15-T, the states' payroll caps, then the base-year move to 2027. Every federal
  amount for 2027 is in `FEDERAL_2027` (Rev. Proc. 2026-35, Notice 2026-66, Rev. Proc. 2026-24 and SSA's wage base), each pinned in
  `test/law.test.ts`.

**Pre-launch checklist** (before the public launch):
1. **Visibility and settings:** public (section 2). `docs/slice-3-plan.md`, "Public-repo prep",
   item 7, has each setting; the ruleset it plans is in place, and Vercel waits for the CI checks before promoting (section 4;
   audit S1 and N12, done 2026-11-22).
2. **Re-run the history scan** (author addresses, secret-shaped strings, sensitive files). Last run 2026-11-22, of 412 commits on
   every ref: GitHub noreply addresses only (the owner's, Dependabot's, GitHub's for web merges); no secret-shaped strings, local
   paths or personal email in any patch or message; no blob over 500 KB; two files ever deleted, both harmless
   (`.claude/launch.json`, `app/src/Warnings.tsx`). The owner's offer's details stay in the history before #105 (N11). Re-run it
   just before launch.
3. **The NVDA walkthrough** (`docs/nvda-walkthrough.md`, about 55 minutes, updated for item 5 and, on 2026-11-23, with D11's
   steps: L-1 loading as you reach it, A-7's tables, Download CSV, the tickmark setting and Print…): the user runs it and sends
   the Speech Viewer log; fix what it finds. With it, a VoiceOver pass on a phone for the offer tabs and the verdict bar.
4. **The audits' "fix before going public" and "fix before launch" items** (their tables): October's P7 (the NVDA pass, item 3);
   none of November's. (C27, C28, T6, T7, T9, D9, D11, P5 and P6 were done 2026-11-23 in #113-#121; C17-C19 were fixed 2026-11-22
   in #107-#109, C24 in #91 and #111, and S2's `npm audit` step in
   #110; S1 and N12, Vercel waiting for CI, were done 2026-11-22 in its settings; N11, the owner's offer, was fixed 2026-11-22 in
   #105; D10, the README's drift, 2026-10-17 with the
   README's refresh; C16, the minus zero, 2026-11-20 in #90; C6, pay due after the last day, 2026-11-20 with commission's like
   case; C7 and N8, the ranges' order, 2026-11-21 in #97; C25 and N9, the bounds on inputs and imports, 2026-11-21 in #98.)
5. **Retake the README's screenshot** if the page has changed since 2026-10-17 (one offer's breakdown, a first visit at 1440 px:
   `.claude/review/readme/shots.e2e.ts`), and check the README and M-4 against the oracle report, and the docs against the code.

## 4. Working agreements
- **Pull requests:** one branch per slice or fix; every change reaches `main` through a pull request. Enforced since 2026-10-15 by
  the repository's `main` ruleset: a pull request, the seven CI checks passing (`check`, `lighthouse`, `e2e` and its four shards) on a
  branch up to date with `main`, no force-push or deletion, no one exempt. So after one pull request merges, bring the next up to
  date (rebase onto `main`) and let CI run again.
  1. `git switch -c <branch>`, commit, `git push -u origin <branch>`;
  2. `gh pr create` (the body ends with the Claude Code line);
  3. CI must pass (`gh pr checks --watch`, or the desktop app's PR monitor);
  4. `gh pr merge --merge --delete-branch`, then `git switch main` and `git pull --ff-only`.

  Before opening it: tests, the typecheck and the hooks linter pass locally (the tests include the grid's baseline, section 8);
  `npm run build` for UI work.
- **Merging to `main` deploys to production** (Vercel). Keep `main` green. Vercel builds each push to `main` at once but promotes
  it to the site only once its commit passes the seven CI checks (the project's Deployment Checks, Settings, Build and Deployment;
  since 2026-11-22). Force Promote, on a deployment's page, skips them.
- **Tests:** hand-check at the edges: the day before and the day of a vest, payout or window end; thresholds; bracket crossings.
  Hand-checked values carry their arithmetic in comments.
- **Review stops:** stop after each slice (or each v2 stop) for review. Engine slices: show the `npm run offers` tables. UI slices:
  light and dark screenshots of the live site, what differs from the design, and the methodology checked against the code (D3).
- **Tax-engine changes:** their own branch, separate commits; after each, tests pass and the 2026 oracle report is unchanged (or
  the difference is explained): section 8.
- **Windows PowerShell 5.1:** pass multi-line commit messages with `git commit -F <file>`; embedded double quotes break native
  argument passing.
- **Live screenshots:** headless Edge (`msedge --headless=new --remote-debugging-port=<port>`) driven over the DevTools protocol with
  Node's built-in WebSocket: screenshots, real key presses, file inputs (`DOM.setFileInputFiles`), downloads. Close it with
  `Browser.close`, then `taskkill /pid <pid> /T /F`: Edge relaunches itself, so `kill()` leaves processes behind.

## 5. Commands
- `npm test`: the unit tests in two vitest projects (`vitest.config.ts`): "law" (`test/law.test.ts`, on the tax law as published)
  and "frozen law" (every other test, on a frozen copy, so a data refresh moves none of them); then the engine's formatting guard
  (`scripts/check-engine.ts`).
- `npm run typecheck`: `tsc -p .` (src and test, no Node types), `tsc -p scripts` (Node types; also `vitest.config.ts` and
  `app/vite.config.ts`), `tsc -p app` (DOM, React), `tsc -p e2e`. Beyond `strict`: no unused locals or parameters, no implicit
  returns, no switch fallthrough, `override` required; the app also `isolatedModules` and `verbatimModuleSyntax`.
- `npm run lint`: ESLint over `app/src` with the react-hooks rules only (`eslint.config.js`): the rules of hooks and every
  dependency list. A disable comment that disables nothing is an error. Babel's parser, since TypeScript 7 has no JavaScript API for
  typescript-eslint's. `scripts/lib/lint.test.ts` runs it in `npm test` too.
- `npm run fuzz`: the property tests (`app/src/properties.test.ts`, `display.test.ts`) on a random seed at ten times `npm test`'s
  runs, shrinking each counterexample; it prints the seed (`FUZZ_SEED=<seed> npm run fuzz` replays it). CI runs it nightly.
- `npm run dev` / `build` / `preview`: the app (Vite, `app/vite.config.ts`), built to `dist/`.
- `npm run check-bundle` (after a build): the main thread, a quick-mode visit, against 120 kB gzip in one chunk; what the worker
  loads before its first answer (its script and every chunk that imports statically) against 75 kB gzip; the stylesheet, and what
  the worker loads on first use, reported (`scripts/lib/bundle.ts`).
- `npm run lighthouse [-- <url>]` (after a build): Lighthouse's mobile profile, a warm-up and five runs. Fails on a median LCP over
  2.5 s, CLS over 0.02 or TBT over 200 ms, or a run that shows no answer (A-1 on a first visit, or the verdict); reports the time to the first answer (observed, not
  budgeted). Needs Chrome or `CHROME_PATH` (Edge on Windows). The median LCP's run's report goes to `.lighthouse/report.html`.
  `npm run lighthouse -- --fonts-late [ms]`: the late-fonts pass, three runs with the web fonts held back (1.5 s), so the page paints
  in the fallback fonts first; it gates only CLS (the swap mustn't move text). CI runs both.
- `npm run e2e` (after a build): Playwright on the production build, served as Vercel serves it (`scripts/serve-dist.ts`, port
  4180): the accessibility scan, then the smoke, keyboard, budget and phone/tablet tests. Every test runs on a pinned date
  (`e2e/lib/fixtures.ts`, 2026-11-23 noon) but the first visit, which runs on the real one. Locally it drives the installed Edge; CI
  runs Chromium in four shards, and in a job of its own, "e2e (WebKit)", the phone tests on WebKit (`phone-webkit`, on where
  `E2E_WEBKIT` is set; not a required check, so a slow install can't hold up a merge). One project:
  `npm run e2e -- --project=phone-dark`. Don't pass `--reporter` (it drops the scan's).
  Reports: `.a11y/report.md`, `.playwright/report/`.
- `npm run grid`: the tax engine over the oracle's grid, to `grid_ts.json` (git-ignored), the oracle's input. `test/grid.test.ts`
  checks the same rows, and more, against the committed baseline in every `npm test`; `npx vitest run test/grid.test.ts -u`
  updates it (section 8).
- `npm run oracle`: the grid against PolicyEngine-US, 2026, about 3-4 minutes, in the locked `.venv` (`docs/data-refresh.md`). It
  rewrites the committed report, `test/baselines/oracle-2026.json`, so `git diff` shows what moved.
- `npm run offers`: the sample offers' tables, with FMR and BEA-derived rent estimates.
- `npm run bench`: engine timings on the samples (median of warm runs); compare branches side by side.
- `npm run fetch-rpp`, `npm run fetch-fmr [-- <FY>] [--file <xlsx>]`: refresh BEA's RPPs and HUD's FMRs, then the engine's tables
  and the city list (`docs/data-refresh.md`). `npm run build-tables` redoes the engine's tables from the files as fetched, then the
  city list; `npm run build-cities`, the city list alone.

## 6. Conventions
**The engine** (`src/tax`, `src/offer`, `src/col`):
- Pure functions, no I/O, runs in the browser. "Today" is always passed in (`valuationDate`), never read from the clock.
- It returns numbers and codes, never formatted text: events carry a `detail`; warnings and assumptions are `{ code, params }`.
  Words go in `src/format`. The guard (`scripts/check-engine.ts`) fails on `toLocaleString`, `Intl` or an import from `src/format`.
- Round only at output (`round2`); internal sums stay unrounded.
- Every parameter carries a source comment. Laws newer than the Tax Foundation's Feb-2026 table are marked `OVERRIDE:` with the
  bill or statute. Schedules are `[lowerBound, rate]`; a 0% first band means "rate starts above X".
- Engine functions take `TaxParams` as an argument: never import `*_2026` constants into `federal.ts`, `state.ts` or `local.ts`.
  State quirks live in `state.ts` under the state's `special` key, data in `params/`; `state.ts`' hardcoded thresholds are 2026
  law, wrapped in `ix()` only if the state sets `indexed.specialThresholds`.
- A state amount changes in projected years only through an explicit, sourced flag: `indexed` (the state indexes it by statute) or
  a federal link (`stdDeductionIsFederal`, `wageCap: "ssWageBase"`). Unverified means held flat. To upgrade a state, add `indexed`
  with the statute and a hand-checked projected-year test (as CA's in `params.test.ts`).
- An amount published for a later year goes in that year's file, listed in `params/enacted.ts`; never in a test's expected value
  except `test/law.test.ts`.
- No misleading defaults: raises, price growth, refreshers and the savings rate default to 0, shown in the assumptions. The engine
  has no default inflation; the offer model defaults to 2.5%, shown.
- A feature only some offers have is an optional module (`src/offer/optional.ts`: the ESPP's and commission's): the engine reaches it
  through `optional(name)`, never an import, so the worker can load it on first use; an offer whose module isn't loaded throws.
  `index.ts` provides every one for scripts and tests (`test/setup.ts`). A new one goes in `OptionalModules` and `needs`, `index.ts`
  and the worker's `modules`; `imports.test.ts` fails if another engine module imports it.
- Generated data isn't edited by hand: `src/col/rpp.json` and `fmr.json` (the record, as fetched: BEA's five components, HUD's five
  sizes), `rpp.engine.json` and `fmr.engine.json` (the engine's tables: the fields of the record it reads, all items and housing and
  the 1-bedroom rent, and all it imports; `scripts/lib/tables.ts`), and `cities.json`. A test fails if the engine's tables or the city
  list are stale. A field the engine starts to read goes in `tables.ts` first.

**The app:**
- **Bundles** (`npm run check-bundle` and `scripts/lib/imports.test.ts` check each):
  - The main thread holds no engine values: only the worker holds the engine and the BEA and HUD tables. Type imports are fine;
    the pure-data exceptions are `src/col/cities.ts`, `src/samples.ts` and `src/offer/presets.ts`. Message types and `rentKey` live
    in `app/src/protocol.ts`; never import a value from `engine.worker.ts`, `compute.ts` or `slowJobs.ts`.
  - The main thread is one chunk. Rolldown splits a module shared by the main chunk and a lazy chunk into a chunk of its own, which
    every visit then preloads (1-2 kB gzip). So: a lazy schedule imports `figures.tsx`, never `Tickmarks.tsx`; `figures.tsx`
    reaches neither `react-dom` nor `metrics.ts` at run time; `help.ts` reaches no React; a component that a lazy chunk and the
    main chunk would both import goes in an existing main-thread module (as `CsvButton` lives in `figures.tsx`).
  - New code loads on first use (`app/src/lazy.ts`, or a schedule's `useLoadNear`); new data loads where it's used (the worker, or a
    same-origin fetch), never in a JavaScript chunk. v2's rule: at most 0.5 kB gzip more on the main thread per item. A detailed-mode
    input's default registers when detailed mode or the derivations load (`detailedDefaults.ts`, as `helpText.ts` adds its help), not
    in `defaults.ts`, unless the main thread reads it first.
  - What can't show before the worker's first answer loads beside it, once the first contentful paint is recorded
    (`useLoadAfterPaint`, `lazy.ts`): the breakdowns (`Breakdown.tsx`, A-1, the "On its own" row, the one-offer bars; `ownSlots`
    places them, so `App.tsx` stays light) and the lead's verdict (`LeadVerdict.tsx`).
    Neither imports `Lead.tsx` (it imports `Tickmarks.tsx`: the main chunk split when one did), so the problems list reaches A-1 as a
    node from `App.tsx`.
  - The breakdowns' parts, A-2 to A-7 (`BreakdownParts.tsx`), are one chunk, loaded as you scroll toward them through
    `partsModule`, which lives in `Breakdown.tsx`: from `Later.tsx`, which `Breakdown.tsx` can't import, it split `text.ts` and
    `ui.tsx` off the main chunk.
  - Which lazy chunks import a main-thread module moves Rolldown's chunking, not only what's new: `LeadVerdict.tsx` imports
    `metrics.ts` at run time (`basisPhrase`) and `verdict.ts` doesn't. Without the first, `prices.ts` and the city list split off the
    main chunk; with the second, `model.ts`, `protocol.ts` and `text.ts` did (2026-10-16). `npm run check-bundle` catches either.
  - The worker's first answer waits for its script and every chunk it imports statically, all counted against 75 kB; the rest loads
    on first use, reported (`engine.worker.ts`): the slow jobs (`slowJobs.ts`, with `leave.ts`, `breakeven.ts` and `cliffs.ts`, which
    only they use) on the first slow request, and each optional module on the first request with an offer that has one. A lazy
    chunk imports what it shares from the worker's script, already loaded. Engine code only the slow jobs use goes in a module of its
    own (as `leave.ts`), or it stays in the first answer's script. 74.14 kB before the split, 70.07 after (2026-11-06).
  - The worker's BEA and HUD tables are the engine's (`rpp.engine.json`, `fmr.engine.json`): only the fields it reads, every row.
    70.07 kB before, 57.05 after (2026-11-09).
- **The year figures as shown:** every figure is rounded once, where it's worked out, and a subtotal is the sum of the rounded items
  above it, so every column adds up as displayed and a figure shown in two places is one figure (`footing.ts`). Every Show the work
  foots as displayed exactly (`footsAsDisplayed`); a present value's total stays the engine's, with one line taking the rounding
  (`shownPv`); "a month" is the gap as shown ÷ the annuity factor as shown, rounded once (`monthOf`); per hour is the window's total as
  reported ÷ its hours as reported, rounded once (`project.ts`). Apply this to anything new that adds up, CSV and the copied
  document included; don't change it without the user.
- **Tickmarks:** every figure is a button with a tickmark kind, a methodology section and a derivation (`metrics.test.ts`); every
  default shows as a real value with a `D` tickmark, every estimate with an `E`.
- **Hooks:** every dependency list is complete (`npm run lint`). One left out on purpose has `// eslint-disable-next-line
  react-hooks/exhaustive-deps` with its reason above it: today a job or request compared by value (its key), and A-7's tables,
  memoized over `words`, a key kept by hand (`TheWork.tsx`).
- **Inputs:** every input has its hint, its ⓘ help and "How this is used →" (`help.ts`; `help.test.ts` fails on one without); a
  default with its `D` and its reason, or a blank where that was decided (`defaults.ts`; `defaults.test.ts` checks each against the
  engine); its problems at the field (`validateOffer`, in the worker). While any input has a problem, the results are the last valid
  ones, said so in the lead with "Fix it". Ranges are opt-in ("+ range") and run one way: bear <= base <= bull, weekly hours
  bear >= base >= bull (the bear case works the most; `caseOrder`, the user's word, 2026-11-21). Every amount is at most $100
  million, a rate of change 100% a year, a list 120 rows, a number of months, years or days after the start 10 years' worth (the
  longest stay), and an import 1 MB (`MAX_AMOUNT` and the rest in `validate.ts` and
  `exchange.ts`; About you's wages, which no validator sees, through `NumberInput`'s `max`). A 401(k) or health plan is not
  entered (not counted), entered, or none; a cost or benefit counted for some offers but not others is named under the verdict. Per
  hour shows only when every offer has hours.
- **Type:** Atkinson Hyperlegible Next for text and figures, `font-variant-numeric: tabular-nums` wherever numbers align
  (proportional on the hero number); Atkinson Hyperlegible Mono only for formulas and derivations. Each has a size-matched local
  fallback (`styles.css`: Arial or its metric twins, Courier New or its twins, scaled to Atkinson's widths and given its ascent and
  descent), so text doesn't move when the web fonts swap in; the late-fonts pass checks it. A change of font redoes the numbers.
- **Colors:** offer colors (cobalt, berry, bronze) are for marks and rules only; text stays ink. Each offer keeps its letter and
  color for life. Tokens and their validation: `docs/ui-design.md` §9; re-run the dataviz validator if a color changes.
- **Samples:** `src/samples.ts` keeps fixed dates (start 2026-07-13) for the table script and tests; the app moves them forward by
  whole years to start on or after today, so present values are from today. They're stamped illustrative wherever they appear. A
  first visit (and "Delete all data") is sample A on its own; "See a sample comparison" and the footer's "Reload the samples" load
  all three. The banner under the masthead says so, with "Start with my offer".
- **Today:** the app passes the user's local date as `valuationDate`. From the day a data release is due and not in (`dataDue`,
  `src/col/cities.ts`: HUD's next year Oct 1, BEA's prices and the next tax year by Mar 1), the footer says so (audit C27).
- **Words:** labels follow "Prices in" (`app/src/prices.ts`). Under v2's B13, every rate and share states its period ("a month over
  your stay", "of its 2027 pay"), and under condition 1 every figure names its dollars: after rent the place's, "$" before rent and
  prices; an offer's own city's dollars only inside its breakdown (`docs/v2-plan.md`, item 5's conditions). Where it's said:
  - **tables, column heads and figure labels** (accessible names, Show the work, CSV headers) in the compact style: "U.S.-avg
    $7,196", "New York $6,671";
  - **sentences** (the verdict, the bottom line, the document's paragraphs, the live region) once, in words, the figures without it:
    "C leaves you about $507 a month more than A over your stay, after rent, in U.S.-average dollars" (`basisSaid`, `verdict.ts`;
    the user's amendment, 2026-10-16).

  `labels.test.ts` checks every figure the app renders, each sentence, the CSVs and the document; a new figure needs its entry in
  its `expectOf`.
- **Accessibility:** WCAG 2.2 A and AA, checked by the scan in every state (`e2e/a11y.e2e.ts`); an exception needs a rule, a
  selector and a reason in `test/a11y-exceptions.json` (none today). What axe can't decide (its "needs review") is checked by a
  person and recorded in `test/a11y-reviewed.json` (audit P6, 2026-11-23), resting on the tokens' contrast
  (`scripts/lib/contrast.test.ts`); the report marks a kind not in it "not reviewed yet". Behaviors to keep:
  - the verdict is announced in one polite live region (`#verdict-live`), one sentence a second after the last result, only when
    it changes, never on the first load;
  - a chart is a keyboard slider over its axis (L-1's years, L-4's last day), its value text naming every offer; the drawn tooltip
    is hidden from screen readers;
  - the theme switch is native radios; the other two-way switches are `aria-pressed` buttons;
  - focus comes back where it was: Escape from Show the work, a city picked, an offer removed (to the tab shown, or the Offers
    heading);
  - the sticky verdict bars never hide the focused element (WCAG 2.4.11: scroll padding, `useFocusClearOfBars`, and the phone's bar
    hides while the keyboard is up);
  - lone tickmarks are 24 × 24 px boxes (WCAG 2.5.8); "⚠ Last valid results" keeps full contrast, and so does a schedule being
    worked out: its text turns graphite (8.2:1 light, 9.2:1 dark) with "Updating…" in its head, never faded (audit P5, decided
    2026-11-23 at the user's word to use judgment); the scan checks every schedule held in that state.
- **Out of the page:**
  - Print… lays the page out as a 680 px column, loads every schedule and waits for it; Ctrl+P prints what's loaded. A is solid, B
    dashed, C dotted.
  - A CSV writes each figure as shown, as a plain number, with its tickmark beside it: UTF-8 with a BOM, CRLF, samples flagged on
    line 1, and a text cell starting with `=`, `+`, `-`, `@`, a tab or a CR gets a leading `'`. L-1's and L-2's table views have
    one, and every table in a breakdown (A-2's two, A-3, A-5, A-6, A-7's four), built from the rows the part draws.
  - Copy as document is one document model with two renderers (HTML with inline styles, text within 80 columns); every table foots
    as displayed and every calculation it states is in `worked`, checked. Its choice, under the masthead as Print…'s: a breakdown in
    summary (the default with one offer: the bottom line, where the money goes, pay by year, the key terms and the bad case, about
    2 pages) or in full detail (every payment and cliff, leaving early, the benefits and tax by year); with two or more offers, the
    comparison (their default) or both too. Copy writes a `ClipboardItem` of promises at once, for Safari.
- **Saved state:** this browser's localStorage only. A session the page can't show gets the error boundary's way out (`Recovery.tsx`:
  download what's saved, start again, reload); a session from a newer schema is never saved over; an unreadable one is set aside
  under `offer-calc:backup`. A chunk that won't load (`vite:preloadError`: a tab left open across a deploy) saves the session at
  once and reloads the page, not again within a minute (`reloadForChunk`, `lazy.ts`); a lazy module that failed loads again on
  the next try; a worker that won't load ends "Updating…" with `NOT_LOADED` (audit C24).
- **Files:** on Windows, names that differ only in case collide (`work.ts` and `Work.tsx`): `cases.ts` and `Risk.tsx`, `metrics.ts`
  and `Tickmarks.tsx` are named apart on purpose.

## 7. Settled decisions (don't relitigate without the user)
**Time and tax attribution**
- **Dated events:** every payment or vest is a dated event. Tax is per calendar year, cash basis. Events regroup into employment
  years for display and into the comparison window for totals, so all views reconcile.
- **Employment years:** year n = [start + (n-1) years, start + n years). Accrued pay belongs to the year of its first day; a payment
  dated exactly on an anniversary counts toward the year just ended (a 12-month cliff vest is year-1 pay).
- **Extra-tax attribution:** an offer's tax for a calendar year = household tax with the offer minus without it (other wages, the
  spouse's wages), spread over that year's payments pro rata by gross.
- **Monthly accrual:** salary earns 1/12 of the annual rate per calendar month; a partial month earns days worked ÷ days in month; a
  mid-month rate change splits the month by days.
- **Projected tax law:** `paramsForYear(year, { inflation })`. Inflation indexes tax law and is the default rent growth; it never
  moves pay (raises and promotions do). A federal amount published for a later year (`ENACTED`) is used as published in its year,
  at any inflation, and later years scale from it; everything else scales from 2026.

**Scenarios, present value and comparisons**
- **Scenarios:** bear, base and bull are joint scenarios, not percentiles: each sets every uncertain input at once (bonus, raise,
  price growth, refresher size, which promotions happen).
- **Present value:** each event's after-tax cash is discounted by (1 + r)^-((date - valuationDate) / 365.25), r = 5% nominal by
  default.
- **Comparison window:** the earliest start + the stay. A later start counts as lost pay, exactly its days: accrued pay, benefits
  and rent are cut at the window's edges as at anniversaries. A payment before the start date counts from the start date, taxed
  when it's paid. The engine defaults to 5 years; the UI's stay to 4.
- **Stay length:** a stay of N years is the window, not a leave date: pay after it isn't counted, and its last calendar year is taxed
  as though you kept earning through December. Clawbacks from leaving belong to the leave-date sweep (L-4).
- **A breakdown's stay** (v2 item 5, B3, built at 5A): its own start, so adding an offer never changes another's breakdown (the
  worker projects each offer over its own stay, remembered by its inputs; the comparison takes that projection where an offer starts
  on its first day). The step from a breakdown to the comparison's window, where starts differ, is 5B's.
- **Per month:** a present-value gap restated as the level month-end amount over the window with the same present value. A lead
  under 3% of the leader's value is a close call.
- **Per hour:** the after-rent total, nominal, ÷ hours worked in the window, when every offer has a city (always, in the app); total
  rewards otherwise (`perHourOf`, `compare.ts`).
- **Breakeven:** bisection to the cent on base-scenario present value, on after-tax comp, total rewards or the after-rent total.
  "alreadyAhead" (B leads even at $0), "notInWindow" (the lever pays nothing inside the window) and "outOfReach" (B trails with
  $100M more, `MAX_AMOUNT`) are outcomes, not errors; `aheadBy` is always given.
- **Cliffs:** dated by the first last day that keeps them, by the leave-date rules. `cliffValue` taxes payments at that year's
  average offer rate in the stay-until-the-cliff projection.
- **Quoted total compensation:** the offer-letter view; it excludes refreshers, proration, payout lag and vest snapping.

**Cash measures and benefits**
- **After-tax comp** (cash basis) = gross − tax − your health premiums (premiums are a cost, not pay). **Take-home** = after-tax comp
  − your 401(k) − your HSA. **Total rewards** = after-tax comp + vested employer 401(k) + perks − out-of-pocket + employer HSA. Your
  deferrals count at face value.
- **Leave date:** the last day worked, inclusive; it cuts off every stream. Bonuses unpaid by then are forfeited
  (`mustBeEmployedOnPayDate`, default true; false prorates).
- **Days off** (v2's 4a, D14 and D16-D19): weeks worked = 52 − (vacation + holidays + sick days) ÷ 5, at 11, 8 and 0 by default (BLS).
  Vacation given beyond what you'd take banks, accrued and used evenly, up to a cap; a leave date pays it at the salary that day ÷
  260, as supplemental wages on the last day, where the employer's state's law requires it (`VACATION_PAYOUT_STATES`) or the offer's
  policy does. Unlimited banks nothing. A stay's end pays nothing.
- **Other benefits** (v2's 4j, D22, D23): each a name, a yearly amount and taxable or tax-free, accrued a twelfth a month while
  employed. Taxable ones are pay with salary (component `benefit`): income tax and FICA, withheld with each paycheck, not 401(k),
  ESPP or bonus pay. Tax-free ones count at face value as the perks do (kind `otherBenefit`), as entered: the tool can't check an
  exclusion, and A-6 names each. Tax-free benefits, the perks among them (the user's word at stop 4j), aren't "saved": A-1 shows them on
  a line of their own (to spend + saved + tax-free benefits = the total, `taxFree` in the after-rent totals), the bridge's month
  likewise, and A-2 lists them by name outside the $100. Not entered, entered as none, or entered, for the comparability note.
- **ESPP** (v2's 4i, D20): an IRC 423 plan; each lot is sold the day it's bought ("Holding shares after purchase is an investment
  decision and isn't modeled."), so no capital gains. Each eligible paycheck puts its percent aside, after tax; offerings run back to
  back from the plan's date, joined at the first starting on or after your start (or "eligible from"); a purchase buys at the discount
  off the purchase day's price, or with a lookback the lower of the offering's first day's and the purchase day's, within $25,000 a
  calendar year at first-day value (an offering accrues each year it's outstanding, used earliest first); what's over comes back at
  the purchase. The gain is pay that day: wages for income tax, not FICA (`statutoryOptionIncome`), nothing withheld. Money in the
  plan is out of take-home, at face value in the after-rent total; A-2 shows it as its own share ("in the ESPP"), not in "saved", and
  A-1's saved leaves it out (over the stay it's in "to spend": it comes back). Leaving before a purchase gives it back that day, and
  pay after the last day (commission paid later, a prorated bonus) puts nothing in; each purchase date is a cliff. The share price
  follows the equity's growth.
- **Commission** (v2's 4h, D24-D28): an amount a year (a range sets bear and bull) or by employment year, earned a twelfth each calendar
  month while employed, a part month by its days; each calendar month or quarter is paid the days after it ends that you enter (both
  required, no default), as one payment: what it earned less the draws paid for it, never below zero (`commission.ts`). A draw is paid
  with salary for its months: guaranteed, a floor; recoverable, a balance later commission pays down, oldest draws first. Leaving: by
  default commission earned to the last day is paid on its usual date; "only if employed on the payout date" forfeits it, each payout a
  cliff; a recoverable draw's balance is kept (`D`) or repaid on the last day as a clawback. Payouts are supplemental wages, withheld at
  22% (with no salary or draw, as a month's regular pay); a draw is regular wages. The letter's figure is the expected amount; the 401(k)'s
  and ESPP's "salary and bonus" counts it.
- **Clawbacks:** cleared once the last day is the day before clock start + months; prorated by completed months by default
  (`per: "day"` optional); gross repaid by default. In the same calendar year the wages are reversed, exactly; in a later year, an
  IRC 1341 credit, federal only, over $3,000, and FICA isn't refunded.
- **401(k):** the 402(g) limit per calendar year; the match per paycheck on the actual deferral rate, no true-up. Vesting service is
  `elapsedTime` (default: a year completes by working through the day before the anniversary) or `planYearHours` (a calendar year
  with 1,000+ hours counts from the day the 1,000th hour is worked, 29 CFR 2530.200b-1).

**Cost of living**
- **BEA RPPs:** never adjust gross pay. Take-home − savings − rent = local non-housing money, × reference ÷ area non-housing RPP =
  discretionary income after rent in reference dollars ("Prices in": the U.S. average by default, or a city whose own factor is 1).
- **Non-housing RPP:** (all items − 0.16 × housing) ÷ 0.84; 16% is housing rents' share of BEA's PCE-based weights (BEA SCB, March
  2022). RPP components are on the U.S. all-items scale (U.S. housing is 100.629), so always use ratios to a reference row.
- **Rent:** the rent entered per offer. Left blank: HUD's Fair Market Rent for the metro, 1 bedroom (the FMR area holding most of
  the metro's 2024 population, in your residence state if any is); only where there's no FMR (BEA state nonmetro portions), an anchor
  rent (the U.S. median gross rent, $1,487, ACS 2024) × the housing RPP ratio. It's the first lease year's rent; the lease starts on
  the start date and rises by `rentGrowth` (default: inflation) at each anniversary. HUD's figure is for its fiscal year (October
  to September): a start in a later one grows it by `rentGrowth`, once for each fiscal year between (`estimateRentAt`; audit C27,
  2026-11-23); the BEA-derived estimate isn't grown. The worker's estimates are keyed by place, state, start and growth
  (`rentKey`), so the ledger and the projection show one figure.
- **The after-rent total** (`colAdjustedTotal`): spending money is local, saved money isn't. Converted through the non-housing
  factor: discretionary income after rent, less expected out-of-pocket health costs. At face value: planned savings, your 401(k)
  and HSA, vested employer 401(k), employer HSA, perks. Check: it equals total rewards − rent + (factor − 1) × (local non-housing −
  out-of-pocket).

**Product and project**
- **Repo visibility:** public, decided 2026-11-22 (the user left it to Claude's judgment), over the 2026-10-08 record of "private
  until launch": no stars, forks or watchers yet; a private repository's ruleset needs a paid GitHub plan; the README shows the
  source for review. The owner's own details stay out of the docs (the November audit's N11).
- **No LICENSE:** "© 2026 Owen Chapman. All rights reserved. Source shown for review only." (README; the footer has the first
  sentence.)
- **Budgets:** the main thread 120 kB gzip, with Lighthouse holding LCP at 2.5 s (kilobytes are the proxy, LCP the outcome);
  Lighthouse from the `lighthouse` package, not `@lhci/cli` (which pins Lighthouse 12.6, with npm advisories).
- **v2's decisions** (D1-D28, B1-B13) are in `docs/v2-plan.md`; D1, D14, D16-D23 (2026-10-19: D20 and D22 as the user changed them,
  D21 moot), D24-D28 (2026-11-05: D24 in the user's words, D28 as the user changed it) and B1-B13 are approved, the rest stand as
  recommended.

## 8. The validation gate (after any tax change)
1. `npm test`: hand-checked values, and the frozen-law tests unchanged. Among them, in CI too, the grid's baseline
   (`test/grid.test.ts`): the engine over the oracle's grid, 2027 and 2030 in four states, and Philadelphia, against
   `test/baselines/grid-2026.json`. It moves only with 2026's law or with how a later year is projected: a data refresh moves none
   of it (it runs on the frozen law). A change meant to move it updates it (`npx vitest run test/grid.test.ts -u`), and the pull
   request explains the diff; a change to its `grid` rows is one the oracle can show.
2. `npm run oracle`: our engine and PolicyEngine-US 2.30.3 over $40k-$320k, every state, single and joint, 2026 only (projected
   years are `test/params.test.ts`'s and the grid baseline's). It rewrites the committed report: `git diff` shows it unchanged, or
   the pull request explains each difference.
   - **Baseline** (`test/baselines/oracle-2026.json`: taken 2026-10-12, the same report on 2026-10-15 and 2026-11-09, committed
     2026-11-10): FICA exact; state payroll taxes within $0.01; NYC within $0.48 (−$0.48 single, −$0.06 joint at every income).
   - **Federal income tax, single, $60k-$200k:** 50 of 51 within $5 (Alaska is lower: its dividend, a known gap).
   - **State income tax, single, $60k-$200k:** 42 of 51 within $5, 44 within $6; the 7 over $10 are VT, CO, ND, OR, CT, AR and MO,
     each in the known gaps. A new state over $10 is a regression.
   - The report prints whole dollars; read cents from `test/baselines/oracle-2026.json` (audit S5).
   - M-4 and the README quote these figures: update them with the baseline.

**Intentional differences from PolicyEngine** (don't "fix"):
- SALT: PolicyEngine deducts estimated withholding; we deduct state and local tax owed (a steady-state W-2 assumption). It explains
  most federal gaps for itemizers in NY, CT and DC.
- The itemizing choice minimizes federal + state + local tax, so it can flip differently near the threshold (single points: DC $240k,
  VA $300k, GA $300k+).
- MO's federal-tax deduction tiers include their upper bound (RSMo 143.171.2 puts exactly $100,000 in the 15% tier; PolicyEngine
  applies 5%): −$62 single, −$36 joint at $100k only.
- Data from PolicyEngine-US: state payroll parameters and nine of the eleven `OVERRIDE:`s were copied from it (all but MA's and
  SC's), and Arizona's standard deduction, so agreement there is circular (audit D9). The README, M-4 and M-11 say so.

## 9. Code map
**The engine** (`src/`):
- `tax/`: `index.ts` (`computeTaxes`); `federal.ts`, `state.ts` (the states, and their `special` rules), `local.ts` (NYC,
  Philadelphia, a flat local rate); `schedule.ts`, `types.ts`.
- `tax/params/`: `index.ts` (`paramsForYear`, `saltForYear`, `BASE_YEAR`), `federal2026.ts`, `states2026.ts`, `local2026.ts`;
  `federal2027.ts` (amounts published for 2027 so far) and `enacted.ts` (`ENACTED`, the list of them by year).
- `offer/`: `types.ts` (authoritative over `docs/offer-model.md`); `index.ts` (the engine in full, its optional modules provided);
  `project.ts` (`projectScenario`); `leave.ts` (the leave-date sweeps, `keptIfLeaving`); `compare.ts` (`compareOffers`,
  `comparisonWindow`, `rentFlipFrom`, `horizonSweep`, annuity terms); `breakeven.ts` (`breakeven`/`breakevenSteps`, `rentFlip`);
  `optional.ts` (the optional modules: `optional`, `provide`, `needs`); `cliffs.ts`; `withholding.ts` (`withholdingShortfall`); `validate.ts` (`validateOffer`: problems
  as codes and paths); `streams.ts` (salary, bonus, cash); `vesting.ts`; `presets.ts` (the vesting presets, main-thread safe);
  `clawback.ts`; `benefits.ts` (401(k), health, perks); `timeOff.ts` (days off and weeks worked, the vacation-payout states, the
  payout rule); `espp.ts` (an ESPP's contributions, purchases, the $25,000 limit and refunds); `commission.ts` (commission's draws,
  payouts and a recoverable draw's balance); other benefits' streams are in
  `benefits.ts` (`otherBenefitStreams`); `location.ts` (the convenience-of-employer rule); `dates.ts` (civil dates as UTC day numbers).
- `col/`: `index.ts` (BEA RPPs, `rpp.engine.json`), `rent.ts` (HUD FMRs, `fmr.engine.json`, and the fallback), `cities.ts` (the
  slim city list, `cities.json`, for the main thread); `rpp.json` and `fmr.json`, the record those tables are taken from
  (`scripts/build-tables.ts`).
- `format/`: the words for the engine's numbers and codes (`numbers`, `issues`, `schedule`, `warnings`). Not part of the engine.
- `samples.ts`: the three sample offers (illustrative), shared by the scripts, the tests and the app.

**The app** (`app/src/`), by schedule:

| Schedule | Component | View model | Unit tests |
|---|---|---|---|
| A-1, an offer's bottom line, and the "On its own" row | `Breakdown.tsx` | `breakdownModel.ts` | `breakdown.test.ts` |
| A-2 to A-6: where the money goes (and the bridge), pay by year, terms, benefits, tax and warnings | `BreakdownParts.tsx` | `partsModel.ts`, `byYearModel.ts` (the bridge), `leaveModel.ts`, `warningKinds.ts`, `warningAt.ts`, `warningWords.ts` | `parts.test.ts`, `l5.test.ts`, `l6.test.ts` |
| A-7, the work | `TheWork.tsx` | `workpaper.ts` | `l6.test.ts` |
| L, the verdict | `Lead.tsx`, `LeadVerdict.tsx` | `verdict.ts` | `metrics.test.ts` |
| L-1, by year | `ByYear.tsx` | `byYearModel.ts`, `footing.ts` | `metrics.test.ts`, `l6.test.ts` |
| L-2, if things go badly | `Risk.tsx` | `cases.ts` | `metrics.test.ts` |
| L-3, what it would take | `Breakeven.tsx` | `breakevenModel.ts` | `l3.test.ts` |
| L-4, leaving early | `Leaving.tsx` | `leaveModel.ts` | `leave.test.ts` |

L-5 and L-6 retired at stop 5B (B8): each offer's warnings are in its A-6, its tables in its A-7; their tests keep their names.

- **Page:** `main.tsx`, `App.tsx` (routes `#/`, `#/method`, `#/data`; print; Copy as document's button), `Recovery.tsx` (the error
  boundary), `About.tsx` (About you), `Ledger.tsx` (the offers' inputs, the phone's tabs, the foot row's slot), `Later.tsx` (the
  breakdowns and the verdict, loaded once the page has first painted; L-1 to L-4, each loaded as you scroll toward it), `Methodology.tsx` (`#/method`, M-1
  to M-13), `Data.tsx` (`#/data`: export, import, delete).
- **Inputs:** `fields.tsx`, `rows.tsx` (quick mode), `Detailed.tsx`, `editors.tsx`, `controls.tsx` (detailed mode); `help.ts`,
  `quickHelp.ts`, `helpText.ts` (each field's name and help); `defaults.ts` (the defaults registry), `detailedDefaults.ts` (the
  defaults only detailed mode and the derivations read); `timeOffWords.ts` (days off and unused vacation in words); `summary.ts`; `presets.ts`;
  `comparability.ts` (a cost counted for some offers but not others).
- **State:** `model.ts` (the offer draft ↔ `OfferInput`, the samples), `session.ts` (the session, schema 3, in localStorage under
  `offer-calc:v1`), `exchange.ts` (JSON export and import).
- **The worker:** `engine.worker.ts` (what each request waits to load), `compute.ts` (the fast lane: per edit; each offer's breakdown,
  remembered by its inputs, and with two or more the comparison), `slowJobs.ts` (L-3's and L-4's jobs, A-4's cliffs, A-7's payments;
  loaded on first use), `jobs.ts` (the two lanes, and loading on first use in order), `protocol.ts` (messages), `useEngine.ts`
  (debounced 200 ms, stale results dropped).
- **Show the work:** `figures.tsx` (`Fig`, `TickButton`, `CsvButton`), `Tickmarks.tsx` (`WorkProvider`, the popover), `metrics.ts`
  (metric ids, tickmark kinds, the rent note), `derive.ts` (the derivations, loaded on first use), `sections.ts` (methodology ids).
- **Out of the page:** `copyDoc.ts` (Copy as document: the comparison, one offer's breakdown, or both), `csv.ts`, `print.ts`, each
  loaded on first use.
- **Shared:** `ui.tsx` (stamps, tickmark legend, contexts), `text.ts` (money and dates as shown), `prices.ts` ("Prices in" and its
  words), `media.ts` (widths, the phone keyboard, focus clear of the sticky bars), `axes.ts`, `lazy.ts`, `styles.css`.
- **Tests only:** `testing.ts`, `arbitrary.ts` (the property tests' generators).

**The tests, and what each guards** (`app/src`, unless named):
- the engine: `test/offer.test.ts` (hand-worked projections), `test/tax.test.ts`, `test/params.test.ts` (projection mechanics),
  `test/validate.test.ts` (each problem at its path), `test/law.test.ts` (the law as published), `test/optional.test.ts` (an
  offer is never projected without its optional module), `test/grid.test.ts` (every state's tax over the oracle's grid, a few
  projected years and Philadelphia, against `test/baselines/grid-2026.json`);
- every figure on the page: `metrics.test.ts` (each tickmark's kind, section and derivation; the hero and the bridge against the
  design's worked examples), `l6.test.ts` (A-7, L-1 and the bridge footing and tying), `display.test.ts` and `properties.test.ts`
  (property tests over generated offers: every derivation foots as displayed, no NaN, one figure reads the same everywhere; an
  `it.fails` marks a property a known bug breaks; one offer on its own too), `prices.test.ts` (every label follows "Prices in"),
  `labels.test.ts` (every figure names its dollars, every rate its period, no two offers' own-city figures side by side),
  `breakdown.test.ts` (A-1 against the plan's worked example, the worker's per-offer job, one-offer sessions), `parts.test.ts` (A-2
  to A-7 against it, a breakdown that adding offers doesn't change, the step to the comparison's window);
- each schedule and output: `l3`, `leave` (L-4), `l5` (A-6's warnings), `csv`, `copydoc` (each document's footing and stated calculations), `ticks`, `names` (buttons' names),
  `phone`;
- inputs and state: `help`, `defaults`, `comparability`, `app` (the session, migrations, the model), `exchange`, `jobs` (the lanes, and loading on first use);
- the tooling: `scripts/lib/*.test.ts` (the bundle, import and Lighthouse rules, the worker's chunks among them, the lock, the hooks
  linter, the engine's tables against the record; `baseyear.test.ts`: no base year typed as a literal; `contrast.test.ts`: the
  colour tokens' contrast; `ci.test.ts`: CI's check job audits the dependencies), `e2e/lib/exceptions.test.ts` (the scan's
  exceptions and its reviews, `test/a11y-reviewed.json`);
- speed and steadiness: `e2e/budget.e2e.ts` (an edit's figures within budget; scrolling moves nothing on screen: audit T6);
- the docs: `scripts/lib/docs.test.ts` (every doc indexed in section 11, historical ones marked at their head, every
  `docs/<doc>.md §N` citation a section the doc has), `scripts/lib/plan.test.ts` (the audit's fix-before-v2 items: merged or open
  here, and as v2's plan says).

**Around it:** `test/` (the engine's tests, `law.test.ts`, `frozen-enacted.ts`, `setup.ts`, `a11y-exceptions.json`,
`a11y-reviewed.json`; `baselines/`, the grid's and the oracle's report, `grid-2026.json` and `oracle-2026.json`); `e2e/`
(Playwright: the scan, smoke, keyboard, budget and mobile tests, `lib/app.ts` to drive the app, `lib/fixtures.ts` the pinned
clock); `scripts/` (the commands above; `lib/` holds what they test, and what they share with the tests: `bundle.ts`, `grid.ts`
(the grid's loop), `imports.ts`, `lighthouse.ts`, `lock.ts`, `serve.ts`, `tables.ts`, `zip.ts`); `.github/workflows/` (`ci.yml`,
`fuzz.yml`); `eslint.config.js` (the hooks linter); `vercel.json` (CSP and headers).

## 10. Known gaps
The one list; the methodology's M-10 says the same in plain words. Rough priority within each group.

**Tax engine**
- VT's brackets use 2025 widths (up to ~$150 high). ND and OR indexing gaps; OR −$46 single at $140k (its federal-tax subtraction's
  phase-out is approximated).
- Low-income credits and tables: CT's personal credit and AR's tables reach ~$100k (AR single +$112 at $80k, joint +$270 at $100k; CT
  single +$257 at $60k, joint +$310 at $80k). HI and MN refundable credits and ME and NM joint credits matter only below ~$60k.
- CO's TABOR refund (+$19 to +$118) and AK's Permanent Fund Dividend (our federal $120-$480 lower) aren't modeled.
- MD county, OH city and PA EIT taxes aren't defaulted: a flat local rate can be entered (detailed mode, Where you'd live; on FICA
  wages, or in MD and IN on state taxable income, `LOCAL_ON_STATE_INCOME` in `app/src/model.ts`), so Anne Arundel's and Frederick's
  brackets are approximated by the rate entered. PolicyEngine's SALT includes MD county
  tax, so our federal is up to $3,374 higher (single, $320k), the oracle's largest federal gap.
- Unverified: AL's federal-tax deduction (PolicyEngine includes Additional Medicare Tax: +$9 to +$54 above $200k); MN joint at high
  incomes (−$186 at $300k, −$594 at $320k; single within $6); RI's spike at $280k; AZ's standard deduction ($15,750, copied from
  PolicyEngine; the Tax Foundation says $8,350: needs ADOR's instructions).
- No dependents or credits (CTC, EITC), no AMT; head of household uses single filers' state rules.
- CA's 1% over $1 million is indexed in projected years, though R&TC 17043 isn't (audit C9).
- Projected years: only CA's indexing is modeled; other states are held at 2026 (up to ~$15-20 too much at the median in 2027,
  ~$80-100 by 2031). Scheduled state rate cuts aren't applied. The SS wage base grows with inflation, not wages. Indexed amounts
  aren't rounded as the IRS rounds them (at most ~$50), except published ones. After 2027, the SS wage base is projected from
  2027's published $192,300.
- Section 125 amounts are excluded from every state's wages; CA and NJ tax HSA contributions.

**Where you'd live and work**
- Taxed as a full-year resident of where you'd live: no part-year residency in a move year, no nonresident tax or credit for the
  employer's state. The convenience-of-employer rule (NY, DE, PA; CT and NJ for residents of states with one; NJ's not reaching PA
  or CT residents, PA's not reaching residents of its reciprocal states) only raises a warning. v2 item 4d.
- Philadelphia's nonresident wage tax (3.425%, on commuters) isn't counted, though the engine has it (`resident: false`). v2 item 4g.
- Spouse wages are shared across offers. Another job's wages count for tax, but not its deferrals toward 402(g).

**Pay and benefits**
- Private-company equity (options, double-trigger RSUs) counts as $0; RSUs are sold at vest. v2 item 4e.
- Commission counts as earned evenly, with a range for a lean or strong year: quotas, accelerators, caps, splits, chargebacks and
  commission paid on collection aren't modeled; it's paid each calendar month or quarter (not twice a month, yearly or on fiscal
  quarters). A draw is taken as regular wages for withholding (no source names one). Method 1b covers commission only: a bonus with no
  regular wages keeps the flat rate.
- Other benefits are tax-free as entered: no exclusion's limit is applied (dependent care's $7,500, group-term life over $50,000,
  achievement awards), and adoption assistance, free of income tax but not FICA, fits neither choice (D23). Each accrues evenly while
  employed, flat in dollars (no raises, no one-time payments).
- An ESPP's shares are sold the day they're bought (D20): no holding, so no capital gains; no resets, overlapping offerings, share caps,
  fees or plans outside section 423; a plan letting you buy within 3 months of leaving isn't modeled (the money comes back). Its gain is
  left out of every state payroll tax and Philadelphia's wage tax, as from FICA: right for CA SDI and DE's leave, but OR's transit tax
  (on income-tax wages), and likely WA's PFML and WA Cares, RI's TDI and MN's paid leave, reach it (up to ~$14 a $1,000 of gain); PA's
  local EIT, entered as a flat rate, misses it too. Contributions come from the salary and bonus as paid (no per-paycheck timing).
- Totals are tax owed; withholding is estimated for federal income tax only (no state, other-job or spouse withholding, W-4
  adjustments, other pay frequencies or safe harbors).
- 401(k): no catch-up, no 415(c) or 401(a)(17) limit; employer HSA money isn't capped at the HSA limit (audit C10); deferrals at face
  value; vesting service from a constant weekly rate.
- Health costs are flat and accrued monthly; the HSA limit isn't prorated for a partial year.
- One 132(f) input, capped at the year's limit ($340 a month in 2026, $350 in 2027), though transit and parking each have a limit
  (v2 item 4b splits them).
- Breakeven can overstate the change needed where tax jumps at a cliff (audit C8).
- Layoffs, severance and waived clawbacks aren't modeled; a leave date is a voluntary exit.
- Unused vacation follows the employer's state as where you work (a remote job's is where you live: not asked yet); it banks and is
  used evenly (no front-loaded grants or year-end forfeiture); North Dakota's withholding exception and Maine's for small employers
  aren't applied; an unlimited policy banks nothing (McPherson, in California, warns).

**Cost of living**
- Relative prices are held at the 2024 RPPs; one national housing weight. RPPs are metro-wide (the NYC metro averages Manhattan with
  its suburbs).
- Rent grows at one rate per offer, stepped at each anniversary, paid only while employed there. HUD's estimate grows to a later
  fiscal year at that rate, not by HUD's own trend factors; the BEA-derived estimate (from 2024's ACS median) isn't grown.
- FMRs are 40th-percentile gross rents across a county group; city-center rents for new grads run higher (the UI calls it an
  estimate to edit). ZIP-level rents (HUD's Small Area FMRs) are in the backlog (`docs/v2-plan.md`).
- Perks count at face value, though 132(f) money buys local transit.

## 11. Docs
| Doc | What it is | Status |
|---|---|---|
| `docs/v2-plan.md` | v2: the offer breakdown (item 5) first, market benchmarks, accuracy, negotiation help, beyond the money; decisions D1-D28, B1-B13 | Current. Step 0, item 5 (stops 5A-5C), 4a (extended), 4i, 4j and 4h built (4h merged; its review, section 3); the rest planned |
| `docs/audit-2026-10.md` | The October 2026 audit: findings ranked fix before v2, before going public, nice to have | A report as of 2026-10-13; section 2 here says which are fixed |
| `docs/audit-2026-11.md` | The November 2026 audit, of `main` at `09c2ea6`: findings ranked fix before launch, should fix, nice to have | A report as of 2026-11-10; its Status column says which are fixed |
| `docs/user-testing.md` | Testers' findings, one row each | Current; add to it |
| `docs/data-refresh.md` | Every dataset's calendar, refresh steps, the base-year move, the oracle's environment | Current |
| `docs/ui-design.md` | The UI design (rev 4: §1 evaluator-first) and §12, how each slice and stop was built | Historical, except §1 (current); §12 as built |
| `docs/offer-model.md` | The offer model's design (rev 3) | Historical; `src/offer/types.ts` is authoritative |
| `docs/ui-slices-4-8-plan.md`, `docs/slice-3-plan.md`, `docs/copy-as-document-plan.md` | Plans, each built (the last with `copy-as-document-sample.html`) | Done; `slice-3-plan.md`'s public-repo settings (item 7) still apply |
| `docs/nvda-walkthrough.md` | The screen-reader script | Current: updated for item 5 (2026-10-16) and D11's steps (2026-11-23); ready to run |
| `docs/history.md` | What CLAUDE.md recorded before 2026-10-15: each slice, the sizes and load times, dated rationale | Archive, not maintained |
| `README.md` | The project for a visitor: what it does with one offer and with more, how it's validated, sources, how it was built | Current (refreshed 2026-10-17, with its screenshot) |
