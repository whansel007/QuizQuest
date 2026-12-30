# FOREST DEFEND: STAGED BUILD SPEC (for a looping coding agent)

Store this file in the repo (suggested path: `docs/forest/FOREST-DEFEND-STAGES.md`). The loop message to send each time is at the bottom of this section.

## WHAT WE ARE BUILDING
A new multiplayer game mode at the hidden route `/fun`, called **Forest Defend**. It reuses the existing Campfire Run heroes, enemies, rooms and systems, but changes the core loop so the QUIZ POWERS THE COMBAT:
- The map is much bigger. A campfire sits at the center as the home base. **Monster dens** are scattered across the map and keep spawning monsters that roam and hunt heroes (or drift toward the campfire if nothing is near). Destroy all dens, then kill the boss that emerges from the last one, to win.
- **Energy is ammo.** Primary fire, skills and ultimates cost energy. Energy comes ONLY from answering quiz questions correctly. The quiz opens as a small corner panel with the Z key, anywhere on the map, at the risk of being attacked while you answer.
- The point (for the course): the quiz is not a side activity. Knowing the material is the power source. Answers count as real practice for the existing economy and teacher analytics.
- Campfire Run (the existing mode) must keep working exactly as it does today.

## LOOP PROTOCOL (the agent follows this every time)
1. Read this file and `docs/forest/PROGRESS.md` (create it on first run, with every stage listed as TODO).
2. Do ONLY the first stage that is not DONE. Never start a later stage early. Never do work outside the stage.
3. Run: the full existing test suite, the new tests for this stage, and the Campfire Run regression test. All must pass.
4. If everything passes: commit (`feat(forest): stage N <name>`), mark the stage DONE in PROGRESS.md with a short summary (what changed, files touched, how to test in 2 minutes, assumptions made), then STOP and wait for the next loop message.
5. If a test fails: try to fix it, up to 2 attempts. If it still fails, mark the stage BLOCKED in PROGRESS.md with the exact failure and what you tried, commit nothing broken (revert the stage's uncommitted changes if needed), and STOP.
6. If the stage text contradicts the real code, choose the smallest safe option, record it under "Assumptions" in PROGRESS.md, and continue.
7. After the last stage, write `docs/forest/FINAL-REPORT.md` and stop.

**Loop message to send:** "Read docs/forest/FOREST-DEFEND-STAGES.md and docs/forest/PROGRESS.md. Do the next stage that is not DONE, following the loop protocol exactly. Stop after that one stage."

## GLOBAL RULES
- Work on branch `forest-defend`. One commit per stage so any stage can be reverted.
- Add Forest Defend as a new room MODE ("forest") beside the existing mode ("campfire"). Do not change Campfire Run behavior. Anything shared must keep Campfire Run identical (run its regression test every stage).
- Server-authoritative. Visual and audio effects are client-side only. Never trust the client for energy, answers, damage or positions.
- ALL new numbers go in one config file (`config/forest-tuning.js`, exported to client and server as needed) as named constants (listed below). No magic numbers in logic.
- REUSE existing systems; do not rebuild them: rooms, room codes, lobby, late join, host migration, hero kits and `computeHeroStats`, enemy types, `showAreaEffect`, particle pool and caps, trauma shake, buff cards and the vote, respawn ring and separation logic, turret and wolf decoy targeting, HUD components, touch input module, follow camera, audio, settings, debug-menu gate, the existing question bank, answer recording, rewards and analytics.
- Do NOT touch: teacher/professor pages, the existing quiz page UI, economy rules and constants, gacha. No new dependencies unless unavoidable (then say why).
- Education and safety: no pressure copy (no countdown shaming, no "you will lose"), wrong answers always show an explanation when one exists, questions come only from teacher-published questions of the host's class. No free-text input anywhere in the mode. No student data is exposed beyond display names already shown in rooms.
- Performance budgets (measure and report): average frame time under 16.7 ms and worst under 25 ms with 4 players and about 95 enemies on the dev machine; server tick under 50% of the tick interval; bytes per second per client under 60 KB/s at 95 enemies.
- Tests must be repeatable (fixed seeds, no arbitrary sleeps) and use stable `data-testid` selectors.
- Do not add features not listed in the stage.

## TUNING CONFIG (all values are STARTING POINTS; we will tune after playtests)
```
FOREST_MAP_SCALE = 3                 // per side, relative to the Campfire Run arena (so 9x the area)
FOREST_CAMPFIRE_HP = 1200
FOREST_CAMPFIRE_DAMAGE_MULT = 0.4    // enemy damage to the campfire in this mode
FOREST_DEN_COUNT = 3                 // tiers 1, 2, 3
FOREST_DEN_RING_BANDS = [[900,1300],[1300,1700],[1700,2000]]  // distance from campfire per tier, in px
FOREST_DEN_MIN_SEPARATION = 1000
FOREST_MAP_EDGE_MARGIN = 250
FOREST_DEN_HP = 800                  // x1.0, x1.3, x1.6 by tier
FOREST_DEN_SPAWN_INTERVAL_S = [6, 5, 4]
FOREST_DEN_SPAWN_GROUP = [2, 3]
FOREST_DEN_ALIVE_CAP = 8
FOREST_DEN_ENRAGE_HP_PCT = 0.5       // spawn interval x0.7 below this
FOREST_DEN_DISCOVER_RADIUS = 700
FOREST_INITIAL_ROAMERS_PER_DEN = 6
FOREST_ENEMY_AGGRO_RADIUS = 520
FOREST_ENEMY_DRIFT_SPEED_MULT = 0.6  // toward the campfire when nothing to hunt
FOREST_ENEMY_CAP_SOLO = 50
FOREST_ENEMY_CAP_PER_EXTRA_PLAYER = 15
FOREST_TIER_HP_MULT = [1.0, 1.4, 1.9]
FOREST_TIER_DAMAGE_MULT = [1.0, 1.25, 1.5]
FOREST_TIER_ENEMY_MIX = tier1: zombie, skeleton | tier2: + devil, brute | tier3: + exploder
FOREST_BOSS = Brute King, HP 2500, 6 zombie escorts, same slam rules as Campfire Run
FOREST_RESPAWN_S = 20
FOREST_RESPAWN_QUIZ_CUT_S = 6        // per correct answer while downed
FOREST_RESPAWN_QUIZ_MAX_CUTS = 3
FOREST_RESPAWN_IFRAME_S = 2

ENERGY_CAP = 30
ENERGY_START = 10
ENERGY_BASE_PER_CORRECT = 4
ENERGY_STREAK_STEP = 1               // +1 per consecutive correct answer
ENERGY_STREAK_BONUS_CAP = 4          // bonus capped at +4 (so 4 to 8 per answer)
ENERGY_TF_MULT = 0.75                // true/false pays less (50% guess chance)
ENERGY_COST_PRIMARY_FACTOR = 0.93    // cost per primary shot = 0.93 x the hero's weapon cooldown (seconds)
ENERGY_COST_SKILL = 3
ENERGY_COST_ULT = 9
ENERGY_WEAK_ATTACK_MULT = 0.25       // free attack when out of energy
QUIZ_KEY = "Z"
QUIZ_MOVE_MULT = 0.3                 // movement speed while the quiz panel is open
QUIZ_WRONG_LOCKOUT_S = 2.5
QUIZ_CORRECT_ADVANCE_MS = 700
QUIZ_MIN_POOL = 8
QUIZ_MISSED_WEIGHT = 3
QUIZ_NO_REPEAT_LAST = 5
QUIZ_RATE_LIMIT_MS = 800
```
Primary cost examples (0.93 x cooldown): Sheriff about 0.25, Bubbles about 0.10, Bombardier about 0.98, Electromancer about 0.49. This keeps every hero burning roughly 0.9 energy per second while firing continuously.

---

## STAGE 0: REPORT (read-only, no code changes)
Write `docs/forest/STAGE0.md` answering, with file paths and function names:
1. How a room, its mode and its game loop are created today; what is global vs per-room. What must change to add a `mode` field ("campfire" | "forest") and per-mode config.
2. The arena: pixel size, how obstacles and the campfire are defined, how the camera works on desktop and on touch (the follow camera from the mobile work), how world-to-screen conversion is done, how the ground is drawn.
3. Server snapshot: what is sent each tick, how entities are serialized, whether any per-client filtering exists, current bytes per second.
4. How enemies are created, scheduled (waves), targeted, moved and capped; where wave logic lives and how to bypass it for a mode without waves; how enemy HP and damage scaling are applied.
5. How the buff-card vote, respawn, late join, end-of-run screen and reward payout are wired, and which parts assume waves.
6. How the Campfire Run entry page and hero selector are built (the components to copy).
7. The existing quiz system: question types and schema (including images and formulas rendering), how a question is selected for a student, how an answer is submitted and recorded (function names, practice-session objects, idempotency keys), where first-correct coins, topic milestones, session completion bonuses, daily caps and teacher analytics are computed, and how a class and topics are chosen on the quiz page.
8. What the client sends and receives for movement, aim, primary press/release, E, Q (so energy costs can be added on the server).
9. A list of risks for this build, ranked, and a recommended order if you disagree with the stage order below.
Done when: STAGE0.md exists and PROGRESS.md lists all stages as TODO.

## STAGE 1: MODE SCAFFOLD AND THE /fun PAGE
Build:
- Room `mode` field and per-mode config selection. Mode "campfire" stays the default and identical.
- Route `/fun` for signed-in students (not linked from navigation). Copy the Campfire Run entry page and hero selector into a new Forest Defend page component (extract shared pieces only where it is low risk). Title "Forest Defend", subtitle "Quiz to power up. Find the dens. Defend the forest." Same hero selector, create lobby, join with code, and a clear mode label.
- Rooms created from `/fun` are mode "forest". Joining a forest room from the Campfire Run page (or the reverse) gives a clear inline error ("This room is Forest Defend. Join it from /fun.").
- Inside a forest room, the lobby phase works as today (hero select, player list, host START, late join rules) on the existing arena for now.
Done when: two browsers can create and join a forest lobby at `/fun` and see the mode label; Campfire Run is unchanged.
Tests: room mode isolation unit test; e2e: create and join at /fun, wrong-mode join error; Campfire Run regression.

## STAGE 2: BIG MAP, CAMERA AND INTEREST MANAGEMENT
Build:
- Forest map size = Campfire Run arena x FOREST_MAP_SCALE per side. Campfire at the exact center. The server generates map data from a room seed (obstacle clusters such as tree groups, plus a clear radius of 250 px around the campfire) and sends it once on join. Reuse the existing obstacle and collision system.
- Follow camera for forest mode on ALL devices (reuse the touch follow camera code on desktop): smooth follow (lerp 0.15), the default view shows about 1280x720 world px, clamped to the map. All aiming, area markers, damage numbers, particles, health bars and ground drawing use the camera transform. Screen-space layers (HUD, banners, vignette, confetti) stay fixed. Shake applies to the world camera only, as before.
- Ground and decoration: draw only what is visible (repeating tile pattern plus seeded decor, culled to the camera view). Never create a canvas larger than 4096 px on a side or allocate a full-map offscreen image at devicePixelRatio 2.
- INTEREST MANAGEMENT: the server uses a spatial grid and sends each client only entities within VIEW_RADIUS = 1000 px of that client's hero (plus the campfire and their own state). Entities entering or leaving the radius are added or removed cleanly. Hits, kills and effects events are also filtered by this radius.
- Map edge: a visible forest border (dense tree wall, non-walkable). Spawn heroes on the respawn ring around the campfire.
Done when: heroes walk across the big map with a smooth camera; aiming is accurate at any position; a client far from a debug-spawned enemy never receives it; frame time stays smooth.
Tests: camera clamp unit tests; screen-to-world round trip; interest-management test (entity outside the radius is not in the client's snapshot); obstacle reachability test (campfire clear radius and every border-adjacent tile reachable); Campfire Run regression.

## STAGE 3: DENS, ROAMING ENEMIES, BOSS, WIN AND LOSE
Build:
- No waves in forest mode. Disable the wave system, wave banners and wave-based buff votes for this mode (only by mode flag).
- Den placement: FOREST_DEN_COUNT dens, one per ring band (tiers 1 to 3), seeded and valid: inside the map margin, not on obstacles, at least FOREST_DEN_MIN_SEPARATION apart, reachable from the campfire (verify with a BFS on the collision grid and re-roll until valid, with a documented fallback).
- Den entity (server): HP per tier, immune to knockback, hold, stun and slow; takes damage from everything that damages enemies (projectiles, explosions, the Engineer's laser and turrets, the wolf, the Samurai's cut). It spawns groups on its interval while its alive-count is below FOREST_DEN_ALIVE_CAP, enrages below FOREST_DEN_ENRAGE_HP_PCT. Spawn types by tier mix, with tier HP and damage multipliers applied to the spawned enemies. At run start, each den spawns FOREST_INITIAL_ROAMERS_PER_DEN roamers around it.
- Enemy behavior in forest mode: any enemy targets the nearest hero within FOREST_ENEMY_AGGRO_RADIUS (decoys such as turrets and the wolf still taunt by their existing rules); otherwise it walks toward the campfire at FOREST_ENEMY_DRIFT_SPEED_MULT of its speed and attacks the campfire when it arrives (damage x FOREST_CAMPFIRE_DAMAGE_MULT). Skeletons shoot, Exploders run at the campfire or the nearest hero, Devils chase heroes, Brutes march. Existing telegraph rules stay.
- Enemy cap: FOREST_ENEMY_CAP_SOLO + FOREST_ENEMY_CAP_PER_EXTRA_PLAYER per extra player. Den spawn rate scales x(1 + 0.5 per extra player). No other player-count scaling.
- Den destroyed: a burst effect and a banner ("DEN DESTROYED 1/3"), its remaining spawned enemies stay alive.
- Boss: when the LAST den is destroyed, the Brute King emerges at that den with 6 zombie escorts (reuse the boss rules: knockback-immune, slam telegraph, boss bar). Killing the boss ends the run in VICTORY (confetti, "FOREST CLEARED!").
- Defeat: the campfire reaches 0 HP. If every hero is down, they respawn at the campfire by the respawn rules (no wipe defeat).
- Respawn in this mode (base, before the quiz option in stage 7): FOREST_RESPAWN_S at the campfire ring, 50% HP, FOREST_RESPAWN_IFRAME_S invulnerability.
- Late join: allowed any time, spawn immediately on the campfire ring with the same invulnerability, and they receive no buffs yet (buffs arrive in stage 7).
- Debug menu additions (same gate): spawn den at cursor, damage nearest den 50%, kill all dens, spawn boss, teleport to nearest den, reveal all dens.
Done when: a solo player can find a den, destroy it, destroy all three, kill the boss and win; losing the campfire shows defeat; roaming enemies hunt heroes and drift to the campfire.
Tests: den placement validity across 200 seeds (bounds, separation, reachability); enemy targeting rules (aggro, drift, decoys); den spawn cap; win and lose transitions; Campfire Run regression.

## STAGE 4: ENERGY SYSTEM (no quiz yet; test with debug grants)
Build:
- Server state per player: energy (0 to ENERGY_CAP, start ENERGY_START at run start and on hero swap in the lobby), plus fields reserved for streak. Include the local player's energy in their snapshot.
- COSTS (server-side, charged at the moment the action actually happens):
  - Primary: cost per shot = ENERGY_COST_PRIMARY_FACTOR x the hero's weapon cooldown in seconds, computed from config per hero (report the table). Hold-to-fire weapons (Bubbles' spray, Sheriff) drain per shot. Ranger's charge bow: cost per RELEASE = 0.25 + 0.75 x charge t (so 0.25 to 1.0). Engineer's wrench: per throw.
  - Skill: ENERGY_COST_SKILL, only on a successful cast (a failed turret or meat placement costs nothing; a canceled action costs nothing).
  - Ultimate: ENERGY_COST_ULT, charged on successful cast (Bombardier: on confirmation, not when the targeting window opens).
  - Effects PAID BY an ultimate are free while it lasts: Deadeye shots, Mech Suit punches and mech dash, Guardian charge, Bubble Rush, Dead Aim arrows, the vortex, the cut.
  - Samurai's cutting dash and every other skill cost 3.
- INSUFFICIENT ENERGY: the primary becomes a FREE WEAK attack (damage x ENERGY_WEAK_ATTACK_MULT, same cooldown and visuals at reduced intensity, no energy spent). Skill and ultimate cannot be cast; the button shows a disabled state and a short "needs N energy" cue.
- Energy cannot exceed ENERGY_CAP; extra is lost (show the bar full).
- HUD: an energy bar (segmented, 30 units, bolt icon) near the ability cluster; small cost pills on the E and Q buttons ("3", "9"); the primary button shows its per-shot cost in a tiny label; low-energy hint "Press Z to answer questions" shown at most once per 20 s when energy is under 3 and the quiz is closed; gain and spend popups (+N and small drain ticks, merged per 300 ms, local player only).
- Debug (same gate): set energy, grant energy.
Done when: energy drains correctly per hero while firing continuously (about 0.9 per second), skills and ultimates cost 3 and 9, and an empty player fires weak free attacks.
Tests: cost table unit test for all 10 heroes (the weapon cooldown x 0.93 values); a continuous-fire drain test; cost charged only on success; weak-attack damage; ultimate-paid effects are free; energy cap; Campfire Run regression (no costs there).

## STAGE 5: QUIZ ENGINE, PANEL AND PRACTICE INTEGRATION
Build:
- ROOM TOPICS: in the forest lobby, the host picks a class and topics (reuse the existing topic chips component and rules, including equal-size chips with the "N Q(s)" label). The room shows "Pool: N questions". START is blocked with a clear message if the pool of multiple-choice and true/false questions is under QUIZ_MIN_POOL. Solo and other hosts use the same flow. Only teacher-published questions of types multiple choice and true/false are used (short answers are excluded).
- SERVER QUIZ ENGINE (per player): holds the current question and its shuffled options server-side. The client receives the question text, rendering data (images and formulas through the existing renderer) and the options, NEVER the correct answer or explanation. The client submits {questionId, optionIndex}; the server validates it is the player's current question, enforces QUIZ_RATE_LIMIT_MS, and returns {correct, explanation (if any), energyGained, streak, nextQuestion}. A wrong answer sets a QUIZ_WRONG_LOCKOUT_S lockout for the next question.
- SELECTION: a per-player stream from the room's pool: questions the player missed in this run are weighted QUIZ_MISSED_WEIGHT; never repeat any of the last QUIZ_NO_REPEAT_LAST questions; prefer questions not answered before in this run.
- ENERGY RULE: correct answer = (ENERGY_BASE_PER_CORRECT + min(streak steps, ENERGY_STREAK_BONUS_CAP)) energy, where the streak is the number of consecutive correct answers BEFORE this one (1st correct = 4, 2nd = 5, 3rd = 6, up to 8). True/false answers pay x ENERGY_TF_MULT (round to 1 decimal). A wrong answer resets the streak to 0 and pays nothing. Energy is capped.
- THE PANEL (client): the Z key (and a quiz button beside the energy bar) toggles a CORNER panel (about 380x260 px, bottom-left above the stats area, never full screen, never covering the ability cluster, minimap or the center of the view). Content: question, options as large buttons (keys 1 to 4 select; T/F as two buttons), streak counter, a thin energy preview. While open: movement speed x QUIZ_MOVE_MULT (server-enforced), primary fire and abilities are disabled (clicks go to the panel), Z or Esc closes it, and the current question persists when reopened. Correct: green flash, "+N energy" popup, auto-advance after QUIZ_CORRECT_ADVANCE_MS so the player can chain. Wrong: red, show the correct answer and the explanation, lockout countdown, then a Next button. The game keeps running behind the panel at all times (no pause).
- A small "quiz open" marker above a hero's head visible to teammates (so they know to cover).
- PRACTICE INTEGRATION (the point of the mode): record every answer through the EXISTING answer-recording function with `source: "forest_defend"` so first-correct coins, topic milestones, daily caps and teacher analytics all apply unchanged. Each player gets a practice-session record per run; when a player leaves or the run ends, complete it through the existing completion function (idempotent by run id + player id) so the existing 5-question session reward rules apply. Do not add any new coin or resource sources and do not change any economy constant. Verify that these answers appear in the teacher analytics data without touching teacher UI code.
- Lobby: the quiz works in the lobby for practice and gives energy, to teach the loop (counts as practice under the same caps).
- Debug (same gate): force the next question's correct option visible in the debug overlay only, a "answer correctly" button, and a toggle that disables rate limits for tests.
Done when: a player opens the panel with Z anywhere, answers correctly, sees energy rise, closes it and fires with that energy; wrong answers show the explanation and the lockout; answers show up in the existing practice records.
Tests: energy formula and streak unit tests (including the cap and T/F multiplier); question selection weighting and no-repeat unit tests; server validation tests (wrong question id, replay, too fast, answers never present in any client payload); practice-record integration test (answers recorded with the source, caps respected, session completion idempotent); e2e: answer a question and see energy increase; movement slowed while open; Campfire Run regression (its quiz and rewards unchanged).

## STAGE 6: MINIMAP
Build:
- A minimap, top-right under the room code, about 200x112 px (the map aspect ratio), semi-transparent dark panel with a 3 px ink outline, drawn on one canvas, updated at 5 Hz.
- It shows: the campfire (fire icon), all players (their color; the local player highlighted) with a rectangle for the current camera view, DISCOVERED dens (skull icon with a small HP ring; a den is discovered when any hero is within FOREST_DEN_DISCOVER_RADIUS of it and then stays discovered for the whole room), and an ENEMY DENSITY heat layer (coarse grid of 320 px cells, red with alpha by capped count) so players can read where monsters come from. Undiscovered dens are NOT shown (config FOREST_DEN_REVEAL = "discover"; "always" for debug).
- The server sends minimap data separately from interest-managed entities: low frequency (2 to 5 Hz), compact (player positions, discovered dens, density cells with counts capped at 255), not per-enemy.
- Map edge arrows: when a discovered den is off-screen, a small skull arrow at the screen edge points toward it (hide if closer than 300 px).
- Clicking the minimap does nothing. On touch it is smaller (config).
Done when: the minimap matches reality, dens appear only after discovery, and the density layer follows the monsters.
Tests: density grid unit test; discovery logic test; payload size check (bytes per update); Campfire Run regression.

## STAGE 7: PROGRESSION, QUIZ RESPAWN, END-OF-RUN REVIEW, TELEMETRY
Build:
- DEN BUFF VOTE: when a den is destroyed, run the existing 3-card buff vote (stat cards from the first vote, one effect card from the second vote on), 10 s timer, same rules (live tally, ties random, solo no timer). No resting phase needed. Late joiners receive all cards taken. Cards work as today (Tower scaling etc.).
- QUIZ RESPAWN: a downed hero can open the quiz panel while waiting (the Z key). Each correct answer cuts FOREST_RESPAWN_QUIZ_CUT_S from the timer, up to FOREST_RESPAWN_QUIZ_MAX_CUTS cuts per death; the energy gained is also banked (capped). Show the timer, a "-6s" popup and the number of cuts left. Wrong answers show the explanation and cut nothing.
- END-OF-RUN SCREEN (victory or defeat): result, time, dens destroyed, kills, damage, deaths; QUIZ STATS: questions answered, accuracy, best streak, energy earned vs spent, and the percentage of the run spent with the quiz panel open. REVIEW LIST: every question the player missed (the question text, their answer, the correct answer, the explanation), scrollable, with the full-screen sheet layout used by other end screens. Buttons: RUN AGAIN (back to the same lobby) and LEAVE.
- TELEMETRY for balancing (server): on run end, write one JSON line per player and one for the run to `logs/forest-runs.jsonl` (dev and test only; never sent to clients): run duration, player count, hero, answers, accuracy, quiz-open time share, energy earned and spent, average energy at death, time at zero energy, shots fired (strong vs weak), deaths, time near the campfire, den destruction times, whether victory, campfire HP at end. Add a debug overlay panel (same gate) with the live values.
- Practice completion happens at run end as in stage 5.
Done when: destroying a den opens a vote and buffs apply; a downed player can shorten respawn by answering; the end screen shows quiz stats and the missed-question review; the telemetry file is written.
Tests: den vote flow; respawn cut logic and the cap per death; review list contains exactly the missed questions; telemetry schema test; Campfire Run regression.

## STAGE 8: SCALE AND PERFORMANCE PASS
Build and measure:
- Enemy LOD: enemies farther than 1500 px from every hero (and not near the campfire) update at 4 Hz without obstacle sliding; on entering the interest radius they switch to full simulation with their position validated (pushed out of any obstacle).
- Optimize per-tick work: spatial grids for enemies, obstacles and decoys; no per-tick allocations in hot paths; batched events per tick (kills, hits); delta snapshots where the protocol supports them.
- Client: cull off-screen entities and decor, cap particles and numbers as before, cache sprites; the minimap and density update only at their rates.
- Stress: 4 simulated players, 95 enemies, all 3 dens active, boss slam and Powder Keg chain; report frame time (average and worst), server tick (average and worst), bytes per second per client, and enemy sim cost with LOD on and off, at 4x CPU throttle on the client.
Done when: the budgets in GLOBAL RULES are met (or the report explains the gap and the best-effort numbers).
Tests: LOD correctness (an enemy never "teleports" or gets stuck in an obstacle after waking); load test script committed under `scripts/`.

## STAGE 9: TESTS, DOCS AND THE BALANCE KIT
Build:
- Complete test coverage for: energy costs, quiz engine, den placement, win and lose, interest management, minimap data, respawn quiz cuts, practice integration, review list, telemetry; an e2e smoke test of a full run using debug shortcuts (create /fun room, start, answer a question, fire, destroy dens, kill the boss, see the end screen).
- `docs/forest/DESIGN.md`: how the mode works in plain language (a non-programmer can read it), the full tuning table with each value's purpose, the architecture (rooms, modes, interest management, quiz engine, telemetry), and where to change each number.
- `docs/forest/BALANCE-KNOBS.md`: a symptom-to-knob table, for example "players spend more than 40% of the time in the quiz: raise ENERGY_BASE_PER_CORRECT or lower the costs"; "players never quiz: lower ENERGY_WEAK_ATTACK_MULT or raise the costs"; "campfire dies while players explore: raise FOREST_CAMPFIRE_HP or lower FOREST_ENEMY_DRIFT_SPEED_MULT"; "dens too easy: raise FOREST_DEN_HP or spawn rates"; "too long to find dens: lower the ring bands or raise FOREST_DEN_DISCOVER_RADIUS"; "map too big: lower FOREST_MAP_SCALE". Include the target ranges to check in the telemetry: quiz-open time share about 25 to 35%, accuracy for a prepared student about 70% or more, time at zero energy under 15%, run length about 12 to 20 minutes, deaths per player per run under 3.
- `docs/forest/PLAYTEST-SHEET.md`: a one-page session plan: what to observe, the telemetry fields to read, and 8 questions for testers (for example: "When did you feel forced to stop and answer?", "Did answering feel like part of the fight or a chore?", "Did you learn or recall anything?", "Where did you feel unsafe?", "What was boring?").
- README: a short "Forest Defend (experimental)" section: how to open /fun, the controls (Z for the quiz, number keys to answer), how the quiz powers the game, how to run the tests, and a paragraph on how the mode integrates the quiz with the existing practice and analytics (useful for the presentation).
Done when: all tests pass three times in a row and the docs exist.

## STAGE 10 (OPTIONAL, only after stage 9 is DONE): MOBILE AND POLISH
Build:
- Touch support for forest mode using the existing touch controls: a quiz button beside the energy bar that opens the quiz as a bottom sheet occupying at most 45% of the height (landscape: a right-side panel), the minimap smaller, cost pills readable at the mobile button scale, the follow camera with pinch zoom limits suited to the large map.
- Optional flag `FOREST_ACCURACY_DAMAGE_ENABLED` (default false): each consecutive correct answer (streak) adds +4% damage up to +20% for 20 s after the last correct answer.
- Audio: a soft "ding" for correct, a low "buzz" for wrong, a rising tone with the streak, a distinct sound for a den destroyed and for the boss emerging (reuse sounds where possible).
- Visual polish pass for dens (idle animation, damage cracks, destruction burst), forest decor variety, and a "den discovered" banner.
Done when: the mode is playable on a phone in landscape and the optional items work behind their flags.
