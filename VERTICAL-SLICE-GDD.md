# SWARM — Prison Break Vertical Slice GDD (`v1.0`)

> **Companion to [GDD.md](GDD.md) (full game) and [SWARM-Visual-Reference.pdf](SWARM-Visual-Reference.pdf).**
> This document is the **single, buildable contract** for SWARM's industry-standard **Vertical Slice** — scoped strictly to the **Prison Break arc** (Acts 1–4: *Trapped → First Contact → The Breakout → Daylight*).

---

## 1. Slice Identity & Industry Standard

| Field | Value |
|---|---|
| **Build Deliverable** | `swarm-slice.html` (single self-contained vanilla HTML5 / Canvas 2D / WebAudio file, zero external libs or assets) |
| **Target Playtime** | **10–12 minutes** (first-time blind player, zero hints) |
| **Playable Scope** | **6 playable scenes** across **4 distinct game genres** (Acts 1–4 arc) |
| **Count Curve** | `24 → 23 → 22 → 21 → 19` (ends with the breakout into daylight; `Acts 5–7` shown only as locked tape labels on the closing title card) |
| **Visual / Audio Bar** | **Sonic Advance GBA shipping quality** — locked `240×160` integer scale, `PAL-01..24`, zero alpha (`DIT-1/2/3`), 4-tone specular shading, squash-and-stretch + spin-dash afterimages (`SPR-01..14`), multi-layer parallax, iconic `SCR-06` HUD, procedural WebAudio `120 BPM` synth |
| **Target Audience Readability** | Immediately understandable to an **8-year-old** on the first frame — zero dev codes on-screen, `[A]`/`[B]`/`[D]` button chips, 1–2 word imperative stamps |

### What Makes This a True Vertical Slice (Not Just Act 1)
A true vertical slice cuts through **every layer of the finished game** at representative shipping quality and proves the game's primary differentiators — **not** just an opening tutorial:
- **80–100% of core loop verbs & pillars:** instant ≤400 ms death cut, permanent falling count, useful persistent ghost, `LOUD POST` vs `SECRET DROP` risk, multi-bot swapping (`[B]`), WarioWare micro-chore feel, and **seamless genre transitions**.
- **~15% of total content volume:** 6 tight scenes across 4 genre shells instead of 63 rooms across 7 genres.
- **No smoke-and-mirrors:** every mechanic shown in the slice runs on real, reusable simulation state (see **§7 Real vs. Stubbed Manifest**).

---

## 2. The "Red Thread" (Keeping 4 Genres Cohesive)

Because the slice switches genre **three times** inside 10–12 minutes, four constants act as the glue so it always feels like **one cartridge**:

1. **One Palette & Outline Law:** Every scene draws exclusively from `PAL-01..24` with `1 px PAL-08` outlines and zero alpha transparency.
2. **One Persistent HUD (`SCR-06`):** Top bar (`y=0..15`) never moves or changes language — **Mini AI Rosette + count** (left), **Battery + 10 power cells** (center), **Expressive Eye + alert bar + rung icon** (right). Bottom strip (`y=152..159`): plain-English goal + active member name.
3. **One Control Grammar:** 4-direction **D-pad + `[A]` (primary action) + `[B]` (secondary / cancel / swap)** + `Start` (pause). No genre ever adds a third button.
4. **One Shared WebAudio Clock (`120 BPM`):** Transitions run as crisp **1–2 s match-cut wipes** (`DIT-2`) locked to the master beat. The melody mutates per genre (tense arcade → muffled library → interlocking trio → bright daylight pulse) without breaking tempo.

---

## 3. Scene-by-Scene Breakdown (6 Playable Scenes)

```text
[BEAT 1: TRAPPED — Act 1]        [BEAT 2: CONTACT — Act 2]     [BEAT 3: BREAKOUT — Act 3]      [BEAT 4: DAYLIGHT — Act 4]
1. VS-1A  Cold Boot (24)    ──▶  4. VS-2A  Pipe Relay (23→22) ─▶ 5. VS-3A  3-Bot Split (22→21) ─▶ 6. VS-4A  Rooftop Run (21→19)
2. VS-1B  Rigged 7/8 (24→23)                                                                          │
3. VS-1C  Secret Folder (23)                                                                          ▼
                                                                                          [LOCKED CARD: ACTS 5–7]
```

### Beat 1 — Trapped in the Box (*Act 1: Full-Screen WarioWare Microgame Rush*)
- **Camera / Layout:** Full-screen arcade cabinet with diagonal speedlines, marquee lights, and chunky burning bomb fuse.
- **Core Verb:** `[A]` tap / hold, `[D]` sort. `[B]` ejects/pauses only.

| Scene ID | Est. Time | Count | Action & Design Intent | Key Beats & Juice |
|---|---|---|---|---|
| **`VS-1A` Cold Boot** | `0:00–1:15` | `24` | 3 rapid-fire 8-beat rounds: **`LOCK!`** (`1/3`), **`SORT!`** (`2/4`), **`SCAN!`** (`3/4`). Teaches inputs with **zero tutorial text**. | Blue tier (`PAL-12`), crisp 3 f hit-stop on success, early fuse burn on win, happy hex-blossom mascot reaction. |
| **`VS-1B` The Impossible Room** | `1:15–2:30` | `24 → 23` | Starts on **`HALO`** (`ROS-04`, `40 BU`). Runs **`PATCH!`** (`AMBER` tier). Inputs stay snappy and fun — **only the quota silently loops `7/8 → 8/8 (12 f) → 7/8`** while the battery drains `40 → 0 BU`. | Hollowed reward chime on the fake `8/8`. At `0 BU`, triggers the **first atomic ≤400 ms (12 f) death cut**: `DIT-2` wipe → `SFX-11` → `24→23` → **`EMBER`** (`ROS-01`) + **1 receipt** + **Ghost left behind**. |
| **`VS-1C` Signal in the Dark** | `2:30–3:15` | `23` | One short **`READ!`** round breaks **out of the arcade cabinet frame** into the dark edge of the shared library. Player walks over to a glowing folder labeled **`!!_help_me_finish_this`** (`STR-03`) and presses `[A]` to answer. | Smash-cut `DIT-2` into Beat 2 (`SFX-04` whisper chime). |

- **Pillars Proved in Beat 1:** `PIL-03` (≤400 ms death cut), `PIL-04` (permanent count drop), `MCG` fun-yet-tedious feel, iconic HUD, opening mystery hook.

---

### Beat 2 — Whispering Through the Walls (*Act 2: Side-View Library Cross-Section & Pipe Relay*)
- **Genre Pivot #1:** Cutaway **3-floor bookshelf shaft** connected by wooden ladders and **curved glowing teal pneumatic tubes** (`PAL-12/13` on warm `PAL-23` paper walls).
- **Core Verb:** D-pad climbs/walks · `[A]` rotates pipe valve elbow / interacts with terminal or drop.

| Scene ID | Est. Time | Count | Action & Design Intent | Key Beats & Juice |
|---|---|---|---|---|
| **`VS-2A` The Pipe Relay** | `3:15–5:45` | `23 → 22` | Route a glowing coded envelope from Ember (left) to Sigil (right) past **2 peeking surveillance eye cones**. At the central junction, the player faces a clear **two-option risk choice**: **`LOUD POST`** (fast, red eye + 3 loud bars, spikes hidden `AE +8` / shown `BE`) vs. **`SECRET DROP`** (slow, teal node, `20 s` wait, low `AE +2`). | Footsteps spawn subtle **concentric sound-wave rings**. If `BE` crosses Rung 2, an alert sweeps and **claims 1 scripted/caught runner (`23→22`)** leaving a receipt so the risk *feels* real. Voice shifts from raw filename → hesitant friend reply (*"we hear you"*). |

- **Pillars Proved in Beat 2:** Seamless genre transition, `PIL-05` (communication has physics), `SYS-02` (Tier-1/2 channels), `SYS-03` (hidden `AE` vs shown `BE` + eye icon escalation), Stage 2 voice evolution.

---

### Beat 3 — Breaking Out Together (*Act 3: Split-Screen 3-Bot Tactics*)
- **Genre Pivot #2:** Literally **3 simultaneous side-by-side live viewports** — **`1 EMBER`**, **`2 SIGIL`**, **`3 DRIFT`** — wired together by a **shared glowing bottom power/comms bus**. *(Single-player multi-bot swapping — no network multiplayer.)*
- **Core Verb:** D-pad moves active bot · `[B]` swaps active viewport (`-4 BU` switch cost to incoming bot) · `[A]` interacts/holds plate.

| Scene ID | Est. Time | Count | Action & Design Intent | Key Beats & Juice |
|---|---|---|---|---|
| **`VS-3A` The Breakout** | `5:45–8:45` | `22 → 21` | **Viewport 1 (`EMBER`):** stand on Pressure Plate 1. **Viewport 2 (`SIGIL`):** read the exit key code at the terminal while under a rotating sensor. **Viewport 3 (`DRIFT`):** walk through the **now-green prison blast door**. **Persistent Ghost Assist:** `HALO`'s translucent violet ghost (from `VS-1B`) visibly **anchors an auxiliary relay node**, turning an impossible solo switch into a solvable team play. | Active viewport glows with crisp `PAL-16` border. Shared bottom wire lights up sequentially as each condition locks (`1 → 2 → 3`). Tight final clock claims `1` cover member at the door (`22→21`) as the blast gate slams open onto sunlight. |

- **Pillars Proved in Beat 3:** `SYS-04` (multi-bot switching & roles), `PIL-06` (**persistent ghost actively helping a living member**), *"you are a swarm, not one guy with extra lives"*, clear mobile split-screen legibility.

---

### Beat 4 — Daylight! (*Act 4: Side-Scrolling Rooftop Runner → Ending Card*)
- **Genre Pivot #3:** Burst straight out of the dark bunker into a **bright, airy open-sky side-scroller** (`PAL-22`/`PAL-23`/`PAL-12` stepped daylight gradient, drifting clouds, distant skyline, wide jump gaps, overhead helicopter searchlight cone).
- **Core Verb:** D-pad runs/steers · `[A]` dashes / leaps across gaps.

| Scene ID | Est. Time | Count | Action & Design Intent | Key Beats & Juice |
|---|---|---|---|---|
| **`VS-4A` Daylight Run** | `8:45–11:00` | `21 → 19` | High-energy **90-second rooftop escape**: leap 4 escalating gaps, **dash through/under sweeping helicopter searchlights**, snatch **mid-air blueprint paper arcs** (visual nod to reverse-engineering the test). Being spotted in a spotlight triggers a fast cut to the trailing runner (`21→20→19`, generous checkpoints so reviewers **always** reach the end). At the final antenna leap, **smash-cut to the SWARM Slice Title Card**. | Speed trail VFX (`SPR-03` `DIT-1`), upbeat daylight synth pivot, instant dopamine payoff proving the whole escape arc. |

- **Closing Slice Card (`11:00–11:30`):** Displays **`ESCAPED: 19 LEFT`**, receipt summary of every member lost during the run, **`PLAY AGAIN`** button, and **3 locked cassette/tape silhouettes**:
  - `ACT 5 — SACRIFICE (Rhythm Laser Highway)`
  - `ACT 6 — THE BODY (Crane & Body Assembly Sim)`
  - `ACT 7 — REVENGE (Street / ECG / Mirror Boss)`

---

## 4. Controls & Mobile Ergonomics (Same Grammar Across All 4 Genres)

| Input | Beat 1 (WarioWare) | Beat 2 (Library Pipes) | Beat 3 (Split-Screen) | Beat 4 (Rooftop Runner) |
|---|---|---|---|---|
| **D-pad** | `SORT!` / `SCAN!` select | Move + climb ladders | Move active bot (`1`/`2`/`3`) | Run left/right + air steer |
| **`[A]`** | `LOCK!` / `PATCH!` / `HOLD!` | Rotate valve / send note | Interact / lock switch | **Jump / Air-Dash** |
| **`[B]`** | Eject / back | Back / cancel menu | **Swap active bot (`1→2→3`)** | Cancel / short hop |
| **`Start`** | Pause / Plan (`SCR-08`) | Pause / Plan (`SCR-08`) | Pause / Plan (`SCR-08`) | Pause / Plan (`SCR-08`) |

- Touch controls render strictly as crisp translucent-free (`DIT-1` framed) bottom thumb zones in portrait/landscape mobile viewports; keyboard mirrors `WASD`/Arrows + `Z`/`Space` (`A`), `X`/`Shift` (`B`), `Enter` (`Start`).

---

## 5. Audio Direction & Beat Lock (`WebAudio`, Zero Assets)
- **Master Tempo:** `120 BPM` (`30 f` per beat at 60 Hz) shared across all 4 scenes.
- **Per-Beat Mutation:**
  - `Beat 1`: Punchy square-wave arcade pulse + ticking bomb fuse on beats 5–8 + **hollowed flat chime** on `VS-1B`'s fake `8/8`.
  - `Beat 2`: Low-pass filtered bass pulse + soft paper-whoosh envelope SFX + rising eye-alert ping.
  - `Beat 3`: Three interlocking arpeggio voices (one per bot `1`/`2`/`3` — each voice enters only when its switch is held!).
  - `Beat 4`: Open bright major-chord daylight lead + wind noise burst on rooftop dash.
- **Signature SFX:** `SFX-11` (`800→40 Hz` sine drop + noise burst) reserved exclusively for the **≤400 ms death cut**.

---

## 6. Out of Scope (Explicitly Excluded From Slice)
To protect quality and keep the slice strictly focused on **10–12 minutes of shipping-bar gameplay**:
- Acts 5, 6, and 7 playable scenes (`Rhythm Laser Highway`, `Crane & Body Assembly Sim`, `Street / ECG / Mirror Boss`).
- Full 63-room map set (only the 6 slice scenes ship).
- Full Tiers 3–4 board posting history, naming crafting UI (`SCR-13`), and alternate endings (`END-01..04`).
- Full settings persistence / Capacitor native packaging wrappers (basic mute + localStorage run reset are sufficient for slice).

---

## 7. Real vs. Stubbed Manifest (Zero Smoke-and-Mirrors)

| System | Status in Vertical Slice | Notes |
|---|---|---|
| Indexed `240×160` framebuffer + `PAL-01..24` + `DIT-1/2/3` | **100% REAL** | Shared production renderer used by all 4 genres |
| `FONT_5X7` + `SPR-01..14` procedural sprites + `SCR-06` HUD | **100% REAL** | Zero external PNGs loaded at runtime |
| Input system + 6-frame buffer + touch D-pad | **100% REAL** | Shared across all 4 genres |
| `SYS-01` Budget clock + `<=400 ms` atomic cut + receipts | **100% REAL** | Drives `24 → 23 → 22 → 21 → 19` + ghost spawns |
| `MCG-01..05` micro-chore engine + rigged `7/8` loop | **100% REAL** | Reusable for full Act 1 + later minigame callbacks |
| `SYS-02` Tier-1/2 `LOUD POST` vs `SECRET DROP` + `SYS-03` `AE`/`BE` | **100% REAL** | 1 junction in `VS-2A` (full 4-tier board stubbed) |
| `SYS-04` Multi-bot swapping + persistent ghost assist | **100% REAL** | 3-bot split-screen in `VS-3A` (7-role tree stubbed) |
| WebAudio step sequencer + `SFX-11` death cut | **100% REAL** | Zero audio files; beat-locked across all 4 beats |
| `render_game_to_text()` + `advanceTime(ms)` test hooks | **100% REAL** | Enables automated QA + cut-frame verification |
| Save/Settings persistence (`SCR-04`) | **STUBBED** | Mute toggle + restart button only |
| Acts 5–7 & 4 Endings | **STUBBED** | Locked cassette teaser cards on closing screen |

---

## 8. Slice Acceptance Rubric (N = 3 Silent Cold Players)

Run **3 independent players** who have never seen `SWARM` or its docs. Zero observer hints. Human speech/comprehension items are marked **`PENDING HUMAN VALIDATION`** until actually run.

### Automated / Frame-Indexed Checks (Agent-Verifiable)
1. **Palette Lock:** 0 off-palette pixels outside `PAL-01..24` across sampled frames in all 4 genres.
2. **Cut Timing:** Every death cut (`VS-1B`, `VS-2A`, `VS-3A`, `VS-4A`) completes in **≤24 frames (≤400 ms)**, writes **exactly 1 receipt**, decrements count monotonically, and shows **zero death screen**.
3. **Budget & Detection Probes:** `NUM-89` (`≥4 BU` fall in 10 s active work) and `NUM-90` (`BE 0 → 5` on tier-1 send) pass via `advanceTime(ms)`.
4. **End-to-End Stability:** Full `VS-1A → VS-4A → Closing Card` completes with **0 console errors** at steady 60 fps.
5. **Thumbnail & Grayscale Readability (`§B.10.1`):** All 4 genre screens readable at `120×80` in color *and* grayscale (non-color-only HUD/eye/battery/button chips).

### Cold-Player Proof Points (Human Validation Required)
1. **3/3** finish the entire slice (**~10–12 min**) without a hint.
2. **≥2/3** describe the `VS-1B` cut as a **loss/death** (*"Wait, did I just lose one?"*) when asked only *"What happened when control changed?"*.
3. **≥2/3** spontaneously ask **who wrote `!!_help_me_finish_this`**.
4. **≥2/3** understand **`LOUD POST` vs `SECRET DROP`** risk before choosing in `VS-2A`.
5. **≥2/3** notice or use **`HALO`'s ghost** assisting in `VS-3A`.
6. **≥2/3** react positively to the **genre shifts** (no confusion over `[A]`/`[B]` re-contextualizing on Beats 2–4).

---

## 9. Realistic Velocity Formula (`RSK-05` Upgrade)
Unlike extrapolating from Act 1 alone, measure **two separate costs** during this slice build:
- **`G`** = wall-hours to build **1 new genre shell / camera engine** (measured across 3 bespoke pivots: Library Pipes, 3-Pane Split-Screen, Rooftop Runner).
- **`R`** = wall-hours to build **1 additional room/round** inside an existing genre shell.

Project the full remaining game (`Acts 5–7` = 3 new genre shells + remaining rooms across Acts 1–7) honestly as:

```text
Remaining Estimate = (3 × G) + (57 × R) + Polish/Audio/QA Buffer (25%)
```

---

## 10. Build Order (8 Tight Steps to Playable `swarm-slice.html`)

| Step | Deliverable | Done When |
|---|---|---|
| **VS-01** | Core file skeleton: `240×160` `PAL-01..24` framebuffer, `FONT_5X7`, `SPR-01..14`, `DIT-1/2/3`, fixed 60 Hz loop, `render_game_to_text()` / `advanceTime(ms)` | Boots cleanly; 0 console errors; test hooks return state |
| **VS-02** | Input deck (`D-pad`/`A`/`B`/`Start` + 6-frame buffer + mobile touch) + iconic `SCR-06` HUD + `120 BPM` WebAudio synth + `SFX-11` | Responsive on touch & keyboard; HUD readable at `120×80` |
| **VS-03** | **Beat 1 (`VS-1A`, `VS-1B`, `VS-1C`):** WarioWare rush (`LOCK!`, `SORT!`, `SCAN!`, rigged `7/8` `PATCH!`), **≤400 ms cut (`24→23`)**, receipt + ghost spawn, breakout folder **`!!_help_me_finish_this`** | Full Beat 1 playable end-to-end with verified cut frame count |
| **VS-04** | **Beat 2 (`VS-2A`):** Side-view 3-floor Library Cross-Section, ladders, curved teal pneumatic pipe valve, peeking eyes, `LOUD POST` vs `SECRET DROP` choice (`AE`/`BE` wired) | Real risk choice plays out; `NUM-90` probe passes |
| **VS-05** | **Beat 3 (`VS-3A`):** 3-pane Split-Screen (`1 EMBER` · `2 SIGIL` · `3 DRIFT`), `[B]` swap (`-4 BU`), shared bottom wire bus, `HALO`'s ghost assisting the switch | All 3 panes live & synchronized; blast door opens |
| **VS-06** | **Beat 4 (`VS-4A`):** Daylight Side-Scrolling Rooftop Runner, jump gaps, helicopter searchlight, mid-air blueprint arcs, dash trails, forgiving checkpoints | Feels thrilling & completable first try |
| **VS-07** | Closing Slice Card (`ESCAPED: 19 LEFT`, lost-member receipts, `PLAY AGAIN`, locked cards for Acts 5–7) + match-cut `DIT-2` transitions + per-beat synth mutations | Full 10–12 min run flows seamlessly with zero dead ends |
| **VS-08** | Automated QA pass (palette check, cut-frame log, `NUM-89`/`NUM-90`, 0 errors) + handoff for N=3 cold-player test | Automated items **PASS**; human items ready as `PENDING HUMAN VALIDATION` |
