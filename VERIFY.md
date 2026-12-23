# VERIFY.md — Training System's verification contract

Read with the `prove-it` skill. This file is how a change gets proven.

The app is a single-file PWA: `index.html` (everything), `sw.js` (offline shell),
`manifest.webmanifest`, `icon.svg`. No build step, no dependencies. It stays one file
on purpose — pages are network-first in the service worker, so a single file
guarantees each update lands whole.

---

## ⚠ Gap — no test runner, no typecheck

The static gate is a syntax check only. Behaviour is proven by the in-page self-test
plus a real-data run in the Browser pane.

## The gates

1. **Syntax** (from the repo root):

```bash
python -c "import re,io;s=io.open('index.html',encoding='utf-8').read();io.open('app.check.js','w',encoding='utf-8').write(re.search(r'<script>(.*)</script>',s,re.S).group(1))" && node --check app.check.js && rm app.check.js
```

2. **Self-test** — open `index.html?selftest=1` (or `#selftest`). Console prints
   `SELFTEST n/n PASS`; a panel lists every assertion. Synthetic fixtures only —
   self-test mode never writes to storage. A failing row is a failing build.

Preview: port **8831**, served by the Argus registry server (autostart).
`.claude/launch.json` entry `trainingapp` attaches to it — no process is started.

**Before testing a change:** unregister the service worker and clear caches, or the
first load can be the cached copy.

```js
for (const r of await navigator.serviceWorker.getRegistrations()) await r.unregister();
for (const k of await caches.keys()) await caches.delete(k);
```

---

## The debug handle

```js
window.__train = { DB, draft, version, readonly(), migrate, loadFrom, plateMath, e1rm,
  suggest, prescribe, ladderLevel, liftStats, ctx, chipText, prBoard, milestoneDates,
  selftest, PROGRAM, TEMPLATES, nextLift, todaysPick, rigged, bwTrend, trendStats, splitBalance,
  repredictAfter, homeVars, homePick, homeCard, homeLoads, homeGearLine, normHome, HOME,
  warmup, warmPlan, setsWhy, warmWhy, noteFor }
```

Top-level `let DB` / `DRAFT` are reachable by name from the console. To run a real export
without touching storage: open `?selftest=1` (nothing is ever saved in that mode), then
`DB = __train.loadFrom(jsonText).db; go('today')`.

`DB` and `draft` are live getters. Read state from here rather than scraping text.

## Storage keys (per device, localStorage)

| Key | Holds |
|---|---|
| `argus_training_v1` | the data, `v: 3` |
| `argus_training_v1:draft` | the in-progress session — source of truth while lifting |
| `argus_training_v2_snapshot` | raw pre-upgrade copy, written once, never overwritten |
| `argus_training_v1:pre-import` | data from before the last import (Logbook → Undo) |
| `argus_training_v1:unreadable` | raw copy of data that failed to load (safe mode) |

Sent logs land in the owner's OneDrive training Logs folder (outside this repo); the newest `training-log-*.json` is the current truth.

---

## Feature map

Confirmed 2026-09-30 (v3.0.0); rows marked v3.1 added 2026-10-10; v3.2 engine rows 2026-10-10. **A stale row is a defect.**

| Concept | Control | Source | Proof |
|---|---|---|---|
| Data upgrade v2 → v3 | automatic on load | `migrate`, `loadFrom`, `load` | self-test migrate rows; real backup: Spartan block archived, logs tagged, bodyweight-typed hang / hip thrust / leg curl normalized, snapshot key written |
| Safe mode | automatic | `load` → `READONLY`, `renderGlobalBanners` | put invalid JSON in `argus_training_v1`, reload: red banner, every write refused, stored string byte-identical, raw copy in `:unreadable` |
| Blocks & season | Season tab: Start / Move start / End block | `startBlock`, `makeBlock`, `moveBlock`, `endBlock`, `timelineHTML`, `blockCardHTML` | Strength + Bulk from Mon Oct 5 2026 ends Jan 24 2027; weeks 8 and 12 labelled Thanksgiving / Christmas |
| Header chip | top-right chip | `chipText`, `renderHeader` | `W3/16 · Groove` mid-block; `5d · To block` before start |
| Prescriptions | px line in Sessions and gym mode | `prescribe`, `PROGRAM`, `TEMPLATES` | self-test prescription rows (build, deload, express, flat day, peak) |
| Progression (v3.2 predictive engine) | 'Suggested' line + basis line on every card; finish summary 'card N @R, got M' | `planFor` → `makeLadder`, `classify` (working vs ramp sets), `rirOf`/`est` (level = load × (1 + (reps + RIR)/30)), `levelOf` (same-slot, 2-session mean, gap/stale/expire), `judgeSession`, `cardFor` (P/D tracks, bridge, guards G0–G4), `hangCard`, `bwCard`, `repredictAfter` | self-test rows 'predicted loads match the hand-worked examples', 'assisted pull-ups…' (both), 'blank RIR…never ratchets down', 'an establish card with a blank RIR…', 'flat/rough days…', 'dumbbell jump…', '2+ weeks away…', 'the week after a deload…', 'a test-week log only overrides…', 'a rough-day express session is logged light…', 'test week…deload…', 'hinges never…'; real-log run reproduces the 14 worked examples in the design spec |
| Draft | any set input, gym mode | `newDraft`, `saveDraft`, `draftEntries`, `commitDraft` | type a set, reload mid-session → Resume banner with the value intact |
| Gym mode | Start / Resume | `openGym`, `renderGym`, `gymDone`, `gymStep`, `gymRir`, `gymVariant` | ✓ Set done → set recorded, weight carried to the next set, rest timer running |
| Rest timer | after ✓ Set done | `startRest`, `tick`, `restAlarm` | set `draft.rest.endAt` to now+1 s: "Rest over — go", flash, 3 oscillator tones, `fired` persisted |
| Plate math + warm-up | gym set card | `plateMath`, `plateViz`, `warmup` | 225 on a 60 lb trap bar = 45 + 35 + 2.5 per side |
| Prescriptions by phase (v3.2) | px line on every card | `prescribe` (phase.mus RIR for muscle work, hiRep → RIR 1, rirFloor 2 on hinges, peak/test overrides, returning +1 RIR, readiness +1/+2 once) | self-test 'hinges never prescribe below 2 RIR; high-rep isolation goes to 1' |
| In-session re-prediction + variant split (v3.2) | Gym mode: after a set that's off plan, the next sets move one notch with a toast and the reps pre-fill; switching variant mid-exercise | `repredictAfter` (uses the card's shown RIR; never on deload/test cards), `gymDone` (stamps `set.vn`), `switchVariant` (clears stale marks), `defaultReps` (`rp`), `draftEntries` (one entry per variant, card only on the current one) | self-test rows 'a set done on another variant…', 'deload and test cards are never re-predicted…', 'after a re-prediction the next set pre-fills…'; e2e: Upper A bench 145×4@1 vs card 145×6@3 → set 2 = 140, reps 3, toast; switch to DB bench → log holds two entries |
| Missed sessions, calendar kept (v3.2) | Card hint 'first full session in N days — …'; Today/Dashboard line 'Back after N days — picking up at week W, Phase. …'; Save/Discard on an unfinished session from 2+ days ago | `AWAY_D`/`longestHole`/`backFromAway` (a real break = 7+ blank days in a row; a lone lift = 21+ days), `levelOf` (age from the last counted session when away; expire branch keeps +1 RIR and a same-slot opener), `cardFor` (no max test when returning; check-in lowers D-track weight), `hangCard`/`bwCard`, `deloadSignal` (ignores a slide from before a break), `awayLineHTML`, `draftStale`/`tidyStaleDraft`/`saveStaleDraft` | self-test rows 'a steady two-a-week stretch is not a break…', 'the dead hang keeps progressing at two sessions a week', 'a muscle-day check-in after 4+ weeks…', 'back from time away in test week…', 'the early-deload offer ignores a slide…', 'one quiet line after 14+ days away…', 'an unfinished session from days ago…', 'the card says when a return means a lighter weight', 'copy matches keep-the-calendar'; before/after harness: old build flags two-a-week as returning, hides a 5-week break behind a deload, check-in 132.5×5 unreachable, max test after a gap — new build fixes all four |
| Log-review fixes (v3.2.2) | Cards after a session with a tired last set; mid-session moves on accessories; Lower B after a home week | `classify` → `bestSet`/`setLevels`/`cardMet` (level and last-time weight from the strongest working set within 3 reps of failure; judgement still reads the last set), `repredictAfter` (accessories/high-rep need a 2-rep miss; next set expects 1 rep lost at 150 s+ rest, 2 below), `trainingDays` (activities from 'Did something else?' count for `longestHole`, `deloadSignal`, `awayLineHTML`) | self-test rows 'a session is read from its strongest close-to-failure set…', 'far-from-failure calls and warm-ups never set the level…', 'mid-session: accessories hold for a 1-rep miss…', 'a home or yoga day logged on Today is training…'; old-vs-new cards on the 10-16 export (`nextcards.js`): Upper B assisted 167.5 → 145 help, Lower B no longer returning, trap 160 → 170 |
| Loadable weights + per-machine steps (v3.2.3) | Gym card +/− on the weight; 'Moves in auto · 2.5 · 5 · 10 lb' chips on machine, cable, assisted and dumbbell cards; Settings toggle copy | `loadables`/`stepLoad`/`snapLoad` (+/− walk the exercise's real ladder), `makeLadder` (per-exercise `settings.steps` override drops off-step history; the assisted machine uses `settings.assistStep`, default 5, no add-ons), `stepChipsHTML`/`setLoadStep`, `equipViz` (stack drawn with the override), `normSettings`/`saveSettings` keep `steps` and `assistStep` | self-test rows '+/- step to the next weight you can load…', 'a machine set to "moves in 5"…', 'a machine set to its own steps draws that stack…', 'assisted pull-up cards only ask for help…', 'saving Settings keeps each machine's steps'; e2e `stepflow.js` on the 10-16 export: assisted 157.5 → +160 / −155 via the real buttons, bench 157.5 → +160, cable row 'Moves in 5' saved and +52.5 → 55, every upcoming card loadable |
| Guided warm-ups + bodyweight lunges (v3.2.4) | Gym mode opens a main lift on 'Warm-up 1 of N' (dashed card: weight, reps, '@ 4+ RIR', plates, Done, 'Skip warm-ups'), WARM rows in the set list; lunge/step-up/split-squat cards take 0 lb = bodyweight | `warmup` (main: bar/40/60/75/85%; secondary bar/plate lifts: bar/50/75%), `syncWarmups` (sl.wu beside sl.sets, rebuilt from the working weight until one is done/edited), `gymCur` (cur.w), `gymDone` warm-up branch, `gymPickWu`/`gymSkipWarmups`, `draftEntries` (warm-ups logged first, wu:true), `workSets` (excludes wu); `BW_OK`/`bwOK`/`bwOnly`, `classify` (≤2.5 lb = bodyweight on those variants), `bwLoadCard`, `stepLoad` (0 step), `fmtSet` (BW) | self-test rows 'warm-ups are recorded but never counted', 'a main lift opens on guided warm-ups…', 'a done warm-up goes to the next warm-up then set 1…', 'secondary bar lifts get a short warm-up…', 'bodyweight lunges…'; e2e `wuflow.js` on the 10-23 export: bench 45×8 → 60×5 → 95×3 → 120×2 → 135×1 → set 1 160, log keeps 5 warm-ups marked and 'Last' shows only 160×6@2; front squat Skip → set 1; walking lunge card 'Bodyweight · aim 11', 0 lb accepted |
| Guided mobility + desk reset (v3.3) | Today 'Mobility' row (Start → quick setup → 'Mobility, picked for today' sheet → player), 'Desk reset' row (3 a day), Mobility page (today's routine, flexibility this week, soreness, desk reset, gear, all moves), gym mode opening on a skippable warm-up | `MOB_DRILLS` (38), `soreInfo` (hard sets × recency × newness × stretch; sore at 5, a new lift at 3), `weekHolds`/`mobRounds` (30-s holds until 5:00/side/week, none past 10:00), `buildPlan`/`buildReset`/`buildWarm`/`buildBack`, `mobPlan` cache, player `openMob`/`mobTick`/`mobUnitDone`/`mobFinish` (DB.mobLog, holds credit), `openMobSheet`/gear (`DB.mobGear`), `renderMobility`, `mobTodayRow`/`deskTodayRow`, `startSession` → warm-up | self-test rows 'mobility: …' (8, incl. a full desk-reset player run); e2e `mobflow.js` on the 10-23 export: forecast 'upper back & lats from Upper A yesterday' + KB Row new, Full routine 7 moves run to done, holds credited (hams 60, calves 60, hips 30), 'done ✓ · 7 moves' survives reload, Mobility page renders, desk reset counts 1 of 3, Lower B warm-up → Skip → guided ramp; 10 Why references checked against Crossref |
| Next lift = longest waited (v3.4) | Header chip, Today lift row, Dashboard 'Up next' | `nextLift` (oldest last-done session; `DB.seq` only breaks ties), `splitBalance` | self-test 'the next lift is the one that has waited longest…'; real log (16 sessions to 11-20, last four UA/LB/UB/UA): next = Lower A where the old counter said Lower B |
| Today's pick — planned rotation (v3.4) | Gym card and Sessions card line 'Today's pick: … — last done …' / 'Session n of 3 on …, then it rotates'; 'Not at my gym'; Settings 'Rotate accessory lifts after' + 'Bring them back' | `rotates` (never heavy or ladder lifts), `slotRuns`, `todaysPick`, `ROTATE_MAX` (2 per session, longest run first) in `newDraft`, `pickLineHTML`, `gymNoGear`, `commitDraft` (what was done becomes the slot's current variant), `settings.rotateHold` / `settings.noGear` | self-test rows "today's pick: …" (hold, rotate, hidden lifts, off, manual choice, cap of two) and 'logging a session makes what you did the current version…'; real log: Lower A Hack Squat slot rotates off Front Squat after 3 sessions, Upper B rotates 2 of 5 due |
| Machine set-up: plates or pin stack (v3.4); pulley chip HELD (`PULLEY_UI=false`) until the owner checks the real cable machine — two stacks may add rather than halve; the engine path stays and is covered by self-test | Gym card chips 'Loads with pin stack · plates' (machines, sleds); 'Pulley single · double' (cables) only when `PULLEY_UI` is true | `rigged` (plates = mode `plate`, so its own history and plate drawing; double pulley = `v.pul`), `rigKind`, `rigChipsHTML`, `setRig`, `makeLadder` (toE/toW ÷ and × 2), `effOf` (`e.pul`), `draftEntries` (stamps `pul:2`), `settings.rig` | self-test rows 'a plate-loaded machine is its own mode…', 'a double pulley carries the level over…', 'settings keep the machine set-ups…'; e2e on the real log: Seated Cable Row card 57.5 → tap double → 117.5 (E 58.75), set logged with `pul:2`; Hack Squat pin stack ↔ plates switches unit and mode |
| Weigh-in, sleep tap, legs note at session start (v3.4) | Start sheet: 'Weigh-in' field (amber when due), 'Sleep last night' chips, 'Lower A is the one that's waited longest… Do Lower A'; Progress 'Bodyweight' card; Settings 'Ask for a weigh-in every' | `sheetExtrasHTML`, `saveSheetExtras`, `swapSheet`, `setBW`, `weighDue`, `bwPoints`, `bwTrend` (6-week slope), `bwBand` / `BW_PACE`, `renderBWCard`, `sparkInner`, `logBW(id)`, `DB.sleep`, `log.sleep` | self-test 'weigh-ins: …'; e2e: type 241.2 + 'under 6' on the Upper B sheet → 'Do Lower A' keeps both → Good to go: `DB.bw` last = 241.2, `DB.sleep[today]='lo'`, draft = Lower A |
| Four-week read (v3.4) | Progress 'Last 4 weeks' card | `trendStats`, `renderVolume` (weekly sets per muscle, line at 10) | self-test 'the four-week read: …'; real log: 7 sessions · 1.8 a week, upper/lower 5/2, Zone 2 0 of 8, 26% of rated sets within 2 reps of failure |
| Cardio after weights (v3.4) | Finish screen 'Cardio after the weights?' +20 / +30 / +40 min | `z2After` (one after-lift entry per day, `after:true`), `renderGymSummary` | e2e: +20 on the finish screen → `DB.cond` gains Zone 2 20 min, pill reads 1/2 |
| Session end time (v3.4) | — | `DRAFT.lastSetAt` (set on every set done), `buildLog` (`finishedAt` = last set, `loggedAt` = when it was saved) | self-test 'logging a session makes what you did…' (finishedAt = last set time) |
| Two days that disagree on one lift (v3.5) | Card line '◆ Two sessions don't agree on … Which is right?' with '<date> was per side' (plate machines), 'Leave out <date>' ×2, 'Both are right' | `levelOf` (`CLASH_F` 0.25: a newer trusted session of the same lift in another slot that differs by more than 25% becomes the source, `clash`, `srcs`; `e.skip` entries are never read; `e.ok` silences it), `cardFor` (cross path, hint names both dates), `clashHTML`, `confirmClash` | self-test rows 'two sessions of one lift that disagree…' and 'two days that agree keep their own history…'; real log to 12-07: Lower A Hack Squat card 110 × 8 with the prompt (old build: about 50, from Nov 30 alone); tap 'Nov 30 was per side' → entry 100s, card 100 × 8, prompt gone |
| Why this weight + rule in the log (v3.5) | Gym card fold-out 'Why this weight'; log `card.hint`, `card.from` | `whyHTML`, `CARD_KEYS` (+`hint`, `from`), `planFor` (`card.from`, `card.srcList`) | self-test 'the plate-loaded unit says total…; the why panel names the session it read'; real log: panel reads 'Read Dec 6 · Lower B: 110×9@1 … Level 147 … Rule … limit' |
| Plate unit label (v3.5) | Weight box on plate-loaded machines: 'lb total · both sides' | `unitOf` | same self-test row; landmine keeps 'lb plates' |
| Week layouts (v3.5) | Settings 'Week layout': Upper / Lower · Full body · Hybrid (no extra opener slot: cancelled 2026-12-09); header chip, session tabs, rotation strip follow | `SPLITS`, `rot()` (replaces the fixed rotation), `PROGRAM['Full A'…'Lower']` built from the same slot objects, `SESSION_META`, `settings.split`, `saveSettings` (counter back to 0 on a change) | self-test 'week layouts: every layout deals the same 23 lifts once…'; e2e: pick Hybrid → tabs Body A · Upper · Body B · Lower, next = Body A; real log on Full A/Full C: every lift keeps its card |
| Whole-body moves in the rotation (v3.5) | Core spot chips gain Turkish Get-up and Farmer Carry (3–5 reps, 3+ left); hinge spot gains Kettlebell Swing (10–15) and Power Clean (tap-only) | variant extras `rl`/`rh`/`rirMin` read by `planFor` → `prescribe`; `manual:true` keeps a variant out of `todaysPick` | self-test 'whole-body moves live in the rotation with their own reps; the power clean is tap-only'; e2e: Lower A core spot on Turkish Get-up reads '3 × 3–5 @ 3 RIR', 'Works abs · obliques' |
| Warm-up built from the day (v3.5) | Warm-up player sub-line 'opens your <area> — ahead of <lift>' | `WARM_PAT`, `WARM_DRILL`, `buildWarm` (first five lifts → patterns → 3 moves, 4 on mixed days) | self-test 'warm-up is built from the day…'; e2e Full A: hip rock, open book, pull-aparts, leg swings |
| Muscle registry (v3.5) | Progress 'Sets per muscle, per week' (22 muscles by region, tap for the lifts); gym card 'Works … — helped by …' | `MUSCLES`, `MUS` (direct `p` = 1 set, helper `s` = half), `musOf` (falls back to the `inferMuscle` group for old names), `muscleWeek`, `musLineHTML`, `renderVolume` | self-test rows 'muscle registry: every lift in the program names its muscles…' and 'weekly sets per muscle: a direct set counts 1…'; real log to 12-07: lats 9, glutes 6.9, quads 5, outer hips 0, obliques 0 a week |
| Body figure (v3.6) | Progress 'Where the work has gone': front and back figure coloured by weekly sets (under 4 · 4 to 10 · 10 or more), 'Furthest behind' line, tap a muscle to open its row; start sheet: the session's muscles lit, 'Works today / Helping / Behind lately, worked today' | `BODY_F`, `BODY_B`, `BODY_BASE` (one half drawn, mirrored), `bodyFigHTML(fill, tap)`, `sessionMuscles` (from `prefVariant` of each spot), `sessionBodyHTML`, `openMus`, `renderVolume` (`#prog-body`, `#mus-<key>`) | self-test 'body figure: every muscle in the registry is drawn…'; real log to 12-07 at 375 px: outer hips, shins, obliques named furthest behind, lats and glutes blue, tap obliques opens its row; Lower B sheet lights quads, hamstrings, glutes, calves |
| Set-to-set weight (v3.7; replaces the up side of the v3.2 rule) | Gym card after a set: next sets move one step with a toast and a line under the weight ('▲ Up a step: the plan was N left…', '▼ Down a step…', 'More reps this set…'); 'Why this weight' gains a 'Between sets' line | `repredictAfter` (the + chip, shown as `0 1 2 3 +`, means more than three left: it always moves the next set, one step, or two steps (`steps:2`, at most `PLUS_JUMP` 12% of the load) after two + sets in a row, or more reps where the step is too big; for the arithmetic it is read as five; expected next set = reps + reps left − tiredness (1 at 150 s+ rest, 2 below) − target; up one step when that beats the card by a rep and the heavier weight stays in range, or on muscle lifts runs past the top; `dir:'reps'` when the step is too big, there is no heavier weight, or the set was at bodyweight; down when clearly harder or, on main/second lifts, 2+ reps under the card and the next would fall under the range; runs on new-lift cards; never on deload/test cards or up on a flat/rough day), `moreWhy`, `adjLineHTML`, `gymDone`, `whyHTML` | self-test rows 'set to set: a + set always moves the next set up, and two in a row move it two steps…', 'mid-session: accessories hold for a 1-rep miss…', 'deload and test cards are never re-predicted…', 'bodyweight lunges: … a bodyweight + set adds reps and never moves the weight…'; replay of the 12-17 export (243 set pairs, old rule vs new in one Node harness): 2+ reps easier 43 → old moved 11, new 40 (24 up, 16 more reps); tapped + 88 → 18 vs 85 (the 3 left were on cards that asked for 4), 16 of them two-step moves; on target 65 → 1 vs 3; harder 39 → 28 vs 30; new-lift cards 53 → 0 vs 19; e2e in the pane on that export: bench 170 × 5 @ + → set 2 = 175 × 5 with the up line; 175 × 5 @ + → set 3 = 185 with '▲▲ Up two steps…' |
| A 4+ session is a floor (v3.7) | Next-session cards | `setLevels`/`est` (`cens`), `levelOf` (`solo`: a newest all-4+ session that reads higher stands alone; a trusted newest session is not averaged with an untrusted older one), `bwCard`/`bwLoadCard` (`easy`: every set at 4+ → two reps up, or dumbbells earned) | self-test 'levels: a session logged all at 4+ is a floor…'; 12-17 export, old vs new cards as they stood before each session: Landmine Press before 12-17 60 × 8 → 65 × 7; Hack Squat before 12-16 110 × 11 → 110 × 8 (8 is what was done); Walking Lunge bodyweight aim 11 → 10 lb each × 10; no other card differs |
| At-home session (v3.7) | Start sheet 'Where: Gym · Home' (swapped lift list, 'In the house' line that opens to pairs, singles and four gear ticks: pull-up bar, dip bars, bands, medicine ball; the list re-picks on each tick; figure follows); gym header '· at home'; card line 'At home — stands in for …'; logbook pill 'home'; Settings home fields | `HOME` (spot → versions in order), `HOME_V`, `HOME_NEED` (gear a version needs), `HOME_RANGE` (tower lifts keep a short range), `homeVars`/`homeHas`/`homePick` (last used at home, else first that fits and is not `homeTooHeavy`)/`homeFind`/`homeLoads` (pairs, plus singles only for `count:1` lifts)/`homeGearLine`, `settings.home` = `{db, one, bar, dips, bands, ball}` (`normHome`, `parseLoads`; `HOME_KIT` is the starting kit when the key was never saved), `fmtLoad`/`modeUnit` (a one-dumbbell lift reads 'lb', not 'lb each'), `SHEET_HOME`/`setWhere`/`whereHTML`/`saveHomeGear`, `newDraft({home})` (no rotation), `prescribe` (`o.home`: 8–20 reps, 1–2 left, no ladder schemes), `makeLadder(v,bw,home)` (owned pairs only), `homeCard` (home history: beat reps, then the next dumbbell; else from the gym level; bodyweight when every dumbbell is well over the gym weight), `bwCard` (band lifts name the band), `bwLoadCard` (at home an easy bodyweight session adds reps first when the lightest dumbbell is over 15 lb), `planFor`, `syncWarmups` (no ramp), `buildWarm` (cardio cue), `buildLog` (`log.home`), `levelOf`/`slotRuns`/`commitDraft`/`gymVariant` (a home log never sets a gym level, the rotation or `variantPref`; it does count as a day the lift was trained) | self-test 'home: every spot has a version for the house…' and 'home kit: the tower, dip bars, bands and ball each open their lifts…'; e2e at 375 px on the 12-17 export with the starting kit: Upper A → Home → list reads Band Dip / Band Pull-up / DB Row / DB Shoulder Press / Dead Hang with Good to go on screen (bottom at 785 of 812); unticking Dip bars re-picks DB Floor Press at once; Lower A reads Single-Leg RDL / DB Goblet Squat / Bulgarian Split Squat at bodyweight / DB Calf Raise / Hanging Knee Raise; Upper B picks Band Lateral Raise and Band Curl because the 25s are far too heavy for those lifts; card 'DB Row 25 lb each × 13 @ 2 — from your Oct 27 session'; 25 × 13 @ + → set 2 pre-fills 15 with the more-reps line; committed log has `home:true`, logbook shows the pill, `variantPref` unchanged |
| Warm-up by rep range (v3.8; replaces the by-equipment ramp of v3.2.4) | Gym mode warm-up rows: the count steps down with the top of the rep range. Main lift on a bar or plates: 5 or fewer reps → five (bar/40/60/75/85%), 6 → four (bar/45/65/80%), up to 8 → three (bar/50/75%), more → two (bar/65%). A later bar or plate lift gets the next tier down (ending in one set at 60%). Main lift on a machine or dumbbells: 3, 3, 2, 2 | `WARM_TOP`, `warmTier`, `warmPlan`, `warmup(ex, mode, work, v, rh)`, `syncWarmups(ex, sl, v, px)` | self-test 'warm-up length steps down with the rep range, five, four, three, two…' and 'a later bar lift gets one warm-up step fewer than a first lift would…'; fixtures: a bench at 170 → five at 3–5 reps, four at 4–6; a plate-loaded first lift at 110 × 8–12 → 0×10, 70×4 |
| Build set placement (v3.8) | Set counts on Build cards: a main lift that is not the heavy lift stays at 4 (was 5); the incline press spot takes the set (5); supporting lifts +1 and small lifts unchanged | `prescribe` (`add`), slot flag `setAdjX` | self-test 'in Build a main lift stays at 4 sets…' (also pins Peak, Groove, Test and deload counts) |
| Why these sets (v3.8) | Gym card fold-out 'Why N sets and M warm-ups' under 'Why this weight': one line for the set count, one for the warm-ups | `setsWhy`, `warmWhy`, `setsWhyHTML` | self-test 'every card can say why its sets and warm-ups are what they are' (every slot × variant × phase, gym, express and home) |
| Coaching note fits the version (v3.8) | The slot's coaching note drops its per-dumbbell reminder when the picked version is not dumbbells or kettlebells (card and gym mode) | `noteFor(ex, v)` | self-test 'the per-dumbbell reminder in a coaching note shows only on dumbbell and kettlebell versions' |
| Wider lift choice + picks that aim (v3.5) | 19 more variants across 12 spots; pick line '… It aims at your <muscle>: n sets a week lately.' | `PROGRAM` vars, `todaysPick` (lowest mean weekly sets across a variant's direct muscles; ties within 0.25 go to the one done longest ago; `tgt`), `pickLineHTML` | self-test 'a rotating lift goes to the version whose muscles have had the least work…'; real log: Lower B lunge spot → Hip Abduction, 'aims at your outer hips: 0 sets a week' |
| Early deload (v3.2) | Today banner 'Make this week a deload' | `deloadSignal`, `deloadNow`, `ctxAt` (block.deloadWeek) | a main lift's level falling 2 sessions running, or 2 red check-ins, shows the banner; accepting turns this week into a deload only |
| The Why + references (v3.2, v3.4) | The Why tab | `WHY_CARDS`, `WHY_REFS`, `renderWhy` | 33 cards, 72 references (v3.7 added two cards on existing references; v3.8 added 'Why the set counts differ' and 'Warm-up sets: how many, and why' with nunes2021, ribeiro2014, abad2011); every DOI checked against Crossref (author + year) and each claim against the abstract before publishing; self-test 'every Why card points at a reference that exists' |
| Suspect old entry prompt (v3.2) | Card line on a held-back isolation entry: 'per dumbbell, both together, or a barbell?' | `quarantined`, `suggestLine`, `confirmEntry('each'|'total'|'barbell')` — barbell moves the entry to Barbell Curl (bb), sets the slot's variant, re-cards an unstarted draft | self-test 'a July curl confirmed as a barbell…'; e2e on the real export: Upper B → Biceps Curl → tap Barbell → card = Barbell Curl opener 45 × 8, stored log entry is Barbell Curl/bb |
| Stack add-ons (v3.2) | Settings toggle 'Stacks take 2.5 and 5 lb add-on plates (both = 7.5)'; stack drawing | `makeLadder` (adds 0/2.5/5/7.5 below the stack step), `vizCfg` (addOns), `vizStack` (two add-on plates for 7.5; off = whole plates only) | self-test 'stacks load in 2.5 lb steps with add-ons…'; e2e: Seated Cable Row at 47.5 draws pin 40 + 7.5, no 'won't load' |
| Equipment drawings (v3.1) | gym set card, under the steppers | `equipViz` dispatcher → `plateViz` (barbell), `vizTrap`, `vizSled`, `vizDB`, `vizKB`, `vizStack`, `vizAssist`, `vizBW`, `vizHang`/`vizHangTick` | self-test rows "every variant draws without NaN…" and "drawings exist for every loaded mode"; then open gym mode on one exercise per mode at 375 px and look |
| Implement count (v3.1) | — | `V(name, mode, count)`, `VARIANT_INDEX`, `implCount` | DB Row / Goblet Squat draw one implement, bench/RDL draw a pair; tonnage counts pairs ×2 |
| Send to OneDrive (v3.1) | Logbook → Send to OneDrive; sheet after each log; Today nudge (destination: the Training folder the phone already uses) | `sendLog`, `askSaved`, `confirmPending`, `offerSend`, `unsentCount`, `logStamp`, `logFileName` | share sheet gets `training-log-YYYY-MM-DD-HHMM.json` (iPhone) or the same JSON as `.txt` (Chrome/Android refuse .json); cancel = not sent; no share support or a share error = save-file sheet, counted as sent only after "It's in the Logs folder"; unsent = logs finished after the last send (deletes can't hide new ones); the file embeds its own `lastSent` and re-imports as up to date |
| Readiness + Express | sheet on Start, Express toggle | `askReadiness`, `pickReady`, `prescribe` opts | Wrecked → Express −10%: two starred lifts, +2 RIR |
| Scoreboard | Progress tab | `prBoard`, `prsFor`, `milestoneDates`, `ladderLevel`, `regress` | a heavier second session → PR in the finish summary and the toast; first-ever session never toasts |
| Today | Today tab | `renderToday`, `isDone`, `isRest`, `eatList` | tower shows "gym day — rests" once a lift is logged; Zone 2 shows n / target for the week |
| Import / export | Logbook → Data | `exportData`, `importData`, `undoImport` | import a raw v2 backup → migrated, pre-import kept; Undo restores the prior count |
| Offline shell | — | `sw.js` | registration active, cache `argus-training-shell-v3` holds the 4 assets, cached `index.html` matches the served one |

---

## Recipes by change class

- **Weight engine.** Encode the case as a self-test row with a hand-computed expected card first. Then run the lifter's real exported log through `planFor` in a self-test page (NOSAVE) and compare against the design spec's worked examples. Never ship an engine change on unit rows alone.

- **Data model.** Add a self-test row first. `migrate` must be idempotent: run it twice,
  compare. Never ship a `migrate` change without running it against a real exported
  backup from the phone.
- **Program / prescriptions.** Read the result from `__train.prescribe` against a built
  context; the UI only formats it.
- **Copy.** This repo is public. No health terms, no emails, no personal paths or
  personal details — the push guard blocks them, and it should.

## Deploy

Public repo on GitHub Pages. Push only through the machine's push script
(`-Mode manual -Only training-app`); commits use the GitHub no-reply identity. After a
push, fetch the Pages `index.html` and check `APP_VERSION`. On the phone: open with
signal, wait ~5 s, fully close, reopen.

## Known hazards

- **First open after an update can be the old copy;** the second open gets the new one.
- **An older cached copy of the app can touch v3 data** before the new page loads.
  `migrate` runs on every load and is idempotent for exactly this reason (self-test row
  "old cached app…").
- **iOS:** no vibration; screen wake lock needs 16.4+; the beep needs one tap first.
- **Self-test rows must not lean on today's date.** 'a done warm-up…' compared against a
  card built from October fixtures and began failing once those aged past the check-in
  window (fixed 2026-11-24). Pin the day in any new row.
- **Service worker in the Browser pane:** registration logs "error fetching the script"
  there even though `sw.js` serves 200. The offline shell is proven on the phone, not in the pane.
- **Per-device data.** Phone and desktop are separate logbooks — Export/Import moves data.
